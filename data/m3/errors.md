# Error Log

Những phân tích, nhận xét các lỗi của LambdaMART và những điểm có thể cải thiện của model.

## Phân tích, nhận xét các lỗi:

| Partition | Pool | Rank Gold | entry_title | gold_title | top_title | Nguyên nhân có thể gây ra lỗi |
|---|---|---|---|---|---|---|
| `test` | `auto` | `2` | "Sharp Davies-Gaffney-Grigor’yan lemma on graphs" | "Sharp Davies–Gaffney–Grigor’yan Lemma on graphs" | "Davies-Gaffney-Grigor'yan Lemma on Graphs" | gold_title có đủ từ "Sharp" và khớp đúng dấu en-dash - / apostrophe ’, nhưng top_title rút gọn "Sharp" lại trùng tác giả/năm hoặc có đặc trưng phụ nhỉnh hơn khi identifier bị ẩn. |
| `test` | `manual` | `3` | "All-Electron Self-Consistent GW Approximation: Application to Si, MnO, and NiO" | "All-Electron Self-Consistent GW Approximation: Application to Si, MnO, and NiO" | "Quasiparticle self-consistent GW theory." | Cả hai đều thuộc chủ đề GW approximation trong vật lý chất rắn/lượng tử (nhiều khả năng cùng tác giả/nhóm nghiên cứu hoặc cùng năm); thiếu tín hiệu tiêu đề và mã định danh nên rơi xuống hạng 3. |
| `valid` | `manual` | `2` | "Iterative Hessian Sketch: Fast and Accurate Solution Approximation for Constrained Least-Squares" | "Iterative Hessian Sketch: Fast and Accurate Solution Approximation for Constrained Least-Squares" | "Newton Sketch: A Near Linear-Time Optimization Algorithm with Linear-Quadratic Convergence" | Cùng họ bài toán tối ưu số học / sketching (Hessian Sketch vs Newton Sketch), dễ trùng nhóm tác giả/năm; khi ẩn định danh và tiêu đề, mô hình xếp nhầm bài lân cận lên top 1. |
| `test` | `auto` | `2` | "Mitigating over-smoothing and over-squashing using augmentations of forman-ricci curvature" | "Mitigating over-smoothing and over-squashing using augmentations of forman-ricci curvature" | "Effective Structural Encodings via Local Curvature Profiles" | Hai bài đều về curvature / structural encoding trên đồ thị (GNN); khả năng cao cùng năm/nhóm tác giả nên bị hoán đổi vị trí hạng 1–2.
| `test` | `auto` | `2`	| "Effective Structural Encodings via Local Curvature Profiles" | "Effective Structural Encodings via Local Curvature Profiles" | "Mitigating Over-Smoothing and Over-Squashing using Augmentations of Forman-Ricci Curvature" | Cặp đối xứng trực tiếp với dòng 3: hai bài này đẩy nhau lên top 1 cho đối phương. Đây là dấu hiệu điển hình của việc dùng đặc trưng cấp bài báo / tác giả / năm không phân biệt được hai bài cùng tác giả trong cùng năm (hoặc feature không bất đối xứng theo hướng entry -> candidate).
| `valid` | `auto` | `2` | "Generative quantum machine learning via denoising diffusion probabilistic models" | "Generative quantum machine learning via denoising diffusion probabilistic models" | "Holographic deep thermalization for secure and efficient quantum random state generation" | Cả hai thuộc nhánh quantum machine learning / quantum information, dễ trùng tác giả/năm hoặc ứng viên top_title có điểm đặc trưng phụ (như độ dài/tần suất/năm) cao hơn khi tiêu đề & ID bị ẩn.
`test` | `auto`	| `2` | "AM-Thinking-v1: Advancing the Frontier of Reasoning at 32B Scale" | "AM-Thinking-v1: Advancing the Frontier of Reasoning at 32B Scale" | "Not All Correct Answers Are Equal: Why Your Distillation Source Matters" | Hai bài cùng chủ đề LLM reasoning / distillation, có thể cùng nhóm tác giả/năm; khi mất ID và tiêu đề, mô hình ưu tiên ứng viên có điểm đặc trưng ngữ cảnh/tác giả/năm cao hơn.
| `valid` | `auto` | `2` | "The characteristic mapping method for the linear advection of arbitrary sets" | "The characteristic mapping method for the linear advection of arbitrary sets" | "A Characteristic Mapping Method for the two-dimensional incompressible Euler equations" | Rất giống trường hợp cùng tác giả / cùng năm / cùng chuỗi nghiên cứu về characteristic mapping method (linear advection vs 2D incompressible Euler).

## Nguyễn nhân xảy ra các lỗi:

1. Không tách bạch được hai công trình cùng tác giả trong cùng năm: Khi một tác giả xuất bản nhiều bài trong cùng một năm (đặc biệt rõ ở dòng 3 & 4, hoặc các bài cùng dòng nghiên cứu như dòng 1, 2, 7), các đặc trưng kiểu trùng họ tác giả hoặc lệch năm bằng 0 cho giá trị giống hệt nhau giữa gold và top_title khác. Nếu mô hình thiếu các đặc trưng phân biệt chi tiết hơn (từ khóa đặc thù, thứ tự tác giả, venue/loại tài liệu, độ khớp cấu trúc tên), nó dễ xếp nhầm.

2. Độ lệch giữa auto và manual: Phần lớn lỗi trong file nằm ở pool = auto (6/8 ca), trong khi manual chỉ có 2 ca (dòng 1 ở test và dòng 2 ở valid). Điều này cho thấy mô hình có thể đang chịu ảnh hưởng từ phân phối hoặc độ nhiễu của nhãn tự động nếu huấn luyện/trộn chung mà chưa cân bằng trọng số hoặc kiểm tra kỹ.

3. Tín hiệu phân biệt bị che khuất trong ablation (hidden_identifiers & hidden_identifiers_and_title): Khi ẩn identifier và làm yếu/ẩn tiêu đề, các đặc trưng mạnh nhất bị loại bỏ, khiến những đặc trưng yếu hơn (như trùng tác giả, trùng năm, độ dài chuỗi, hoặc các đặc trưng thống kê trên candidate) chi phối thứ hạng.

4. Bản chất hàm mất mát xếp hạng (LambdaRank / NDCG): LambdaMART tối ưu thứ hạng trong từng nhóm ứng viên (query_group), nhưng nếu độ chênh lệch điểm giữa ứng viên đúng và ứng viên nhiễu quá nhỏ trong tập huấn luyện, hoặc mô hình học thiên lệch về một số đặc trưng tần suất cao của tập auto (6/8 lỗi nằm ở pool = auto), một nhiễu nhỏ cũng đủ đẩy gold xuống hạng 2–3.

## Cách cải thiện về chuẩn hóa văn bản và đặc trưng:

1. Chuẩn hóa ký tự sâu hơn trước khi so sánh: Ở dòng 0, dấu gạch ngang (- vs –), dấu nháy (’ vs ') và chữ hoa/thường tạo ra sai khác không cần thiết. Hãy chuẩn hóa Unicode (NFKC), gộp mọi loại dash/hyphen/apostrophe về một ký tự chuẩn và hạ chữ thường cho các đặc trưng so khớp văn bản.

2. Thêm đặc trưng phân biệt khi trùng tác giả & cùng năm:

- Tỷ lệ trùng từ khóa/n-gram nội dung tiêu đề (kể cả khi title bị ẩn ở một số thiết lập, nếu có dữ liệu phụ hoặc đặc trưng tương đồng chuẩn hóa), Jaccard/token overlap sau khi bỏ stopwords chung của lĩnh vực.

- Tín hiệu so sánh chênh lệch điểm giữa ứng viên tốt nhất và ứng viên thứ hai (margin) hoặc thứ hạng tương đối trong cùng nhóm citation.

- Tránh để các đặc trưng nhạy cảm theo arxiv_id / thứ tự danh sách ứng viên tạo thiên vị vị trí (position bias) không mong muốn.