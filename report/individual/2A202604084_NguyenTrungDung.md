# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Trung Dũng
- MSSV: 2A202604084
- Lớp: L3B
- Repo bài nộp: https://github.com/bomgoa1102/K5-L3L4-Track2-DAY19-NguyenTrungDung-2A202604084-Lakehouse-AI-Data
- Commit được nộp: 8821d6c03c8e6b5f47672b16b76b1983816f3cea
- Môi trường chạy kiểm tra: Python 3.12.3, Linux x86_64, pytest 8.4.2, NumPy 2.0.2.

## 2. Tóm tắt cách làm

Bài thực hành mô phỏng quản lý dữ liệu lakehouse theo phiên bản. Chương trình tạo snapshot cho dữ liệu, lưu run manifest để ghim phiên bản dữ liệu cùng cấu hình model, dimension, prompt và index; sau đó đọc lại snapshot cũ để đối chiếu với dữ liệu mới.

Các phần tiếp theo minh họa sự khác nhau giữa truy cập trực tiếp và qua catalog, quá trình xóa logic rồi dọn file, cập nhật embedding theo hash của nội dung và partition pruning. Phần mở rộng S1 mô phỏng nâng phiên bản bảng từ v2 lên v3.

Engine trong bài dùng JSON/JSONL để mô phỏng một số khái niệm của Iceberg; đây không phải bảng Iceberg chuẩn. Embedder tạo vector xác định từ hash để phục vụ kiểm thử, không phải model Qwen thực tế.

## 3. Kết quả và bằng chứng

Code thực hiện các checkpoint nằm trong lab/src/template.py. Kết quả kiểm thử được lưu trong thư mục lab/results/.

### M1 — Time Travel và Run Manifest


Chương trình nạp corpus phiên bản v1 vào bảng logix.policy_chunks và tạo snapshot đầu tiên. Thông tin của lần chạy, gồm snapshot ID, model, dimension, phiên bản prompt và index, được ghi vào run_manifest.json.

Sau đó, chương trình cập nhật corpus lên v2, đọc lại manifest từ đĩa và dùng snapshot ID trong manifest để truy cập dữ liệu cũ. Kết quả cho thấy:

- Nội dung chính sách COD ở snapshot v1 chứa mức phí 1.5%.
- Nội dung ở snapshot mới nhất chứa mức phí 2.0%.
- Sau khi đọc snapshot v1, snapshot hiện tại vẫn là v2.

Điều này cho thấy thao tác time travel dùng để đọc dữ liệu lịch sử và không tự thay đổi snapshot hiện tại của bảng.

Bằng chứng: lab/results/run_manifest.json, lab/results/pytest-core.txt. Commit thực hiện: c490c02.


### M2 — Direct Path và Catalog

Chương trình đọc dữ liệu qua direct path và thu được 8 dòng. Khi thử ghi qua direct path, thao tác bị từ chối. Sau đó chương trình ghi thêm một dòng qua catalog; bảng có 9 dòng và snapshot được cập nhật.

Trong mô phỏng này, direct path chỉ phục vụ đọc. Catalog quản lý metadata và cho phép ghi thông qua cơ chế commit của engine.

Bằng chứng: lab/results/pytest-core.txt. Commit thực hiện: 70dbd56.

### M3 — Delete-But-Still-There

Chương trình thêm chunk cần thu hồi vào một file riêng, sau đó thực hiện xóa logic. Kết quả quan sát qua test:

1. Sau xóa logic, chunk không còn trong snapshot mới nhất nhưng vẫn đọc được từ snapshot trước đó; file vật lý vẫn tồn tại.
2. Sau khi expire snapshot cũ, snapshot đó không còn đọc được qua catalog; file vật lý vẫn còn.
3. Sau khi chạy remove_orphan_files(), file thu hồi không còn trên đĩa.

Kết quả minh họa rằng xóa logic, loại snapshot khỏi metadata và xóa file vật lý là các bước khác nhau.

Bằng chứng: lab/results/pytest-core.txt. Commit thực hiện: 148a20d.


### M4 — Hash-Keyed Incremental Re-Embed

Chương trình xác định một embedding bằng bộ khóa (chunk_hash, model_id, dimension). Nếu bộ khóa đã tồn tại, chương trình giữ vector cũ; nếu chưa có, chương trình tạo vector mới.

Các test ghi nhận:

- Lần đầu với corpus v1 và dimension 64: 8 lần gọi embedder.
- Sau cập nhật corpus v2: 2 lần gọi cho nội dung thay đổi.
- Khi chuyển sang dimension 128: 8 lần gọi.
- Tổng cộng có 18 hàng embedding, gồm cả vector 64 và 128 chiều.

Embedder trong bài là bộ tạo vector xác định để kiểm thử, không phải model embedding ngữ nghĩa được tải về.

Bằng chứng: lab/results/pytest-core.txt. Commit thực hiện: 0dae94c.



### M5 — Partition Pruning

Dữ liệu được ghi thành bốn file theo bưu cục và vùng. Chương trình lập kế hoạch lọc với depot_id = HN-CG và tiền tố vùng HN.

Lần chạy smoke ghi nhận 3 trong 4 file được bỏ qua. Test xác nhận các chunk khớp là CHUNK-COD-01A và CHUNK-COD-01B. Việc pruning giúp loại các file chắc chắn không phù hợp trước khi đọc nội dung của chúng.

Bằng chứng: lab/results/pytest-core.txt. Commit thực hiện: 2783a71.

### Stretch S1: v2→v3 (tùy chọn, +5)

Chương trình tạo bảng ở format v2, nạp dữ liệu, nâng bảng lên v3 và xóa một chunk. Hai test stretch xác nhận:

- Snapshot v2 đọc được 8 dòng.
- Snapshot v3 đọc được 7 dòng.
- Các dòng sau nâng cấp có _row_id.
- Có sidecar JSON mô phỏng deletion vector.

Sidecar này là mô phỏng trong engine của bài, không phải file Puffin chuẩn.

Bằng chứng: lab/results/pytest-stretch.txt. Commit thực hiện: 14c2736.

## 4. Quyết định kỹ thuật

Trong M4, chương trình giữ lại các hàng embedding cũ và chỉ tạo thêm embedding khi bộ khóa (chunk_hash, model_id, dimension) chưa tồn tại.

Ví dụ, nếu nội dung của một chunk thay đổi, hash của nó cũng thay đổi, nên chương trình tạo vector mới. Nếu nội dung giữ nguyên và model cùng dimension không đổi, chương trình có thể dùng lại vector đã có. Khi dimension đổi từ 64 sang 128, dimension mới làm bộ khóa khác đi, vì vậy chương trình tạo vector 128 chiều và vẫn giữ vector 64 chiều.

Quyết định này giúp tránh tính lại các vector không đổi và hỗ trợ hai dimension cùng tồn tại trong giai đoạn chuyển đổi. Đổi lại, dữ liệu cũ tiếp tục chiếm dung lượng; một hệ thống thực tế cần quy định khi nào có thể xóa vector không còn được sử dụng.

## 5. Khó khăn và cách xử lý

Trong quá trình làm bài, tôi gặp khó khăn khi tìm hiểu một số khái niệm và theo dõi luồng chạy của chương trình. Tôi đã đọc tài liệu, xem code và hỏi Codex để hiểu thêm trước khi tiếp tục thực hiện bài.

## 6. Tự đánh giá và sử dụng AI

Tôi đã thực hiện các checkpoint M1–M5 và phần mở rộng S1. Các log trong thư mục `lab/results/` ghi nhận 8 test core, 20 test edge và FROZEN, cùng 2 test stretch đạt. Tôi cần tiếp tục đối chiếu từng checkpoint với rubric và đảm bảo có thể tự giải thích cách làm, kết quả và giới hạn của mô phỏng; kết quả test không thay thế việc kiểm tra code và vấn đáp.

Trong quá trình làm bài, tôi dùng Codex để hỏi đáp về định nghĩa và luồng chạy của code. Tôi cũng dùng Gemini hỗ trợ diễn đạt nội dung mục báo cáo. Tôi không dùng AI để tạo hoặc sửa kết quả kiểm thử hay bịa bằng chứng. Các kết quả được dẫn từ log trong repo; tôi cần tự đọc lại code, chạy kiểm thử và đối chiếu kết quả để xác nhận mình hiểu bài.

## 7. Tài liệu tham khảo

- README.md: tổng quan bài lab, cấu trúc repo và các lệnh kiểm tra.
- docs/student_guide.md: hướng dẫn thực hiện từng milestone và stretch.
- docs/CHECKPOINTS.md: mục tiêu và điều kiện hoàn thành từng checkpoint.
- docs/RUBRIC.md: tiêu chí đánh giá và bằng chứng cần nộp.
- docs/RULES.md: quy định làm bài, sử dụng AI và bảo vệ các file FROZEN.
- lab/src/lakehouse_engine.py: các API của engine mô phỏng được sử dụng trong bài.
- Codex: công cụ AI được dùng để hỏi đáp luồng chạy, kiểm thử.
- Google: tra các tài liệu liên quan tới data lake.