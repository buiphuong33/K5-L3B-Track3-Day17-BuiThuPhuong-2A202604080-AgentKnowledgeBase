# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Bùi Thu Phương · **MSSV:** 2A202604080 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=gpt-4.1`, `MODEL_FAST=gpt-4o-mini`

## 0. Đọc repo (mục 0.1)

**1. Vì sao benchmark công bằng? Token của thread song song cộng vào đâu?**

- Cả 6 hệ thống đều gọi chung `llm.chat()` (`kb/llm.py`): cùng client, cùng model (`MODEL_STRONG`/`MODEL_FAST`), cùng system prompt trả lời, cùng `max_tokens`. Chỉ **ngữ cảnh** trong prompt là khác nhau.
- Mọi lời gọi được cache theo md5 của `(provider:model, system, prompt, max_tokens)` trong `out/cache/llm_cache.jsonl`, nên chạy lại cho cùng kết quả. Khi trúng cache, latency được tính bằng latency gốc của lần gọi thật, nên hệ thống chạy sau không có lợi thế giả về tốc độ. Chi phí tính bằng cùng một bảng giá strong/fast (`Usage.cost_usd`).
- Mỗi thread có bộ đếm `Usage` riêng (`threading.local()`); benchmark chạy mỗi câu hỏi trên một thread nên số liệu không lẫn giữa các câu. Trong `imap`/`pmap`, mỗi worker reset bộ đếm, chạy xong thì cộng (`_merge`, có `_lock`) vào bộ đếm của **thread gọi** (`parent`). Vì vậy token của các lời gọi song song bên trong một hệ thống vẫn được tính đủ vào câu hỏi đó.

**2. Metadata của một trang; `prev/next`, `links`, `symbols` dùng ở đâu?**

Header mỗi trang có: `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`; khi gọi `load_pages()` có thêm `slug` (lấy từ tên file) và `markdown`.

| Trường | Dùng ở |
|---|---|
| `links`, `next` | Part 3: agent dùng để *follow link* (liệt kê trang liên kết và trang kế tiếp); Part 5: cạnh `LINKS_TO`, `NEXT` |
| `prev`/`next` | Part 5: cạnh `Page -NEXT-> Page` |
| `symbols` | Part 5: cạnh `MENTIONS` (Page → Symbol) và `MEMBER_OF` (`Chart.load` → `Chart`), là entity mention có sẵn, không tốn LLM; Part 6 dùng làm seed cho GraphRAG |
| `section` | Part 1: thống kê; Part 5: cạnh `IN_SECTION` |

**3. Loại câu hỏi và dự đoán**

| Loại | Số câu | Ví dụ |
|---|---|---|
| `single_hop` | 13 | q01 (kiểm tra hỗ trợ WebGL) |
| `multi_hop` | 4 | q06 (self link và PageRank) |
| `cross_component` | 3 | q10 (3D view + map mode) |
| `aggregation` | 2 | q21 (≥5 ngôn ngữ WebGL không hỗ trợ) |
| `unanswerable` | 2 | q24 (giá license), q25 (Svelte) |
| `conflict` | 1 | q11 (PDF export cần thư viện ngoài?) |

Dự đoán (đối chiếu ở mục 7):
- **multi_hop, cross_component:** flat RAG thua, vì đáp án nằm rải trên ≥2 trang mà top-k chunk thường chỉ trúng một phía. Agentic (follow link) và graph (k-hop) có lợi thế.
- **aggregation:** flat khó gom đủ trong top-6; wiki biên dịch theo chủ đề có lợi.
- **conflict (q11):** flat dễ chỉ thấy một phía của mâu thuẫn; wiki có bước phát hiện mâu thuẫn.
- **single_hop:** flat đủ tốt, lại rẻ và nhanh nhất.
- **unanswerable:** flat và closed_book có nguy cơ bịa câu trả lời.

## 1. Khám phá corpus

110 trang, ~444K ký tự, 793 heading (H1–H3).

| Section | Số trang |
|---|---|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus (gốc) | 3 |
| site | 1 |

- **Dài nhất:** `graph-nexus-timeline-js-api` (41.2K ký tự), `graph-nexus-timeline-react-api` (34.8K), `graph-nexus-api` (19.0K).
- **Ngắn nhất:** `examples-teammessages` (105 ký tự), `examples-projecttimeline` (119), `examples-servicemap` (121): trang ví dụ gần như rỗng, không có heading.
- **Gần trùng:** 17 cặp có Jaccard 5-gram từ ≥ 0,5, hầu hết là cặp `timeline-js-*` / `timeline-react-*` (ví dụ `handling-time` 0,98, `time-zones` 0,97, `entities` 0,85).
- **Top symbol** (số trang nhắc tới): `Chart.load` 12, `Chart.layout` 10, `Chart.foreground` 8, `Chart.expand` / `Chart.merge` / `Chart.options` / `Chart.setProperties` / `Graph.neighbours` 6. Tổng 266 symbol khác nhau; 76/110 trang không có symbol nào.

**Nhận xét.** (1) Trùng lặp lớn: 45/110 trang thuộc hai bản timeline JS và React gần như giống hệt nhau, nên top-k chunk dễ bị chiếm bởi các bản sao, đẩy trang đúng ra khỏi top-6. (2) Độ dài lệch cực mạnh (105 → 41K ký tự): trang API khổng lồ phải cắt nhỏ, mất ngữ cảnh tiêu đề, còn trang ví dụ quá ngắn thì gần như không mang thông tin. (3) Thông tin rải nhiều trang: một API như `Chart.load` nằm trên 12 trang, các câu cross-component (3D + map mode) cần ghép nhiều trang. (4) Có mâu thuẫn: `features-pdf-export` nói PDF writer "built into Nexus… nothing extra to install", trong khi `integrations-third-party-libraries` ghi "PDF export uses PDFKit and can also use SVG-to-PDFKit". Chunk retrieval chỉ lấy một phía sẽ trả lời sai q11.

## 2. Chunking, BM25, flat RAG

Chunk: `fixed` 499 chunk (cửa sổ 1200 ký tự), `heading` 808 chunk (median 386 ký tự). Đo retrieval BM25 top-6 (không gọi LLM) trên 23 câu có gold page. Ô = gold-page recall / hạng của trang gold đầu tiên.

| Câu hỏi | Gold page | `fixed` top-6 | `heading` top-6 |
|---|---|---|---|
| q06 (multi_hop) | features-self-links, features-graph-centrality | 1.00 / hạng 2 | 1.00 / hạng 1 |
| q10 (cross_component) | features-3d-view, basics-map-mode | 0.50 / hạng 3 | 0.50 / hạng 1 |
| q11 (conflict) | features-pdf-export, about-security, integrations-third-party-libraries | 0.67 / hạng 2 | **1.00** / hạng 1 |
| q13 (single_hop) | timeline-js-migration | 1.00 / hạng 2 | 1.00 / hạng 1 |
| q07 (aggregation) | features-graph-centrality | 1.00 / hạng 1 | 1.00 / hạng 2 |
| q18 (multi_hop) | about-deprecation-process, installing-upgrading | 0.50 / hạng 2 | 0.50 / hạng 4 |
| **Trung bình 23 câu** | | recall 0.920, hạng 1.30 | recall **0.935**, hạng **1.17** |

Cả hai đều đưa ít nhất một trang gold vào top-6 ở 23/23 câu, nên khác biệt nằm ở thứ hạng và độ phủ: `heading` đẩy trang đúng lên hạng 1 thường hơn và là cách duy nhất lấy đủ 3 trang của câu mâu thuẫn q11. `heading` thua ở q07, q18: section ngắn, chứa ít từ khoá hơn cửa sổ 1200 ký tự. Câu cross_component / multi_hop (q09, q10, q18) cả hai đều chỉ đạt 0.50: top-k một lần không lấy được trang thứ hai, gợi ý chỗ cho agentic / graph.

**Vì sao breadcrumb giúp BM25:** chunk mang tiêu đề trang + H2/H3 (vd. `PDF Export > Dependencies`), nên một đoạn chỉ ghi "None. The writer is built in" vẫn chứa từ `pdf`, `export`, `dependencies` và khớp được câu hỏi. Chunk cắt cứng mất ngữ cảnh này, và còn có thể cắt đôi một section hay khối code.

**Vì sao tokenizer tách camelCase / dotted name:** câu hỏi viết bằng ngôn ngữ tự nhiên ("check WebGL support", "map mode"), còn tài liệu viết tên API (`GraphNexus.webGLSupport`, `setMapMode`). Tách thành `graph nexus web gl support` và giữ cả token gốc giúp cả hai phía khớp nhau; giữ token gốc vẫn cho điểm cao khi người dùng gõ đúng tên API.

## 3. Agentic loop

Judge dùng `MODEL_FAST` (gpt-4o-mini), `max_steps=4`, evidence khởi đầu = `tool_search(question)` (top-4 chunk). Judge parse bằng `llm.parse_json`; reply rác, `action` lạ, hoặc `sufficient=true` đều quy về `answer` nên loop không bao giờ sập. Ba điều kiện dừng: (1) judge nói `answer`, (2) hành động không thêm evidence mới (kẹt), (3) hết `max_steps`.

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 (dừng ngay bước 1) | 1 | `answer` | (1) đủ: top-4 ban đầu đã có `integrations-webgl` → trả lời đúng `GraphNexus.webGLSupport()` |
| q13 (cần thêm 1 lượt search) | 2 | `search("Nexus Timeline 2.0 replacement for …")` +2 chunk → `answer` | (1) đủ sau khi search lại |
| q24 (unanswerable) | 3 | `search("…license cost per developer seat")` +1 → `search("commercial Nexus license pricing")` +3 → lặp lại đúng query đó, +0 | (2) kẹt; sufficient=False → trả lời "The documentation does not cover this." (đúng) |

Không có câu nào trong 25 câu judge chọn `follow_links` hay `open_page`. Thống kê trên 25 câu: 17 câu dừng ngay bước 1, 1 câu (q13) search rồi answer, 7 câu dừng vì kẹt. Trong 7 câu kẹt, 4 câu (q02, q07, q12, q24) judge **lặp lại đúng query vừa chạy** dù prompt cấm; 3 câu (q10, q14, q25) query mới nhưng BM25 trả lại đúng các chunk đã có. gpt-4o-mini làm controller vừa quá tự tin (q09, q11, q18 nói "đủ" khi còn thiếu một trang gold, ví dụ q11 thiếu `features-pdf-export`), vừa kém sáng tạo khi thiếu.

**Chi phí so với flat** (đo trên 5 câu, `llm.usage()`):

| Câu | flat: calls / tokens in / USD | agentic: calls / tokens in / USD |
|---|---|---|
| q01 | 1 / 550 / 0.0013 | 2 / 915 / 0.0011 |
| q10 | 1 / 1103 / 0.0027 | 2 / 1555 / 0.0020 |
| q24 | 1 / 906 / 0.0019 | 4 / 4455 / 0.0030 |

Agentic luôn tốn thêm ≥ 1 lời gọi (judge) và 1,4–5 lần token vào. Nhưng giá USD lại ngang hoặc thấp hơn flat khi dừng sớm, vì judge chạy model rẻ (gpt-4o-mini ≈ 1/13 giá gpt-4.1) và context cho generator nhỏ hơn (top-4 so với top-6). Chi phí chỉ vượt flat khi loop chạy nhiều bước (q24: gấp ~1,6 lần), và latency tăng theo số bước.

## 4. Compiled wiki

Build đầy đủ: 110 trang → 22 trang chủ đề (topic lọc theo tập đóng `TOPICS`; topic bịa bị bỏ, trang rỗng topic rơi về `examples`/`getting-started`). Near-duplicate: 16 trang `timeline-react-*` được map về bản gốc `timeline-js-*` (Jaccard shingle 5 từ ≥ 0,5, chỉ so khác section); facts của bản sao không được đưa vào wiki. Mỗi bullet wiki kết thúc bằng nguồn `[slug]`.

- **Dòng `CONFLICT:` (trích nguyên văn, `data/wiki/export.md`):** *"PDF export is stated to need no dependency as the writer is "built into Nexus" [graph-nexus-features-pdf-export][graph-nexus], but also described as using internal PDFKit/SVG-to-PDFKit libraries [graph-nexus-integrations-third-party-libraries]."*
- **Kiểm tra trên trang gốc: mâu thuẫn là thật.**
  - `features-pdf-export`, mục *Dependencies*: "None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."
  - `integrations-third-party-libraries`: "PDF export uses PDFKit and can also use SVG-to-PDFKit."
  - `about-security`: "Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."

  Hai trang nói cần import PDFKit, một trang nói không cần gì. Lưu ý compiler còn tự "phân xử" sai ("In practical terms, PDF export requires no user-side external dependency"), trái với `about-security`. `--ask "Does PDF export need a third-party library?"` thì trả lời đúng: nêu cả hai phía, cite đủ 3 trang + `wiki:export`.
- **Chất lượng lint:** `_lint.md` có 13 dòng. Khoảng 6 dòng là mâu thuẫn đáng tin: PDF; time zones (`timeline-js-docs` vs `timeline-js-time-zones`, xuất hiện ở 2 topic); accessibility (2 dòng); alpha/beta support (2 dòng). 1 dòng (obfuscation) so hai sản phẩm khác nhau (core vs Timeline), không phải mâu thuẫn. 5 dòng là dương tính giả, model tự ghi "no conflict" nhưng vẫn rơi vào lint (examples ×3, styling-fonts, timeline-migration). Cần lọc dòng chứa "no conflict" hoặc bắt buộc prefix `CONFLICT:` đúng định dạng.
- **Chi phí index wiki** (`out/index_costs.json`): 132 lời gọi (110 fast + 22 strong), 185 226 token vào / 43 749 token ra, ≈ 0,33 USD, 618 s thời gian LLM (cộng dồn qua 4 worker song song).

## 5. Knowledge graph

Graph đầy đủ: **1312 node, 4879 cạnh**. Chỉ riêng lớp deterministic (`--no-llm`): 398 node, 1398 cạnh. Chi phí lớp LLM: 110 lời gọi gpt-4.1, 116 457 token vào / 82 813 ra, ≈ 0,90 USD (`out/index_costs.json`).

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| Node Page / Section / Symbol / Object | 110 / 11 / 266 / 11 | deterministic |
| Node Value / Feature / Option / Component / Method / Library / Event / Mode | 241 / 192 / 189 / 84 / 84 / 67 / 32 / 25 | llm |
| `MENTIONS` / `LINKS_TO` / `MEMBER_OF` / `IN_SECTION` / `NEXT` | 434 / 347 / 256 / 110 / 95 | deterministic |
| `CONFIGURED_BY` / `REQUIRES` / `PART_OF` / `DEFAULT_IS` | 324 / 300 / 278 / 132 | llm |
| `ALTERNATIVE_TO` / `INCOMPATIBLE_WITH` / `REPLACED_BY` / `IGNORES` | 71 / 54 / 19 / 14 | llm |
| `MENTIONED_IN` / `RELATED` | 1503 / 942 | derived |

- **Tỉ lệ triple bị loại** (trên 1218 triple model trả về): sai ontology 20 (1,6%: relation bịa như `FEATURE`, `EMITS`, `REMOVED_BY`, `REPLACES`, `RETURNS`); sai evidence 6 (0,5%, ví dụ trích dẫn code bị diễn đạt lại `<Chart ... on={{ click: handler }} ... />`). Còn 1192 triple được giữ; 2 triple có type lạ được ép về `Feature`.
- **3 triple hữu ích nhất:**
  1. `3D view -INCOMPATIBLE_WITH-> map mode` [features-3d-view], evidence "Map mode is always 2D: `view3d` is ignored while a map is shown". Trả lời thẳng q10.
  2. `PDF export -REQUIRES-> PDFKit` [about-security], [integrations-third-party-libraries]. Cùng với trang `features-pdf-export`, đây là một phía của mâu thuẫn q11.
  3. `self links -IGNORES-> centrality metrics` và `self links -IGNORES-> degrees` [features-self-links]. Trả lời q06.
- **1 triple sai lọt lưới:** `Terser -REQUIRES-> Webpack` (cùng `Parcel`, `Rollup`) [best-practices-obfuscation-requirements], evidence chỉ là "- Webpack". Trang gốc liệt kê các bundler *dùng* Terser, Terser không *cần* Webpack. Lọt vì `evidence_ok` chỉ kiểm tra trích dẫn **có trên trang**, không kiểm tra trích dẫn **ủng hộ quan hệ**: một mục danh sách 1–2 từ luôn khớp. Có ~40 triple evidence ≤ 2 từ hoặc chỉ là một dòng code (`chart.layout -REQUIRES-> Chart` từ `chart.layout('organic');`). Sửa được bằng cách đòi evidence ≥ 5 từ và phải chứa cả head lẫn tail.

## 6. GraphRAG

Seed = nhãn Symbol/Entity có trong câu hỏi (khớp nhãn dài trước, nguyên từ, nhãn 1 từ phải ≥ 4 ký tự) + trang của top-3 chunk BM25. Expand BFS 2 hop theo cả hai chiều, bỏ `IN_SECTION`/`NEXT`/`MEMBER_OF`, không đi xuyên node có degree > 40 (trừ seed). Textualize: tối đa 40 fact xếp theo `_edge_score` (llm edge kèm evidence), rồi 6 trang được fact trích nhiều nhất, mỗi trang 1 chunk BM25 tốt nhất. q10 trả lời đúng: seed `ent:map mode`, `ent:3d view` → fact `3D view -[INCOMPATIBLE_WITH]-> map mode`.

- **q11** (gold: `features-pdf-export`, `about-security`, `integrations-third-party-libraries`):
  - Seed: `ent:pdf export`, nhưng kèm 3 seed nhiễu `ent:require`, `ent:party`, `ent:nexus` (nhãn 1 từ do LLM trích) + 3 trang BM25.
  - Subgraph 245 node / 513 cạnh, **có chứa** `page:graph-nexus-features-pdf-export`.
  - Nhưng 6 trang được chọn làm passage là `graph-nexus`, `basics-architecture`, `installing-upgrading`, `examples-paymentsinvestigation`, `about-performance`, `about-security`. Trang `features-pdf-export` bị loại vì ít fact trích nó hơn các trang hub. Không có fact nào mang câu "None. The PDF writer is built into Nexus": lớp LLM chỉ trích quan hệ `REQUIRES`, không có quan hệ để biểu diễn "không cần gì".
  - Kết quả: graph trả lời một phía "Yes, requires PDFKit", **bỏ sót mâu thuẫn**, và chỉ chạm 1/3 trang gold (recall 0,33).
  - Flat top-6 thì có đủ cả 3 trang gold (recall 1,0), nhưng generator cũng chỉ nêu phía PDFKit. `--ask` trên wiki (Part 4) là hệ duy nhất nêu được mâu thuẫn.
- **Bỏ hub cut-off** (`HUB_DEGREE` = ∞) trên q11: subgraph tăng từ 245 → 527 node, 513 → 1425 cạnh (gấp ~2,2–2,8 lần). Context gần như không đổi (2437 → 2561 token) vì vẫn cắt ở 40 fact / 6 trang. Câu trả lời vẫn một phía, nhưng danh sách trang bị kéo về hub và trang lạc đề hơn (`timeline-js-obfuscation-requirements` vào top-6). Cut-off không làm câu trả lời tốt hơn, chủ yếu giảm nhiễu và chi phí duyệt đồ thị.

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 42% | 0% | 1.89 | 1.0 | 52 / 71 | 0.0007 | 0 |
| flat | 94% | 93% | 2.39 | 1.0 | 1005 / 68 | 0.0026 | 0 |
| agentic | **98%** | 92% | 3.18 | 2.2 | 1900 / 90 | 0.0022 | 0 |
| wiki | 78% | 94% | 1.93 | 1.0 | 1868 / 59 | 0.0042 | 0 |
| graph | 90% | 82% | 2.15 | 1.0 | 2632 / 57 | 0.0057 | 0 |
| hybrid | 96% | **98%** | 1.91 | 1.0 | 2773 / 67 | 0.0061 | 0 |

Theo loại câu: aggregation (n=2) agentic 100% · flat/hybrid 75% · wiki 0%; conflict (n=1) **chỉ wiki 100%**, các hệ khác 50%; cross_component (n=3) flat/agentic/graph/hybrid 100%, wiki 67%; multi_hop (n=4) flat/agentic/hybrid 100%, wiki/graph 88%; single_hop (n=13) agentic/hybrid 100%, flat/graph 96%, wiki 85%; unanswerable (n=2) mọi hệ có retrieval 100%, closed_book 0%.

1. **Ai thắng ở loại nào, và vì sao.**
   - **agentic** thắng tổng (98%) và aggregation. Ở q07, judge thấy top-4 chưa đủ, search thêm "centrality measures that ignore link direction" và lấy được câu về eigencentrality mà flat/hybrid bỏ sót (0,5). Ở q02, flat chỉ được 0,5, còn agentic 1,0.
   - **wiki** là hệ duy nhất đúng câu **conflict q11**: bước compile đặt facts của `features-pdf-export` cạnh `third-party-libraries` nên sinh ra dòng `CONFLICT:`. Mọi hệ chunk/graph đều chọn một phía "requires PDFKit".
   - **closed_book** bịa câu trả lời cho cả 2 câu unanswerable (giá license, Svelte). Retrieval + prompt "reply exactly: The documentation does not cover this" là đủ để từ chối đúng.
   - Dự đoán ở mục 0 chỉ đúng một phần: flat **không** thua ở multi_hop / cross_component (100%), vì BM25 với heading chunk đã lấy đủ ít nhất một trang mang đáp án. Flat thua đúng ở aggregation và conflict như dự đoán.
2. **Recall có giải thích được accuracy không? Chỉ một phần.**
   - Hybrid có recall cao nhất (98%) và accuracy cao nhì. Closed_book có recall 0% và accuracy thấp nhất.
   - Nhưng **wiki có recall 94% mà accuracy chỉ 78%**:
     - q21 (recall 1,0, điểm 0): wiki trả lời "The documentation does not cover this" vì `rendering-performance.md` không còn danh sách 17 ngôn ngữ. Bước ghi chú giới hạn ≤ 10 fact / trang nên làm rơi chi tiết dài.
     - q04 (điểm 0): `combos.md` chỉ ghi "có thể dùng lens, concentric, grid", không ghi cái nào là **mặc định**.

     Recall của wiki đo các slug được *trích dẫn* trong trang wiki, không đo chi tiết có còn sống sót sau khi tóm tắt hay không.
   - Ngược lại, agentic có recall 92% (thấp hơn flat) nhưng accuracy cao hơn: thứ quan trọng là đúng *đoạn* chứ không chỉ đúng *trang*.
   - 10 trường hợp recall = 1 mà vẫn < 1 điểm (flat q02, q07, q11; wiki q02, q07, q08, q21; graph q19; hybrid q07, q11) đều do generator bỏ sót hoặc thêm chi tiết, hoặc không nêu mâu thuẫn.
3. **Điểm hoà vốn của wiki / graph.**
   - Tính theo chi phí, **không có điểm hoà vốn**. Wiki (0,0042 USD/câu) và graph (0,0057) đều đắt hơn flat (0,0026) **ở mỗi câu hỏi**, vì context dài hơn, cộng thêm phí index một lần 0,33 USD (wiki) và 0,90 USD (graph). Index không làm truy vấn rẻ đi, nên chi phí tích luỹ không bao giờ cắt nhau với flat.
   - Tính theo **giá mỗi câu trả lời đúng thêm** so với flat:
     - Hybrid: +2 điểm % accuracy, chi thêm 0,0035 USD/câu + 0,90 USD index. Vậy mỗi câu đúng thêm tốn ≈ 0,0035 / 0,02 = **0,18 USD**, cộng 0,90 USD chia đều cho số câu hỏi.
     - Wiki: tổng thấp hơn flat 16 điểm %, chỉ đáng tiền nếu tập câu hỏi thật có nhiều câu loại *conflict*. Với 1 câu conflict đúng thêm (+0,5) đổi lấy mất ~4,5 câu khác, wiki chỉ hoà về accuracy khi tỉ lệ câu conflict ≳ 50%.
   - **Agentic rẻ hơn flat** (0,0022 so với 0,0026, vì judge dùng gpt-4o-mini và context top-4) mà chính xác nhất, không tốn phí index. Đổi lại latency cao hơn 33% (3,18 s so với 2,39 s).
4. **Kiểm tra tay 5 câu: đồng ý với judge 4/5.**
   - wiki q04 = 0 (trả lời "not covered" trong khi đáp án là lens/grid): đồng ý.
   - wiki q21 = 0: đồng ý.
   - graph q07 = 0 ("not covered"): đồng ý.
   - agentic q11 = 0,5 (chọn một phía PDFKit, không nêu mâu thuẫn): đồng ý, đúng quy tắc của `JUDGE_SYSTEM`.
   - **flat q02 = 0,5: không đồng ý.** Câu trả lời có đủ `GraphNexus.mode("canvas")` + "before you create a chart", và các lý do thêm vào (chạy từ file system, VM, font ngôn ngữ) đều có trên trang `integrations-webgl`. Judge phạt vì chúng không có trong đáp án mẫu ngắn, nên lẽ ra là 1.

   Thiên lệch có thể có: judge = generator = gpt-4.1, nên có thể ưu ái văn phong của chính nó. Judge chỉ thấy đáp án mẫu chứ không thấy tài liệu, nên phạt chi tiết đúng nhưng nằm ngoài đáp án mẫu (q02) và không phân biệt được chi tiết đúng với chi tiết bịa.

**Giới hạn của kết quả:**
- Chỉ 25 câu, nhiều loại chỉ có 1–4 câu: conflict n=1, nên "wiki 100%" là 1 câu duy nhất. Một câu đổi điểm làm accuracy dịch 2–4 điểm %.
- Chạy 1 lần, model không cố định temperature. Cache giữ kết quả lặp lại được, nhưng không đo được phương sai.
- Giá token là giá OpenAI thật nhập vào `.env` (gpt-4.1 2/8, gpt-4o-mini 0,15/0,6 USD / 1M token), chưa tính giảm giá cached input.
- Judge là một LLM, sai số khoảng 1/5 câu theo kiểm tra tay.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **agentic RAG trên heading chunk** làm mặc định, kèm **một lượt lint mâu thuẫn kiểu wiki chạy offline** cho đội viết tài liệu."*

Agentic đạt accuracy cao nhất (98%), rẻ nhất trong các hệ có retrieval (0,0022 USD/câu) và không tốn phí index, chỉ đổi lại ~0,8 s latency. Flat (94%) là phương án dự phòng tốt khi cần latency thấp. Graph và hybrid không đáng phí index 0,90 USD trên corpus này: hybrid chỉ hơn flat 2 điểm % mà đắt gấp 2,3 lần mỗi câu, vì tài liệu SDK đã có cấu trúc heading/link tốt và câu hỏi thường nêu đúng tên API. Wiki không nên dùng để *trả lời* (78%, mất chi tiết như danh sách ngôn ngữ q21), nhưng là công cụ duy nhất phát hiện được mâu thuẫn PDF (q11). Giá trị lớn nhất của nó là `_lint.md`, giúp sửa chính tài liệu, sau khi lọc các dòng báo nhầm.
