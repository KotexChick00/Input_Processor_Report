# Bàn giao: báo cáo đồ án chuyên ngành CO4029 (InputProcessor)

Ngày lập: 2026-12-10. Repo: `InputProcessor_REPORT` (LaTeX). Commit hiện tại: `f6506c1 Khởi tạo bộ khung báo cáo đồ án chuyên ngành CO4029`. Cây làm việc sạch, chưa có thay đổi nào chưa commit tại thời điểm lập file này.

Repo mã nguồn mà báo cáo mô tả: `D:\InputProcessor` (C++20, engine ECS + Editor wxWidgets). Quy tắc kiến trúc của repo đó nằm ở `CLAUDE.md` trong repo mã nguồn; báo cáo phải khớp với file này.

## 1. Hiện trạng

Bộ khung đã có đủ 7 chương, phụ lục, các trang đầu và `references.bib`. Nội dung các chương là bản nháp soạn từ mã nguồn và lịch sử git của repo InputProcessor.

Chưa biên dịch thử. Chưa xác nhận `pdflatex` + `biber` chạy được và số trang cuối cùng.

| Thành phần | Tệp | Số `\TODO` còn lại | Số `\hinhcho` (khung ảnh rỗng) |
|---|---|---|---|
| Thông tin đề tài | `thongtin.tex` | 9 | 0 |
| Lời cảm ơn | `front/loicamon.tex` | 1 | 0 |
| Phân công | `front/phancong.tex` | 7 | 0 |
| Tóm tắt | `front/tomtat.tex` | 1 | 0 |
| Chương 2 | `chapters/02-he-thong-lien-quan.tex` | 1 | 0 |
| Chương 3 | `chapters/03-co-so-ly-thuyet.tex` | 1 | 1 |
| Chương 4 | `chapters/04-phan-tich-yeu-cau.tex` | 1 | 1 |
| Chương 5 | `chapters/05-thiet-ke-giai-phap.tex` | 2 | 3 |
| Chương 6 | `chapters/06-hien-thuc-kiem-thu.tex` | 9 | 3 |
| Chương 7 | `chapters/07-tong-ket-ke-hoach.tex` | 10 | 0 |
| Phụ lục | `chapters/phuluc.tex` | 2 | 0 |

Tìm toàn bộ chỗ còn phải điền: tìm chuỗi `CẦN` hoặc `\TODO{` trong các file `.tex`.

## 2. Đối chiếu với bài mẫu `2212243_2212432_DACN_251.pdf`

Bài mẫu là đề tài Secret Tea (66 trang, HK1 2025-2026). Đã đọc: bìa, lời cảm ơn, lời cam đoan, tóm tắt, mục lục, danh sách hình và bảng, chương 1, 3, 4 (đầu chương), 6 (một phần), 7. Chưa đọc kỹ: chương 2, chương 5, tài liệu tham khảo, phụ lục.

### Sai hoặc lệch

1. Header và footer. Mẫu có header (logo, "Trường Đại Học Bách Khoa - Đại học Quốc gia TP.HCM / Khoa Khoa Học & Kỹ Thuật Máy Tính", đường kẻ) và footer "Báo cáo Đồ án chuyên ngành (CO4029) - HK1 2025 - 2026" bên trái, "Trang x/N" bên phải. `main.tex` mới có `\cfoot{\thepage}`, không có header. Cần `\fancyhead`, `\fancyfoot` và gói `lastpage`.
2. Học kỳ và thời gian. `thongtin.tex` đặt `\KhoaHoc{HK261}` và `\ThangNam{tháng 12 năm 2026}`. Mẫu là HK1 2025-2026, 12/2025. Xác nhận lại kỳ thực tế của nhóm.
3. Bìa. Mẫu có dòng NGÀNH, HỘI ĐỒNG (Hội đồng 2L Đồ án chuyên ngành) và TKHĐ. `front/bia.tex` có "Lớp/Nhóm" và không có ba dòng đó. Thêm `\Nganh`, `\HoiDong`, `\TKHD` vào `thongtin.tex` nếu khoa yêu cầu.
4. Kiểu tiêu đề chương. Mẫu: "1 Giới thiệu", chữ thường, căn trái. Khung hiện tại: IN HOA, căn giữa, số có dấu chấm ("1."). `main.tex` ghi preamble này lấy từ template gốc của khoa. Hỏi GVHD theo mẫu hay theo template trước khi đổi.
5. Trang "Bảng phân công". Mẫu không có trang này. `front/phancong.tex` nằm ngay sau bìa. Bỏ hoặc dời xuống phụ lục nếu GVHD không yêu cầu (chính file đó ghi: dùng form riêng của GVHD nếu có).
6. Chương 5. Mẫu có chương "Đặc tả use-case" gồm use-case, sequence diagram, kiến trúc (component diagram) và thiết kế giao diện. Chương 5 hiện là "Thiết kế giải pháp" (3 tầng, D1–D8, các mô-đun), thiếu sequence diagram và thiết kế giao diện.
7. Chương 2. Mẫu dành mỗi sản phẩm một mục (giới thiệu, ưu điểm, nhược điểm) rồi bảng so sánh. Khung gộp Unity, Godot, Unreal trong một mục, chưa có ưu/nhược từng engine và chưa có bảng so sánh tính năng.
8. "Kết chương". Mẫu có mục này cuối mỗi chương. Khung chưa có.
9. Chương 7. Mẫu chia "đã hoàn thành" và "chưa hoàn thành", có kế hoạch 15 tuần dạng bảng (tuần, công việc, chi tiết, nhân sự, kết quả mong đợi) và Gantt theo giai đoạn. Khung đã có "Giới hạn hiện tại", "Kế hoạch giai đoạn tiếp theo", "Phân công và rủi ro"; chưa kiểm tra có bảng tuần đủ cột như mẫu chưa. Cột "Mức đạt" M1–M6 còn `\TODO`.
10. Lời cam đoan. Mẫu có 6 ý (công trình của chính nhóm; nguồn thông tin chỉ rõ; trích dẫn đúng quy tắc; không sao chép; không trùng bản ở trường khác; chịu trách nhiệm nếu vi phạm). `front/loicamdoan.tex` chưa đối chiếu.
11. Chú thích chân trang. Mẫu dùng footnote có "truy cập ngày ..." cho nguồn web. Khung dùng `biblatex` kiểu IEEE ở cuối bài. Chỉ đổi nếu GVHD yêu cầu.

## 3. Việc cần làm, theo thứ tự đề nghị

1. Biên dịch thử và ghi lại lỗi: `pdflatex main`, `biber main`, `pdflatex main` hai lần.
2. Sửa header, footer, bìa, học kỳ (mục 1–3 ở trên).
3. Điền `thongtin.tex` (tên đề tài khớp hệ thống project-cse, GVHD, thành viên, MSSV). Nếu chỉ có 2 sinh viên: xóa dòng SV3 ở `front/bia.tex` và `front/phancong.tex`.
4. Chương 6: ghi phiên bản thư viện từ `vcpkg.json`, chép lệnh biên dịch từ README của repo mã nguồn và chạy thử, đo hiệu năng (NFR5 ở chương 4 đang chờ ngưỡng).
5. Chụp ảnh Editor thật và thay các `\hinhcho` (Hierarchy, Inspector, gizmo, alpha, shadow, model được nhập).
6. Chương 5: thêm sequence diagram (mở model; chọn và kéo gizmo), component diagram, thiết kế giao diện. Cả nhóm đọc lại lý do chọn của D1–D8: phần này soạn từ mã nguồn và git, chưa phải lý do thực tế của nhóm.
7. Chương 2: kiểm lại từng nhận xét về Unity, Godot, Unreal với tài liệu chính thức; tách ưu/nhược; thêm bảng so sánh.
8. Chương 7: điền "Mức đạt", bảng kế hoạch tuần, phân công và rủi ro.
9. Phụ lục A (cây thư mục repo) và B (phím tắt, ảnh chụp). Phụ lục C đã có.
10. Thêm "Kết chương" cho chương 1–6.
11. Viết lại tóm tắt sau cùng (200–300 chữ), thêm số liệu đo được.
12. Chạy `citation-check` trên `references.bib` (có `gea3`, `rtr4`, `learnopengl`, `phong1975`, `gltfspec`, `kahn1962`, v.v.).

## 4. Điều cần giữ khi sửa

- Nội dung kỹ thuật phải khớp `CLAUDE.md` của repo mã nguồn: một namespace `CoreEngine` cho `Core/`; tầng `Core` ← `Domain` ← `Editor`; client không thấy system; hiện chỉ có OpenGL 4.1 và wxWidgets; importer đi qua `AssimpSceneImporter` → `ModelNodeBuilder`.
- Giới hạn đã nêu ở chương 7 (không animation/xương, không normal map, Phong chưa PBR, sắp xếp trong suốt theo mesh, chọn bằng hộp bao, chưa có bản Release và CI) cần được kiểm lại với mã nguồn trước khi nộp.
- Các macro dùng chung ở `macros.tex`: `\TODO{}` (chữ đỏ, tìm bằng "CẦN"), `\code{}`, `\hinhcho{caption}{label}{gợi ý}`. Khi có ảnh thật, thay `\hinhcho` bằng `figure` + `\includegraphics` (hướng dẫn nằm trong chú thích của macro).

## 5. Chưa kiểm chứng

- Chưa biên dịch; chưa biết có lỗi gói hay font tiếng Việt (`vietnam` + `T5`).
- Chưa đọc `front/loicamdoan.tex`, nửa sau các chương 2, 3, 5, 6, 7 và `references.bib` từng mục.
- Chưa đối chiếu số liệu trong chương với repo mã nguồn (số test, số tài liệu `docs/`, định dạng được hỗ trợ).
- Chưa biết khoa có template hoặc quy định định dạng riêng cho kỳ này.
