# Bàn giao: báo cáo đồ án chuyên ngành CO4029 (InputProcessor)

Ngày cập nhật: 2026-12-10. Repo: `InputProcessor_REPORT` (LaTeX). Repo mã nguồn mà báo cáo mô tả: `D:\InputProcessor` (C++20, engine ECS + Editor wxWidgets); báo cáo phải khớp `CLAUDE.md` của repo đó.

## 1. Hiện trạng

Báo cáo biên dịch được: 53 trang vật lý, gồm 9 trang đầu (số La Mã) và 44 trang nội dung (footer ghi "Trang x/44", cùng cách đếm với bài mẫu Secret Tea). Thứ tự biên dịch: `pdflatex main`, `biber main`, rồi `pdflatex main` hai lần. Thiếu `biber` thì trích dẫn hiện tên khóa thay vì số `[n]`.

Bài mẫu đối chiếu: `examples/2212243_2212432_DACN_251.pdf` (Secret Tea, 75 trang vật lý, 66 trang nội dung). Template khoa: thư mục `template/` (giải nén từ `HCMUT_Thesis_Dissertation_Template.zip`).

### Đã làm

- **Chương 2** viết lại theo cách trình bày của bài mẫu: đoạn mở đầu, mỗi hệ thống (Unity, Unreal Engine, Blender, glTF Sample Viewer) một mục có Giới thiệu / Ưu điểm / Nhược điểm dạng gạch đầu dòng, ba hướng tiếp cận mỗi hướng có ưu / nhược / kết luận, bảng so sánh, kết chương. Đã bỏ Godot.
- **Chương 3** cập nhật cho khớp mã nguồn, theo cấu trúc bài mẫu.
- **Bố cục trang** theo `template/`: A4, vùng chữ 160 x 247 mm, lề trái 30, phải 20, trên 20, dưới 30 mm.
- **Header và footer** theo bài mẫu Secret Tea: header có logo HCMUT, "Trường Đại Học Bách Khoa - Đại học Quốc gia TP.HCM", "Khoa Khoa Học & Kỹ Thuật Máy Tính" và đường kẻ; footer có "Báo cáo Đồ án chuyên ngành (CO4029) - HK261" bên trái, "Trang x/N" bên phải. Học kỳ lấy từ `\KhoaHoc` trong `thongtin.tex`.
- **Bìa** và **bảng phân công**: sửa phần bảng thông tin bị tràn khung / tràn lề phải.
- **Trích dẫn:** 21 khóa dùng trong bài đều có trong `references.bib`, không còn `[?]`.

### Còn phải điền

Tìm chuỗi `CẦN` hoặc `\TODO{` trong các file `.tex`. Hiện có 36 chỗ `\TODO` và 4 khung ảnh rỗng `\hinhcho`.

| Tệp | `\TODO` | `\hinhcho` |
|---|---|---|
| `thongtin.tex` | 9 | 0 |
| `front/loicamon.tex` | 1 | 0 |
| `front/phancong.tex` | 7 | 0 |
| `front/tomtat.tex` | 1 | 0 |
| `chapters/02-he-thong-lien-quan.tex` | 1 | 0 |
| `chapters/04-phan-tich-yeu-cau.tex` | 1 | 0 |
| `chapters/05-thiet-ke-giai-phap.tex` | 1 | 1 |
| `chapters/06-hien-thuc-kiem-thu.tex` | 4 | 3 |
| `chapters/07-tong-ket-ke-hoach.tex` | 10 | 0 |
| `chapters/phuluc.tex` | 1 | 0 |

## 2. Khác biệt còn lại so với bài mẫu và template

1. **Hình minh họa.** Bài mẫu có khoảng 40 hình (ảnh chụp, sơ đồ, Gantt); bài này còn 4 khung rỗng và chưa có ảnh Editor thật. Đây là chênh lệch lớn nhất về số trang (44 so với 66).
2. **Chương 5.** Bài mẫu có chương đặc tả use-case: use-case, sequence diagram, component diagram, thiết kế giao diện. Chương 5 ở đây là thiết kế giải pháp (3 tầng, D1-D8, các mô-đun), chưa có sequence diagram (mở model; chọn và kéo gizmo), component diagram hay thiết kế giao diện.
3. **"Kết chương".** Chương 1 và 2 đã có; chương 3 đến 7 chưa.
4. **Chương 7.** Bài mẫu chia "đã hoàn thành" và "chưa hoàn thành", có bảng kế hoạch theo tuần và Gantt theo giai đoạn. Cột "Mức đạt" M1-M6 còn `\TODO`.
5. **Kiểu tiêu đề chương.** Bài mẫu: chữ thường, căn trái, số không có dấu chấm. Khung hiện tại: IN HOA, căn giữa, "1.". Preamble lấy từ template gốc của khoa; hỏi GVHD theo mẫu hay theo template trước khi đổi.
6. **Bìa.** Template có thêm dòng HỘI ĐỒNG, GVPB và các gạch trang trí; bìa hiện tại theo bố cục bìa của nhánh `main` cũ. Template dùng lớp `book` với `\chapter`, báo cáo dùng `article` với `\section`: chưa đổi.
7. **Trang "Bảng phân công".** Bài mẫu không có trang này. Bỏ hoặc dời xuống phụ lục nếu GVHD không yêu cầu; dùng form riêng của GVHD nếu có.
8. **Lời cam đoan.** Bài mẫu có 6 ý; chưa đối chiếu `front/loicamdoan.tex`.
9. **Nguồn web.** Bài mẫu dùng chú thích chân trang kèm "truy cập ngày ..."; ở đây dùng `biblatex` kiểu IEEE. Nếu cần ngày truy cập, ghi vào các mục trong `references.bib`.

## 3. Việc cần làm, theo thứ tự đề nghị

1. Điền `thongtin.tex` (tên đề tài khớp hệ thống project-cse, GVHD, lớp/nhóm, thành viên, MSSV). Nếu chỉ có 2 sinh viên, xóa dòng SV3 ở `front/bia.tex` và `front/phancong.tex`.
2. Chụp ảnh Editor thật và thay các `\hinhcho` (Hierarchy, Inspector, gizmo, alpha, shadow, model được nhập). Thêm ảnh/sơ đồ cho các chương khác.
3. Chương 5: thêm sequence diagram, component diagram, thiết kế giao diện; mỗi use-case một bảng đặc tả. Cả nhóm đọc lại lý do chọn của D1-D8: phần này soạn từ mã nguồn và git, chưa phải lý do thực tế của nhóm.
4. Chương 6: ghi phiên bản thư viện từ `vcpkg.json`, chép lệnh biên dịch từ README của repo mã nguồn và chạy thử, đo hiệu năng (NFR5 ở chương 4 đang chờ ngưỡng).
5. Chương 2: mở từng nguồn trích dẫn và đối chiếu số phiên bản, giấy phép, yêu cầu phần cứng với tài liệu chính thức.
6. Chương 7: điền "Mức đạt", bảng kế hoạch tuần, phân công và rủi ro.
7. Thêm "Kết chương" cho chương 3 đến 7; đoạn mở đầu nêu nội dung chương.
8. Phụ lục A (cây thư mục repo) và B (phím tắt, ảnh chụp). Phụ lục C đã có.
9. Viết lại tóm tắt sau cùng (200-300 chữ), thêm số liệu đo được.
10. Chạy `citation-check` trên `references.bib`; các mục ghi `[CHƯA KIỂM TRA]` cần đối chiếu.
11. Trước khi nộp: gỡ mọi `\TODO` đỏ, biên dịch đủ lượt, rà chính tả và thuật ngữ cho thống nhất (ví dụ "model" hay "mô hình").

## 4. Điều cần giữ khi sửa

- Nội dung kỹ thuật phải khớp `CLAUDE.md` của repo mã nguồn: một namespace `CoreEngine` cho `Core/`; tầng `Core` ← `Domain` ← `Editor`; client không thấy system; hiện chỉ có OpenGL 4.1 và wxWidgets; importer đi qua `AssimpSceneImporter` → `ModelNodeBuilder`.
- Giới hạn đã nêu ở chương 7 (không animation/xương, không normal map, Phong chưa PBR, sắp xếp trong suốt theo mesh, chọn bằng hộp bao, chưa có bản Release và CI) cần được kiểm lại với mã nguồn trước khi nộp.
- Macro dùng chung ở `macros.tex`: `\TODO{}` (chữ đỏ, tìm bằng "CẦN"), `\code{}`, `\hinhcho{caption}{label}{gợi ý}`. Khi có ảnh thật, thay `\hinhcho` bằng `figure` + `\includegraphics` (hướng dẫn nằm trong chú thích của macro).
- Số đo trang nằm ở dòng `geometry` và khối `fancyhdr` trong `main.tex`; `\headheight` phải đủ cho logo (hiện 32pt), nếu không `fancyhdr` báo cảnh báo ở mọi trang.

## 5. Chưa kiểm chứng

- Chưa đọc `front/loicamdoan.tex`, nửa sau các chương 5, 6, 7 và `references.bib` từng mục.
- Chưa đối chiếu số liệu trong chương với repo mã nguồn (số test, số tài liệu `docs/`, định dạng được hỗ trợ).
- Chưa biết khoa có yêu cầu riêng cho kỳ HK261 ngoài template và bài mẫu đã có.
