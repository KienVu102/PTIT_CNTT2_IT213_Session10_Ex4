# BÀI 4: GIÁM SÁT CHI PHÍ VÀ PHÂN TÍCH LATENCY TRÊN LANGFUSE

## 1. Tổng quan

Để theo dõi chi phí và độ trễ chính xác, mỗi cuộc gọi mô hình phải được ghi nhận trong Langfuse dưới dạng một Observation có loại:

```text
generation
```

Một Generation cần có tối thiểu:

- Tên mô hình.
- Thời điểm bắt đầu và kết thúc.
- Số lượng Input Token.
- Số lượng Output Token.
- Tổng số Token.
- Giá tương ứng với từng loại Token.
- Nếu sử dụng streaming: thời điểm nhận Token đầu tiên.

Đối với hệ thống RAG, Trace nên được chia thành các Observation riêng biệt:

```text
rag-request
├── query-embedding
├── vector-retrieval
├── reranking
├── prompt-assembly
└── llm-generation
```

Việc chia nhỏ này giúp xác định bottleneck nằm ở Vector Database hay LLM.

---

# 2. Cơ chế Token và Cost Tracking của Langfuse

## 2.1. Luồng dữ liệu Token từ Spring AI đến Langfuse

Luồng xử lý thông thường:

```text
LLM Provider
     |
     | Response Metadata
     | inputTokens, outputTokens, totalTokens
     v
Spring AI ChatResponse
     |
     | Micrometer Observation
     v
OpenTelemetry Span
     |
     | gen_ai.usage.*
     v
Langfuse OTLP Endpoint
     |
     v
Generation Observation
     |
     +-- usage_details
     +-- cost_details
     +-- total_cost
```

Khi gọi một mô hình qua Spring AI, nhà cung cấp thường trả về Usage Metadata.

Ví dụ:

```json
{
  "inputTokens": 1250,
  "outputTokens": 350,
  "totalTokens": 1600
}
```

Spring AI đưa thông tin này vào `ChatResponseMetadata`. Hệ thống Micrometer Observation và OpenTelemetry chuyển dữ liệu thành các thuộc tính GenAI trên Span.

Langfuse nhận diện các thuộc tính:

```text
gen_ai.usage.*
llm.token_count.*
langfuse.observation.usage_details
```

Tên mô hình có thể được ánh xạ từ:

```text
langfuse.observation.model.name
gen_ai.request.model
gen_ai.response.model
llm.model_name
model
```

Tham khảo:

- [Langfuse Token & Cost Tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking)
- [Langfuse OpenTelemetry Attribute Mapping](https://langfuse.com/integrations/native/opentelemetry)
- [Langfuse và Spring AI](https://langfuse.com/integrations/frameworks/spring-ai)

---

## 2.2. Hai nguồn dữ liệu Usage và Cost

Langfuse phân biệt hai nguồn dữ liệu:

### Ingested Usage/Cost

Ứng dụng hoặc Integration gửi trực tiếp:

```json
{
  "usage_details": {
    "input": 1250,
    "output": 350,
    "total": 1600
  },
  "cost_details": {
    "input": 0.0001875,
    "output": 0.00021,
    "total": 0.0003975
  }
}
```

Nguồn này có thể đến từ:

- Response của Gemini.
- Response của DeepSeek.
- Spring AI Observation.
- OpenTelemetry Span.
- Langfuse SDK.
- Mã Java tự instrument.
- LLM Gateway như LiteLLM hoặc OpenRouter.

### Inferred Usage/Cost

Nếu ứng dụng không gửi đầy đủ Usage hoặc Cost, Langfuse có thể suy luận bằng:

- Tên mô hình.
- Tokenizer được cấu hình.
- Input và Output của Generation.
- Bảng giá Model Definition.

Khi cả dữ liệu Ingested và Inferred đều tồn tại:

> Dữ liệu Ingested được ưu tiên hơn dữ liệu Inferred.

---

## 2.3. Cách Langfuse tự động đếm Token

Langfuse có thể tự đếm Token nếu Model Definition có cấu hình Tokenizer phù hợp.

Ví dụ các Tokenizer được hỗ trợ:

| Dòng mô hình | Tokenizer | Ghi chú |
|---|---|---|
| GPT-4o | `o200k_base` | Sử dụng thư viện `tiktoken` |
| Các model GPT cũ | `cl100k_base` | Sử dụng `tiktoken` |
| Claude | `claude` | Có thể không hoàn toàn chính xác với một số model Claude mới |
| Custom Model | Tokenizer tùy cấu hình | Chỉ sử dụng khi có Tokenizer tương thích |

Quy trình:

```text
Generation có model
        |
        v
Langfuse tìm Model Definition phù hợp
        |
        +-- Có Usage từ Provider
        |       |
        |       v
        |  Sử dụng Usage đã gửi
        |
        +-- Không có Usage
                |
                +-- Có Tokenizer
                |       |
                |       v
                |  Đếm Token từ Input/Output
                |
                +-- Không có Tokenizer
                        |
                        v
                Không thể tự tính Token chính xác
```

Đối với Gemini hoặc DeepSeek, nên ưu tiên số Token do Provider trả về. Không nên dùng Tokenizer của OpenAI để đếm Token cho Gemini hoặc DeepSeek vì thuật toán Tokenization có thể khác nhau.

---

## 2.4. Các Usage Bucket phải loại trừ lẫn nhau

Langfuse coi mỗi trường trong `usage_details` là một nhóm Token độc lập.

Ví dụ đúng:

```json
{
  "input": 100,
  "input_cached_tokens": 900,
  "output": 200,
  "total": 1200
}
```

Trong đó:

- `input = 100` là Input Token không lấy từ Cache.
- `input_cached_tokens = 900` là Input Token lấy từ Cache.
- `output = 200` là Output Token.
- `total = 100 + 900 + 200`.

Ví dụ sai:

```json
{
  "input": 1000,
  "input_cached_tokens": 900,
  "output": 200,
  "total": 1200
}
```

Nếu `input=1000` đã bao gồm 900 Cached Token mà vẫn gửi thêm `input_cached_tokens=900`, Langfuse có thể tính chi phí trùng lặp.

Cách chuẩn hóa đúng:

```text
Provider input token: 1000
Cached input token: 900

Langfuse input: 100
Langfuse input_cached_tokens: 900
Langfuse output: 200
Langfuse total: 1200
```

`total` là tổng các Bucket, không phải một Bucket được tính giá riêng.

---

# 3. Cơ chế tính chi phí

## 3.1. Công thức cơ bản

Nếu Model Definition có các đơn giá:

```text
Pinput  = giá một Input Token
Poutput = giá một Output Token
Pcache  = giá một Cached Input Token
```

Chi phí của một Generation:

```text
Input Cost  = Input Tokens × Pinput
Output Cost = Output Tokens × Poutput
Cache Cost  = Cached Tokens × Pcache

Total Cost = Input Cost + Output Cost + Cache Cost
```

Ví dụ giả định:

```text
Input Tokens  = 1.000
Output Tokens = 300

Input Price   = 0,0000002 USD/token
Output Price  = 0,0000006 USD/token
```

Kết quả:

```text
Input Cost  = 1.000 × 0,0000002 = 0,0002 USD
Output Cost = 300 × 0,0000006   = 0,00018 USD

Total Cost  = 0,00038 USD
```

Không nên hardcode giá Gemini hoặc DeepSeek vào mã nguồn vì bảng giá có thể thay đổi. Giá phải được lấy từ:

- Tài liệu chính thức của Provider.
- Hợp đồng giá riêng của RikkeiPay.
- Bảng giá của Cloud Provider hoặc LLM Gateway đang sử dụng.

---

## 3.2. Thứ tự ưu tiên tính Cost

Langfuse xử lý theo thứ tự:

```text
Có cost_details được gửi trực tiếp?
        |
        +-- Có --> Sử dụng chi phí được gửi
        |
        +-- Không
               |
               v
Có usage_details và Model Definition?
        |
        +-- Có --> Usage × Model Price
        |
        +-- Không
               |
               v
Có Input/Output và Tokenizer phù hợp?
        |
        +-- Có --> Suy luận Token --> Usage × Model Price
        |
        +-- Không --> Không thể tính Cost
```

Nếu RikkeiPay có hợp đồng giá riêng với Provider, có thể:

- Tạo Custom Model Price tương ứng.
- Hoặc gửi trực tiếp `cost_details` để ghi nhận chính xác số tiền đã bị tính phí.

---

# 4. Thiết lập Custom Model Prices trên Langfuse

## 4.1. Các bước cấu hình

Trên Langfuse Dashboard:

```text
Project Settings
    |
    v
Models
    |
    v
Add Model
```

Cần cấu hình:

1. **Model Name:** tên hiển thị của Model Definition.
2. **Match Pattern:** Regular Expression khớp với tên model trong Generation.
3. **Tokenizer:** tokenizer tương ứng nếu Langfuse hỗ trợ.
4. **Input Price:** giá Input Token.
5. **Output Price:** giá Output Token.
6. **Cached Input Price:** nếu Provider có bảng giá Cache.
7. **Các Pricing Tier:** nếu giá phụ thuộc độ dài Context hoặc tham số khác.

Model do người dùng tạo sẽ được ưu tiên hơn Model Definition mặc định của Langfuse.

---

## 4.2. Cấu hình cho Gemini-2.5-Flash

Trước tiên phải kiểm tra tên Model thật trong Generation:

```text
provided_model_name
```

Ví dụ Spring AI có thể gửi:

```text
gemini-2.5-flash
gemini-2.5-flash-001
models/gemini-2.5-flash
```

Không nên viết Match Pattern trước khi kiểm tra tên thực tế.

Ví dụ Pattern:

```regex
(?i)^(models/)?gemini-2\.5-flash(?:-[a-z0-9._-]+)?$
```

Cấu hình giá:

| Usage Type | Giá |
|---|---|
| `input` | Giá Input Token theo tài liệu hoặc hợp đồng Google |
| `output` | Giá Output Token theo tài liệu hoặc hợp đồng Google |
| `input_cached_tokens` | Giá Cache nếu có |
| `output_reasoning_tokens` | Giá Reasoning nếu Provider phân tách và bảng giá yêu cầu |

Tên Usage Type trong Model Definition phải khớp chính xác với key trong `usage_details`.

---

## 4.3. Cấu hình cho DeepSeek-V3

Tên Model Provider trả về có thể là:

```text
deepseek-v3
deepseek-chat
deepseek-v3-0324
```

Ví dụ Match Pattern:

```regex
(?i)^(deepseek-v3(?:-[a-z0-9._-]+)?|deepseek-chat)$
```

Cấu hình giá:

| Usage Type | Giá |
|---|---|
| `input` | Giá Input Token không Cache |
| `input_cached_tokens` | Giá Input Token Cache Hit |
| `output` | Giá Output Token |
| `total` | Không cấu hình giá riêng |

Nếu DeepSeek trả `prompt_tokens` đã bao gồm Cached Token, ứng dụng phải chuyển thành các Bucket loại trừ nhau trước khi gửi.

---

## 4.4. Kiểm tra Match Pattern

Sau khi tạo Model Definition:

1. Mở một Generation mới.
2. Kiểm tra trường `provided_model_name`.
3. Kiểm tra trường `model_id`.
4. Kiểm tra `usage_details`.
5. Kiểm tra `cost_details`.
6. Xác nhận `total_cost` khác 0.
7. So sánh thủ công một vài Generation với hóa đơn Provider.

Nếu `model_id` trống, nguyên nhân thường là Match Pattern không khớp.

Lưu ý:

> Thay đổi Model Definition chỉ áp dụng cho các Generation được ingest sau khi thay đổi. Dữ liệu cũ không tự động được tính lại.

---

# 5. Báo cáo chi phí trung bình

## 5.1. Chi phí trung bình mỗi lần gọi mô hình

Nếu “một lượt gọi AI” được định nghĩa là một Generation:

```text
Average Cost Per Generation
    = Tổng total_cost của các Generation
      / Số Generation
```

Trên Dashboard:

```text
Dashboards
    |
    v
New Widget
    |
    +-- Data Source: Observations
    +-- Filter: type = generation
    +-- Filter: environment = production
    +-- Metric: Average Total Cost
    +-- Dimension: Model
```

Nên tạo thêm các Widget:

| Widget | Metric | Dimension |
|---|---|---|
| Chi phí trung bình | Average Total Cost | Model |
| Tổng chi phí | Sum Total Cost | Model |
| Số lượt gọi | Count Observations | Model |
| Input Token trung bình | Average Input Usage | Model |
| Output Token trung bình | Average Output Usage | Model |
| Chi phí theo ngày | Sum Total Cost | Time |
| Chi phí theo tính năng | Sum Total Cost | Trace Name hoặc Tag |
| Chi phí theo khách hàng | Sum Total Cost | User ID |

---

## 5.2. Chi phí trung bình mỗi yêu cầu người dùng

Một Trace RAG có thể gọi nhiều mô hình:

```text
rag-request
├── embedding-model
├── reranking-model
└── generation-model
```

Do đó:

```text
Average Cost Per Trace
    = Tổng chi phí của toàn bộ Observation trong Trace
      / Số Trace
```

Cần phân biệt:

- **Average Cost Per Generation:** chi phí trung bình một lần gọi Model.
- **Average Cost Per Trace:** chi phí trung bình một yêu cầu của người dùng.
- **Average Cost Per Session:** chi phí trung bình một phiên hội thoại.

Ban giám đốc hỏi “chi phí mỗi lượt gọi AI” thì nên báo cáo theo Generation. Nếu hỏi “chi phí mỗi yêu cầu khách hàng”, nên báo cáo theo Trace.

---

## 5.3. So sánh Gemini-2.5-Flash và DeepSeek-V3

Tạo Widget với cấu hình:

```text
Data Source: Observations
Filter:
  type = generation
  model IN (
    gemini-2.5-flash,
    deepseek-v3
  )
Metric:
  Average Total Cost
Dimension:
  Model
Chart:
  Bar Chart
```

Các công thức:

```text
Absolute Difference
    = Average Cost DeepSeek
      - Average Cost Gemini
```

```text
Percentage Difference
    = (Average Cost DeepSeek - Average Cost Gemini)
      / Average Cost Gemini
      × 100%
```

Không nên chỉ so sánh `Average Total Cost` vì kết quả còn bị ảnh hưởng bởi:

- Độ dài Prompt.
- Độ dài Context RAG.
- Số Output Token.
- Cached Token.
- Reasoning Token.
- Tỷ lệ lỗi và retry.
- Số Tool Call.
- Context Window.
- Cấu hình `maxTokens`.

Để so sánh công bằng, cần phân tích thêm:

```text
Cost per 1.000 Input Tokens
Cost per 1.000 Output Tokens
Average Input Tokens
Average Output Tokens
Average Latency
P95 Latency
Error Rate
Quality Score
```

Hai mô hình phải được chạy trên cùng Dataset và cùng Prompt Version để kết quả có ý nghĩa.

---

# 6. Theo dõi Latency và Duration

## 6.1. Khái niệm

### Duration

```text
Duration = End Time - Start Time
```

Duration của Generation có thể gồm:

- Thời gian gửi Request.
- Thời gian chờ hàng đợi Provider.
- Thời gian Model xử lý.
- Thời gian sinh toàn bộ Output.
- Thời gian truyền dữ liệu qua mạng.

### Time to First Token

Đối với Streaming:

```text
TTFT = Completion Start Time - Generation Start Time
```

TTFT cao thường liên quan đến:

- Provider Queue.
- Network Latency.
- Prompt quá dài.
- Model khởi tạo chậm.
- Model suy luận trước khi sinh Token.
- Rate Limiting hoặc Cold Start.

### Thời gian sinh phần còn lại

```text
Streaming Generation Time
    = Generation End Time - Completion Start Time
```

Nếu TTFT thấp nhưng tổng Duration cao, nguyên nhân thường là:

- Output quá dài.
- Tốc độ sinh Token thấp.
- Model sinh nhiều Reasoning Token.
- Streaming Client đọc dữ liệu chậm.

---

# 7. Thiết kế Trace cho RAG

Trace nên có cấu trúc:

```text
rag-query
├── normalize-query
├── query-embedding
├── vector-retrieval
├── reranking
├── prompt-assembly
└── llm-generation
```

Các Observation Type phù hợp:

| Bước | Observation Type |
|---|---|
| Chuẩn hóa truy vấn | `span` |
| Tạo Embedding | `embedding` |
| Tìm kiếm Vector DB | `retriever` |
| Reranking | `span` hoặc `evaluator` |
| Ghép Prompt | `span` |
| Gọi LLM | `generation` |

Nếu toàn bộ workflow chỉ được ghi thành một Span duy nhất, Langfuse chỉ biết tổng thời gian và không thể xác định bottleneck cụ thể.

---

# 8. Phân tích biểu đồ Latency của RAG

## 8.1. Phân tích một Trace cụ thể

Mở một Trace trên Langfuse và xem Timeline/Waterfall:

```text
rag-query                     2.800 ms
├── query-embedding             100 ms
├── vector-retrieval          1.700 ms
├── reranking                   200 ms
├── prompt-assembly              50 ms
└── llm-generation              750 ms
```

Trong trường hợp này:

```text
Vector Retrieval = 1.700 / 2.800 ≈ 60,7%
```

Bottleneck chính nằm ở Vector DB.

Ví dụ khác:

```text
rag-query                     4.200 ms
├── query-embedding             100 ms
├── vector-retrieval            250 ms
├── reranking                   150 ms
├── prompt-assembly              50 ms
└── llm-generation            3.650 ms
```

Bottleneck nằm ở Generation.

---

## 8.2. Dấu hiệu Vector DB là bottleneck

Các dấu hiệu:

- Observation `vector-retrieval` chiếm phần lớn Duration.
- P95/P99 của Retrieval tăng nhưng Generation không thay đổi.
- Retrieval chậm khi `topK` tăng.
- Latency tăng theo số lượng Metadata Filter.
- Vector DB CPU hoặc IOPS cao.
- Connection Pool hết Connection.
- Query phải quét quá nhiều Partition.
- Index chưa được tối ưu.
- Network giữa ứng dụng và Vector DB chậm.
- Reranking quá nhiều Document.
- Embedding Dimension lớn hoặc Index không phù hợp.

Cách xử lý:

- Giảm `topK`.
- Tối ưu Metadata Filter.
- Tạo Index phù hợp.
- Kiểm tra HNSW/IVFFlat Parameters.
- Đặt Vector DB gần ứng dụng.
- Cache các truy vấn phổ biến.
- Giới hạn số Document đưa vào Reranker.
- Kiểm tra Connection Pool.
- Tách rõ thời gian Embedding và Retrieval.

---

## 8.3. Dấu hiệu LLM Generation là bottleneck

Các dấu hiệu:

- Observation `llm-generation` chiếm phần lớn Duration.
- TTFT cao.
- Output Token nhiều.
- Prompt chứa quá nhiều Context.
- Duration tăng theo Output Token.
- Model thường xuyên retry.
- Model bị Rate Limit.
- Provider có Queue Time cao.
- Model lớn chậm hơn rõ rệt.
- Streaming bắt đầu chậm hoặc tốc độ Token/giây thấp.

Cách xử lý:

- Giảm số Chunk đưa vào Prompt.
- Giảm kích thước từng Chunk.
- Giảm `maxTokens`.
- Dùng Model nhanh hơn.
- Sử dụng Gemini-2.5-Flash cho yêu cầu đơn giản.
- Cache Response cho truy vấn lặp lại.
- Bật Streaming.
- Tối ưu System Prompt.
- Giảm lịch sử hội thoại không cần thiết.
- Dùng Model Routing theo độ phức tạp.

---

## 8.4. Không cộng Duration một cách máy móc

Nếu các Observation chạy song song:

```text
rag-query
├── retrieval-source-A ──────────┐
├── retrieval-source-B ───────┐  |
└── retrieval-source-C ─────┐ |  |
                            v v  v
                         generation
```

Tổng Duration của các Child Span có thể lớn hơn Duration của Root Span.

Phải phân tích theo **Critical Path**, không chỉ cộng tất cả Duration.

---

# 9. Dashboard Latency đề xuất

Tạo Dashboard có các Widget:

| Widget | Data Source | Metric | Dimension |
|---|---|---|---|
| Retrieval P50 | Observations | P50 Latency | Observation Name |
| Retrieval P95 | Observations | P95 Latency | Observation Name |
| Retrieval P99 | Observations | P99 Latency | Observation Name |
| Generation P50 | Observations | P50 Latency | Model |
| Generation P95 | Observations | P95 Latency | Model |
| TTFT trung bình | Generations | Average TTFT | Model |
| Token/giây | Generations | Output Token / Duration | Model |
| Root Trace Latency | Traces | P95 Latency | Trace Name |
| Error Rate | Observations | Error Count / Total | Model |
| Cost-Latency | Observations | Cost và Latency | Model |

Nên dùng P95 và P99 thay vì chỉ dùng Average vì Average có thể che giấu một nhóm truy vấn rất chậm.

---

# 10. Mã nguồn Java gửi Token Usage thủ công

## 10.1. Nguyên tắc

Với Java, Langfuse khuyến nghị gửi Trace bằng OpenTelemetry.

Một Generation Span cần có:

```text
langfuse.observation.type = generation
langfuse.observation.model.name = custom-model-name
langfuse.observation.usage_details = JSON string
```

`usage_details` có thể chứa:

```json
{
  "input": 1200,
  "output": 300,
  "total": 1500
}
```

---

## 10.2. Interface đếm Token cho Custom Model

```java
package com.rikkeipay.llm;

/**
 * Phải sử dụng đúng Tokenizer của Custom Model.
 *
 * Không nên đếm bằng số từ, khoảng trắng hoặc text.length()/4
 * vì kết quả không phản ánh Token Billing thật.
 */
public interface CustomModelTokenCounter {

    int countTokens(String text);
}
```

Ví dụ implementation phải bao bọc Tokenizer thật của Model:

```java
package com.rikkeipay.llm;

import org.springframework.stereotype.Component;

@Component
public class VendorTokenizerAdapter
        implements CustomModelTokenCounter {

    private final CustomVendorTokenizer tokenizer;

    public VendorTokenizerAdapter(
            CustomVendorTokenizer tokenizer
    ) {
        this.tokenizer = tokenizer;
    }

    @Override
    public int countTokens(String text) {
        if (text == null || text.isEmpty()) {
            return 0;
        }

        return tokenizer.encode(text).size();
    }
}
```

`CustomVendorTokenizer` đại diện cho Tokenizer chính thức của Model nội bộ.

---

## 10.3. Interface gọi Custom Model

```java
package com.rikkeipay.llm;

import java.time.Instant;

public interface CustomModelGateway {

    CustomModelResponse generate(String prompt);

    record CustomModelResponse(
            String content,
            Instant firstTokenAt
    ) {
    }
}
```

---

## 10.4. Service gửi Token Usage sang Langfuse

```java
package com.rikkeipay.llm;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.SpanKind;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.LinkedHashMap;
import java.util.Map;

@Service
public class CustomModelTracingService {

    private static final String MODEL_NAME =
            "rikkeipay-deepseek-v3-custom";

    private final Tracer tracer;
    private final ObjectMapper objectMapper;
    private final CustomModelGateway modelGateway;
    private final CustomModelTokenCounter tokenCounter;

    public CustomModelTracingService(
            Tracer tracer,
            ObjectMapper objectMapper,
            CustomModelGateway modelGateway,
            CustomModelTokenCounter tokenCounter
    ) {
        this.tracer = tracer;
        this.objectMapper = objectMapper;
        this.modelGateway = modelGateway;
        this.tokenCounter = tokenCounter;
    }

    public String generateRagAnswer(String prompt) {
        /*
         * Token phải được tính bằng Tokenizer chính xác
         * của Custom Model.
         */
        int inputTokens = tokenCounter.countTokens(prompt);

        Span generation = tracer
                .spanBuilder("rag-llm-generation")
                .setSpanKind(SpanKind.CLIENT)
                .setAttribute(
                        "langfuse.observation.type",
                        "generation"
                )
                .setAttribute(
                        "langfuse.observation.model.name",
                        MODEL_NAME
                )
                .setAttribute(
                        "langfuse.trace.name",
                        "rikkeipay-rag-query"
                )
                .setAttribute(
                        "langfuse.observation.metadata.feature",
                        "customer-support-rag"
                )
                .startSpan();

        try (Scope ignored = generation.makeCurrent()) {
            CustomModelGateway.CustomModelResponse response =
                    modelGateway.generate(prompt);

            int outputTokens =
                    tokenCounter.countTokens(response.content());

            int totalTokens = Math.addExact(
                    inputTokens,
                    outputTokens
            );

            Map<String, Integer> usageDetails =
                    new LinkedHashMap<>();

            usageDetails.put("input", inputTokens);
            usageDetails.put("output", outputTokens);
            usageDetails.put("total", totalTokens);

            generation.setAttribute(
                    "langfuse.observation.usage_details",
                    toJson(usageDetails)
            );

            if (response.firstTokenAt() != null) {
                generation.setAttribute(
                        "langfuse.observation.completion_start_time",
                        response.firstTokenAt().toString()
                );
            }

            /*
             * Không đưa nội dung Prompt hoặc kết quả chứa PII
             * vào Trace. Chỉ gửi kích thước phục vụ phân tích.
             */
            generation.setAttribute(
                    "langfuse.observation.metadata.input_characters",
                    String.valueOf(prompt.length())
            );

            generation.setAttribute(
                    "langfuse.observation.metadata.output_characters",
                    String.valueOf(response.content().length())
            );

            generation.setAttribute(
                    "langfuse.observation.output",
                    """
                    {
                      "status": "SUCCESS",
                      "contentCaptured": false
                    }
                    """
            );

            generation.setStatus(StatusCode.OK);

            return response.content();
        }
        catch (RuntimeException exception) {
            /*
             * Không record Exception nếu Exception Message
             * có khả năng chứa Prompt hoặc dữ liệu khách hàng.
             */
            generation.setStatus(
                    StatusCode.ERROR,
                    "CUSTOM_MODEL_CALL_FAILED"
            );

            generation.setAttribute(
                    "langfuse.observation.status_message",
                    "CUSTOM_MODEL_CALL_FAILED"
            );

            throw exception;
        }
        finally {
            /*
             * End Time - Start Time được Langfuse sử dụng
             * để tính Duration.
             */
            generation.end();
        }
    }

    private String toJson(Map<String, ?> value) {
        try {
            return objectMapper.writeValueAsString(value);
        }
        catch (JsonProcessingException exception) {
            throw new IllegalStateException(
                    "Cannot serialize Langfuse usage details.",
                    exception
            );
        }
    }
}
```

---

# 11. Trường hợp Provider đã trả Token Usage

Nếu Custom Model Gateway đã trả Usage chính xác, không cần Tokenize lại.

```java
public interface CustomModelGateway {

    CustomModelResponse generate(String prompt);

    record CustomModelResponse(
            String content,
            int inputTokens,
            int outputTokens,
            int cachedInputTokens,
            Instant firstTokenAt
    ) {
    }
}
```

Chuẩn hóa thành các Bucket loại trừ nhau:

```java
int exclusiveInputTokens = Math.subtractExact(
        response.inputTokens(),
        response.cachedInputTokens()
);

int totalTokens = Math.addExact(
        Math.addExact(
                exclusiveInputTokens,
                response.cachedInputTokens()
        ),
        response.outputTokens()
);

Map<String, Integer> usageDetails =
        new LinkedHashMap<>();

usageDetails.put(
        "input",
        exclusiveInputTokens
);

usageDetails.put(
        "input_cached_tokens",
        response.cachedInputTokens()
);

usageDetails.put(
        "output",
        response.outputTokens()
);

usageDetails.put(
        "total",
        totalTokens
);

span.setAttribute(
        "langfuse.observation.usage_details",
        objectMapper.writeValueAsString(usageDetails)
);
```

Đây là phương án tốt hơn tự Tokenize vì số liệu đến trực tiếp từ Provider Billing.

---

# 12. Gửi chi phí thủ công

Nếu RikkeiPay có hợp đồng giá riêng và không muốn Langfuse suy luận giá, có thể gửi `cost_details` trực tiếp.

```java
Map<String, Double> costDetails =
        new LinkedHashMap<>();

costDetails.put("input", 0.00024);
costDetails.put("output", 0.00018);
costDetails.put("total", 0.00042);

span.setAttribute(
        "langfuse.observation.cost_details",
        objectMapper.writeValueAsString(costDetails)
);
```

Các giá trị trên là **tổng số USD thực tế của Generation**, không phải đơn giá mỗi Token.

Khi đã gửi `cost_details`, Langfuse ưu tiên chi phí này hơn chi phí suy luận từ Model Definition.

---

# 13. Instrument Retrieval để phân tích Latency

```java
public List<Document> retrieveDocuments(
        String query
) {
    Span retrieval = tracer
            .spanBuilder("vector-retrieval")
            .setAttribute(
                    "langfuse.observation.type",
                    "retriever"
            )
            .setAttribute(
                    "langfuse.observation.metadata.vector_store",
                    "pgvector"
            )
            .setAttribute(
                    "langfuse.observation.metadata.top_k",
                    "5"
            )
            .startSpan();

    try (Scope ignored = retrieval.makeCurrent()) {
        List<Document> documents =
                vectorStore.similaritySearch(query);

        retrieval.setAttribute(
                "langfuse.observation.metadata.result_count",
                String.valueOf(documents.size())
        );

        retrieval.setStatus(StatusCode.OK);

        return documents;
    }
    catch (RuntimeException exception) {
        retrieval.setStatus(
                StatusCode.ERROR,
                "VECTOR_RETRIEVAL_FAILED"
        );

        throw exception;
    }
    finally {
        retrieval.end();
    }
}
```

Khi `retrieveDocuments()` được gọi bên trong Root Span của RAG, Langfuse sẽ hiển thị Retrieval và Generation trên cùng Timeline.

---

# 14. Những lỗi thường gặp khiến Cost bằng 0

## 14.1. Observation không phải Generation

Sai:

```text
langfuse.observation.type = span
```

Đúng:

```text
langfuse.observation.type = generation
```

Chỉ Observation loại `generation` và `embedding` được theo dõi Usage/Cost.

---

## 14.2. Không gửi tên Model

Nếu không có:

```text
langfuse.observation.model.name
```

Langfuse không thể tìm Model Definition để tính giá.

---

## 14.3. Match Pattern không khớp

Model Generation:

```text
models/gemini-2.5-flash
```

Nhưng Pattern:

```regex
^gemini-2\.5-flash$
```

Pattern trên không khớp vì có tiền tố `models/`.

---

## 14.4. Usage Type không khớp bảng giá

Generation gửi:

```json
{
  "prompt_tokens": 1000,
  "completion_tokens": 200
}
```

Nhưng Model Definition định giá:

```text
input
output
```

Nếu Schema không được Langfuse nhận dạng và chuẩn hóa đúng, Cost có thể không được tính.

Nên gửi trực tiếp:

```json
{
  "input": 1000,
  "output": 200,
  "total": 1200
}
```

---

## 14.5. Chỉnh Model Price sau khi Trace đã tồn tại

Model Definition mới chỉ áp dụng cho Generation được ingest sau khi cấu hình thay đổi. Trace cũ không tự động được tính lại.

---

## 14.6. Provider không trả Usage và không có Tokenizer

Nếu đồng thời thiếu:

- Usage từ Provider.
- Tokenizer trong Model Definition.
- `cost_details` gửi thủ công.

Langfuse không có đủ dữ liệu để tính Cost.

---

# 15. Kết luận

Langfuse tính chi phí theo hai cơ chế:

1. **Ingested:** nhận Token và Cost trực tiếp từ Spring AI, Provider hoặc OpenTelemetry.
2. **Inferred:** dựa vào Model Name, Tokenizer và Model Price List.

Để so sánh Gemini-2.5-Flash với DeepSeek-V3, RikkeiPay cần:

- Bảo đảm tên Model được gửi chính xác.
- Tạo Model Definition có Match Pattern phù hợp.
- Nhập giá từ tài liệu hoặc hợp đồng chính thức.
- Bảo đảm Usage Bucket không chồng lặp.
- Tạo Dashboard nhóm theo Model.
- So sánh cả Cost, Token, Latency, Error Rate và Quality.

Để xác định bottleneck RAG, phải tách riêng:

- Embedding.
- Retrieval.
- Reranking.
- Prompt Assembly.
- Generation.

Nếu Retrieval Span chiếm phần lớn Critical Path, bottleneck nằm ở Vector DB. Nếu Generation Span hoặc TTFT chiếm phần lớn thời gian, bottleneck nằm ở LLM hoặc Provider.

Đối với Custom Model, Java Service có thể gửi thủ công:

```text
langfuse.observation.usage_details
langfuse.observation.cost_details
langfuse.observation.completion_start_time
```

Thông qua OpenTelemetry Span để Langfuse tính và hiển thị đầy đủ Token, Cost, Duration và Time to First Token.
