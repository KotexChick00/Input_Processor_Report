# Bàn giao: báo cáo đồ án chuyên ngành CO4029 (InputProcessor)

Ngày cập nhật: 2026-12-10. Repo: `InputProcessor_REPORT` (LaTeX). Repo mã nguồn mà báo cáo mô tả: `D:\InputProcessor` (C++20, engine ECS + Editor wxWidgets); báo cáo phải khớp `CLAUDE.md` của repo đó.

Đề tài (mã `HK261-DAGD1-045`): **Viết chương trình hiển thị các dạng file mô hình trong đồ họa máy tính.** GVHD: ThS. Trần Giang Sơn. Sinh viên: Hoàng Ngọc Trần Huy (2211170), Trịnh Việt Cường (2210447). Báo cáo định vị sản phẩm là **trình xem mô hình 3D** xây trên một engine nhỏ kèm Editor.

## 1. Hiện trạng

Báo cáo biên dịch được: 66 trang vật lý (đo lại 10/12/2026 sau khi thêm chương 6 và 7). Đánh số theo template khoa (`\frontmatter`/`\mainmatter`): trang bìa không số; trang phân công hiện "Trang 1"; từ lời cảm ơn trở đi là số La Mã (i, ii, ...) và footer chỉ ghi "Trang iv", không có tổng; từ chương 1 là số Ả Rập từ 1, footer ghi "Trang x/56" (56 trang nội dung). Cờ `\ifnoidungchinh` trong `main.tex` bật tổng `/N` cho phần nội dung. Đã kiểm bằng `pdftotext` ngày 10/12/2026: trang PDF 6 đến 10 ghi iv đến viii, trang 11 đến 66 ghi 1/56 đến 56/56; các trang lời cảm ơn, lời cam đoan, tóm tắt (i đến iii) không hiện footer. Thứ tự biên dịch: `pdflatex main`, `biber main`, rồi `pdflatex main` hai lần. Thiếu `biber` thì trích dẫn hiện tên khóa thay vì số `[n]`.

Bài mẫu đối chiếu: `examples/2212243_2212432_DACN_251.pdf` (Secret Tea, 75 trang vật lý, 66 trang nội dung; thư mục `examples/` nằm ở repo gốc, chưa được theo dõi bởi git). Template khoa: thư mục `template/` (giải nén từ `HCMUT_Thesis_Dissertation_Template.zip`).

### Đã làm

- **Thông tin đề tài** trong `thongtin.tex`: tên đề tài, GVHD, hai sinh viên, lớp/nhóm `DAGD1-045` (tách từ mã `HK261-DAGD1-045`, cần xác nhận). Đã xóa dòng SV3 ở `front/bia.tex`, `front/phancong.tex`, `front/loicamdoan.tex`.
- **Chương 1** viết lại theo bài mẫu và theo hướng trình xem mô hình:
  - 1.1 Đặt vấn đề: bài toán nhiều định dạng mô hình, số liệu Perforce 2025 (Unreal 65%, Unity 53%, engine tự xây dựng 14%) và JetBrains 2025, tiêu chuẩn ISO/IEC 12113 cho glTF, hai biểu đồ `pgfplots` (`fig:engine-perforce`, `fig:engine-jetbrains`).
  - 1.2 Lý do chọn: ba lý do dạng đoạn.
  - 1.3 Mục tiêu: 1.3.1 ba mục tiêu tổng quát; 1.3.2 bảng M1 đến M6 (`tab:muctieu`).
  - 1.4 Phạm vi: 1.4.1 công nghệ và nền tảng (8 định dạng Editor mở được: glTF, GLB, FBX, OBJ, DAE, 3DS, STL, PLY); 1.4.2 chức năng.
  - 1.5 Bố cục, 1.6 Kết chương.
- **Tóm tắt** (`front/tomtat.tex`) viết lại theo thứ tự vấn đề, giải pháp, kiểm chứng, hướng tiếp theo, khớp chương 1.
- **Trích dẫn:** chương 1 dùng `\cite` kiểu IEEE (không dùng footnote); thêm `perforce2025`, `jetbrains2025`, `iso12113` vào `references.bib` (24 mục). Màu trích dẫn là xanh dương (`citecolor=blue` trong `main.tex`); chuẩn IEEE không quy định màu, bản in dùng đen, đổi thành `black` nếu cần.
- **Chương 2** viết lại theo bài mẫu (Unity, Unreal Engine, Blender, glTF Sample Viewer; ba hướng tiếp cận; bảng so sánh; kết chương). Đã bỏ Godot.
- **Chương 3** cập nhật cho khớp mã nguồn. Thêm mục 3.10 "Các định dạng tệp mô hình" (nhãn `sec:dinhdang`, bảng `tab:dinhdang`): so sánh 8 định dạng glTF/GLB, FBX, OBJ, DAE, 3DS, STL, PLY về cách lưu, dữ liệu, nguồn gốc; định dạng trao đổi và định dạng của hãng; định dạng chỉ có hình học; quy đổi vật liệu về Phong; dữ liệu bị bỏ khi nhập (khớp `ImportedScene`).
- **Đồng bộ chương 2 đến 7 với chương 1:** sản phẩm gọi là trình xem mô hình 3D trên engine nhỏ kèm Editor; liệt kê đủ 8 định dạng ở chương 3, 4, 6, 7; chương 2 có thêm hàng "Định dạng mô hình mở được" trong bảng so sánh (nội dung hàng này về Unity, Unreal, Blender viết từ hiểu biết chung, chưa đối chiếu tài liệu); chương 7 gắn M1, M3, M5 với vai trò nền của trình xem.
- **Trích dẫn:** `references.bib` hiện có 32 mục. Tám mục thêm cho mục 3.10 (`objspec`, `stlwiki`, `plyspec`, `collada`, `iso17506`, `fbxsdk`, `fbxblender`, `spec3ds`) đều ghi `[CHƯA KIỂM TRA]`: chỉ đọc qua kết quả tìm kiếm; `spec3ds` chỉ đọc được khoảng hai phần ba trang; `stlwiki` là Wikipedia, nên thay bằng nguồn chính thức.
- **Bố cục trang, header, footer** theo `template/` và bài mẫu (xem phần "Điều cần giữ").
- **Bìa** (`front/bia.tex`): sửa khung cho tiêu đề không đè vạch khung (khung 20mm đến 200mm, quanh vùng chữ 30mm đến 190mm; tên đề tài trong `parbox` 0,86 bề rộng chữ). Khung vẽ bằng `tikz` `remember picture`, cần biên dịch hai lượt mới hiện đúng. Chưa thêm dòng HỘI ĐỒNG, GVPB của template.
- **Chương 7** viết lại theo nội dung giảng viên đề xuất (mục 3b): thêm mục 7.1 "Đối chiếu với nhiệm vụ của đề tài" (`sec:nhiemvu`, bảng `tab:nhiemvu`, năm nhiệm vụ giai đoạn đồ án chuyên ngành); kế hoạch 15 tuần đổi tên thành kế hoạch giai đoạn đồ án tốt nghiệp (`sec:kehoach`): tuần 1-2 kiểm chứng tám định dạng, sau đó normal/emissive, PBR, picking, animation, Release/CI, tuần 14-15 báo cáo tốt nghiệp; Gantt khớp bảng. Thứ tự ưu tiên là đề xuất của người soạn, nhóm và GVHD chưa xác nhận.
- **Chương 6, mục "Kiểm chứng theo định dạng"** (`sec:kiemchungdinhdang`, bảng `tab:kiemchung`): nhập thử 10 tệp (một GLB, ba FBX, OBJ, DAE, hai 3DS, STL, PLY) bằng `ModelImport::Load` không cần màn hình, kèm quan sát hiển thị trong Editor ngày 10/12/2026 cho tám tệp ngoài repo (spider.obj đúng texture; spider.fbx mất texture khi ảnh không nằm cạnh; STL rất tối; DAE có xoay -90 độ và co giãn 0,025). Đã thử `animation_with_skeleton.fbx`, bỏ khỏi bảng vì không trực quan. Ảnh chụp viewport tám tệp nằm ở `figures/chuong06/` (hình `fig:dinhdang`, ba cột); quy ước: ảnh xếp theo chương vào `figures/chuongNN/`, tham chiếu bằng `chuongNN/tên.png` (`\graphicspath` trỏ `figures/`). Ảnh `fbx-spider.png` có thêm đèn do người chụp tạo; chụp lại sau khi có texture cạnh tệp.
- **Model mẫu và test** ở repo mã nguồn: `tests/assets/models/<định dạng>/` (obj, fbx, dae, 3ds, stl, ply, kèm texture) và test `ModelImportFormats` trong `tests/test_editor.cpp`, đã merge vào `master` (commit `77065bb`; `test_editor` đạt 13 test, 330 check). Số liệu ở bảng `tab:kiemchung` khớp test này.

### Còn phải điền

Tìm chuỗi `CẦN` hoặc `\TODO{` trong các file `.tex`. Hiện có 26 chỗ `\TODO` và 4 khung ảnh rỗng `\hinhcho` (đếm bằng grep ngày 10/12/2026 sau khi sửa chương 6 và 7; bảng dưới đã cập nhật).

| Tệp | `\TODO` | `\hinhcho` |
|---|---|---|
| `front/loicamon.tex` | 1 | 0 |
| `front/phancong.tex` | 5 | 0 |
| `front/tomtat.tex` | 1 | 0 |
| `chapters/02-he-thong-lien-quan.tex` | 1 | 0 |
| `chapters/04-phan-tich-yeu-cau.tex` | 1 | 0 |
| `chapters/05-thiet-ke-giai-phap.tex` | 1 | 1 |
| `chapters/06-hien-thuc-kiem-thu.tex` | 4 | 3 |
| `chapters/07-tong-ket-ke-hoach.tex` | 11 | 0 |
| `chapters/phuluc.tex` | 1 | 0 |

## 2. Việc cần nhóm cung cấp

- **Phân công và tỉ lệ đóng góp** của hai sinh viên: `front/phancong.tex` (đầu việc, tỉ lệ, ngày ký) và cột người phụ trách ở chương 7.
- **Lời của nhóm:** đoạn "điều nhóm học được" (chương 7, cuối), lý do thật của D1 đến D8 (chương 5, đầu; hiện soạn từ mã nguồn và git), lý do tháng 10 chỉ có 6 commit (chương 7).
- **Số đo trên máy nhóm:** cấu hình máy (CPU, GPU, RAM, hệ điều hành, phiên bản OpenGL), FPS, thời gian nạp model (chương 6). Từ đó đặt ngưỡng NFR5 (chương 4) và thêm câu kết quả vào tóm tắt.
- **Ảnh chụp Editor** (Hierarchy, Inspector, gizmo, alpha, shadow, model được nhập) để thay 4 `\hinhcho` và ảnh ở phụ lục.
- **Xác nhận với GVHD:** tên đề tài và mã lớp/nhóm; kiểu tiêu đề chương (xem mục 3); có giữ mục "Bố cục báo cáo" không.

## 3. Khác biệt còn lại so với bài mẫu và template

1. **Hình minh họa.** Bài mẫu có khoảng 40 hình; bài này mới có 2 biểu đồ ở chương 1 cộng các sơ đồ ở chương 3 và 5, còn 4 khung rỗng và chưa có ảnh Editor thật. Đây là chênh lệch lớn nhất về số trang (49 so với 66).
2. **Chương 5.** Bài mẫu có chương đặc tả use-case: use-case, sequence diagram, component diagram, thiết kế giao diện. Chương 5 ở đây là thiết kế giải pháp (3 tầng, D1-D8, các mô-đun), chưa đủ sequence diagram (mở model; chọn và kéo gizmo), component diagram hay thiết kế giao diện.
3. **"Kết chương".** Đã có ở cả bảy chương (mục này từng ghi thiếu chương 3 đến 7, nay đã lỗi thời). Cần đọc lại để kết chương 3 nhắc tới mục 3.10 nếu muốn.
4. **Chương 7.** Bài mẫu chia "đã hoàn thành" và "chưa hoàn thành", có bảng kế hoạch theo tuần và Gantt theo giai đoạn. Cột "Mức đạt" M1-M6 đã có nội dung, còn thiếu người phụ trách và Gantt.
5. **Kiểu tiêu đề chương.** Bài mẫu: chữ thường, căn trái, số không có dấu chấm. Khung hiện tại: IN HOA, căn giữa, "1.". Preamble lấy từ template gốc của khoa; hỏi GVHD theo mẫu hay theo template trước khi đổi.
6. **Bìa.** Template có thêm dòng HỘI ĐỒNG, GVPB và các gạch trang trí; bìa hiện tại theo bố cục bìa của nhánh `main` cũ (đã sửa lỗi khung đè tiêu đề, xem "Đã làm"). Template dùng lớp `book` với `\chapter`, báo cáo dùng `article` với `\section`: chưa đổi.
7. **Trang "Bảng phân công".** Bài mẫu không có trang này. Bỏ hoặc dời xuống phụ lục nếu GVHD không yêu cầu; dùng form riêng của GVHD nếu có.
8. **Lời cam đoan.** Bài mẫu có 6 ý; chưa đối chiếu `front/loicamdoan.tex`.
9. **Nguồn web.** Bài mẫu dùng chú thích chân trang kèm "truy cập ngày ..."; ở đây dùng `biblatex` kiểu IEEE, ngày truy cập ghi trong `note` của `references.bib`.
10. **Định vị đề tài.** Đã đồng bộ chương 2 đến 7 với chương 1 (commit `bbfa374`). Còn cần đọc lại toàn văn một lượt để thống nhất thuật ngữ ("model" hay "mô hình", "trình xem" hay "Editor") và rà phần tóm tắt.

## 3b. Chuẩn kiến thức của đề tài (do nhóm cung cấp ngày 10/12/2026)

Mô tả đề tài đã đăng ký: nghiên cứu và xây dựng chương trình đọc, xử lý, hiển thị các dạng file mô hình 3D; tìm hiểu cấu trúc dữ liệu file mô hình, phân tích dữ liệu hình học, vật liệu, tọa độ texture, thông tin ánh sáng; dùng biến đổi ma trận, phép chiếu, xử lý lưới đa giác, hiển thị bằng GPU; người dùng xoay, phóng to, thu nhỏ, đổi góc nhìn camera; kết quả là công cụ trực quan để kiểm tra và trình diễn mô hình 3D.

**Giai đoạn 1 (ĐACN), đây là giai đoạn báo cáo này thuộc về:**

| Nhiệm vụ của đề | Báo cáo đáp ứng ở | Tình trạng |
|---|---|---|
| Tìm hiểu định dạng các dạng file mô hình | Chương 3, mục 3.10 (mới) | Đã có bảng so sánh 8 định dạng; nguồn chưa kiểm; cần thêm kết quả mở thử từng định dạng ở chương 6 |
| Tìm hiểu kỹ thuật đồ họa xử lý và hiển thị mô hình | Chương 3 (ma trận, MVP, Phong, bóng, alpha, UV, camera, chọn bằng tia) | Đủ |
| Tìm hiểu thư viện OpenGL | Chương 3, mục "Pipeline OpenGL" | Ngắn; có thể mở rộng (VAO/VBO, shader, uniform block) nếu GVHD muốn |
| Viết chương trình demo | Chương 5, 6 | Vượt mức: engine ECS phân tầng và Editor, 8 định dạng, bóng đổ, 4 bộ test |
| Viết báo cáo đồ án chuyên ngành | Toàn bộ | Còn các mục ở phần "Còn phải điền" |

**Giai đoạn 2 (ĐATN):** viết chương trình hiển thị các dạng file mô hình, viết báo cáo tốt nghiệp. Phần chương trình về cơ bản đã có từ giai đoạn 1.

**Tài liệu tham khảo của đề** (đối chiếu với `references.bib`):
1. Interactive Computer Graphics, Edward Angel (đề ghi "Engel"; tên đúng của tác giả cần kiểm trên sách) — chưa trích
2. OpenGL Programming Guide, Kessenich, Sellers — chưa trích
3. OpenGL Superbible, Wright, Haemel, Sellers, Lipchak — chưa trích
4. Computer Graphics Programming in OpenGL with C++, V. Scott Gordon, John Clevenger — chưa trích
5. Learn OpenGL, Joey de Vries — đã trích (`learnopengl`)

Chỉ trích những sách nhóm thật sự đã dùng, ở đúng nội dung đã dùng (ví dụ ma trận và phép chiếu, pipeline OpenGL).

**Cách viết "đọc được hầu hết định dạng":** Assimp đọc nhiều định dạng hơn 8 định dạng trong bảng, nhưng báo cáo chỉ nên khẳng định 8 định dạng mà hộp thoại mở tệp của Editor liệt kê (`WxEditorWindow.cpp`), và chỉ ghi "đạt" cho định dạng đã mở thử một tệp thật. Mục 3.9 đã nêu nguyên tắc này; chương 6 chưa có bảng kết quả theo định dạng.

## 4. Việc cần làm, theo thứ tự đề nghị

1. Gửi phân công và tỉ lệ đóng góp; điền `front/phancong.tex` và chương 7.
2. Chụp ảnh Editor thật và thay các `\hinhcho`. Thêm ảnh/sơ đồ cho các chương khác.
3. Chương 5: thêm sequence diagram, component diagram, thiết kế giao diện; mỗi use-case một bảng đặc tả. Cả nhóm đọc lại lý do chọn của D1-D8.
4. Chương 6: ghi phiên bản thư viện từ `vcpkg.json`, chép lệnh biên dịch từ README của repo mã nguồn và chạy thử, đo hiệu năng (NFR5 ở chương 4 đang chờ ngưỡng).
5. Chương 2: mở từng nguồn trích dẫn và đối chiếu số phiên bản, giấy phép, yêu cầu phần cứng với tài liệu chính thức.
6. (Đã làm) Đồng bộ cách gọi sản phẩm ở chương 2 và 7 với chương 1.
7. Chương 7: điền cột nhân sự của bảng kế hoạch tuần, phân công và rủi ro (đã có khung và mục 7.1 đối chiếu nhiệm vụ).
8. (Đã có) "Kết chương" ở các chương 3 đến 7.
8b. **Làm một phần:** chương 6 đã có bảng kiểm chứng theo định dạng (`tab:kiemchung`) và quan sát hiển thị tám tệp. Còn thiếu: mở lại `Cube.fbx` và `TestCharacter.glb` trong Editor; mở lại `spider.fbx` và `cube_with_diffuse_texture.3DS` sau khi có texture cạnh tệp (đã copy vào `tests/assets/models`) để xác nhận texture hiện; chụp ảnh các kết quả thay `\hinhcho`; kiểm giấy phép các tệp mẫu của Assimp. Mở từng nguồn của mục 3.10 để đối chiếu, nhất là `spec3ds` (có khối texture không) và `stlwiki`.
8c. **Mới:** trích các sách của đề (mục 3b) ở chương 3 hoặc phần OpenGL, chỉ những sách đã dùng.
8d. **Mới:** chương 2, thêm ảnh giao diện cho Unity, Unreal Engine, Blender, glTF Sample Viewer (mỗi hệ thống một ảnh), vì chương đang mô tả bố cục Hierarchy, Inspector, Scene view hoàn toàn bằng chữ. Tự chụp màn hình khi chạy từng phần mềm, ghi phiên bản và "Nguồn: ảnh chụp của nhóm"; không chép ảnh từ web nếu chưa có phép. Unreal cần máy mạnh (tài liệu Epic khuyến nghị 32 GB RAM); nếu không chạy được thì dùng ảnh có nguồn rõ hoặc bỏ ảnh Unreal. Chỉ dùng logo thì sạch hơn nhưng không thay được ảnh giao diện; logo là nhãn hiệu đã đăng ký, nếu dùng thì lấy từ trang truyền thông chính thức của hãng và kiểm điều khoản thương hiệu (chưa tra). Nên có `\hinhcho` làm khung tạm cho đến khi có ảnh.
9. Phụ lục A (cây thư mục repo) và B (phím tắt, ảnh chụp). Phụ lục C đã có.
10. Viết lại tóm tắt sau cùng với số liệu đo được.
11. Chạy `citation-check` trên `references.bib`; mục ghi `[CHƯA KIỂM TRA]` cần đối chiếu. Riêng `iso12113` mới đối chiếu qua tìm kiếm, cần mở trang ISO xác nhận lại.
12. Trước khi nộp: gỡ mọi `\TODO` đỏ, biên dịch đủ lượt, rà chính tả và thuật ngữ cho thống nhất (ví dụ "model" hay "mô hình").

## 5. Điều cần giữ khi sửa

- Nội dung kỹ thuật phải khớp `CLAUDE.md` của repo mã nguồn: một namespace `CoreEngine` cho `Core/`; tầng `Core` ← `Domain` ← `Editor`; client không thấy system; hiện chỉ có OpenGL 4.1 và wxWidgets; importer đi qua `AssimpSceneImporter` → `ModelNodeBuilder`.
- Giới hạn đã nêu ở chương 7 (không animation/xương, không normal map, Phong chưa PBR, sắp xếp trong suốt theo mesh, chọn bằng hộp bao, chưa có bản Release và CI) cần được kiểm lại với mã nguồn trước khi nộp.
- Macro dùng chung ở `macros.tex`: `\TODO{}` (chữ đỏ, tìm bằng "CẦN"), `\code{}`, `\hinhcho{caption}{label}{gợi ý}`. Khi có ảnh thật, thay `\hinhcho` bằng `figure` + `\includegraphics`.
- Nhãn chương 1 được các chương khác tham chiếu: `ch:gioithieu`, `tab:muctieu`. Mã M1 đến M6 được chương 2 và 7 dùng; không đổi mã khi sửa bảng.
- Số đo trang nằm ở dòng `geometry` và khối `fancyhdr` trong `main.tex`; `\headheight` phải đủ cho logo, nếu không `fancyhdr` báo cảnh báo ở mọi trang. Màu liên kết nằm ở khối `\hypersetup` cùng file.
- Số liệu ở chương 1 đã đối chiếu: Perforce (bản PDF 2025, các số 65%, 53%, 14%, 11%, 63%, 47%) và JetBrains (trang gốc). Không thêm số liệu AAA nếu không kèm lưu ý khảo sát có ít người trả lời từ AAA.

## 6. Chưa kiểm chứng

- Chưa đọc nửa sau các chương 5, 6, 7 và `references.bib` từng mục (ngoài ba mục mới của chương 1).
- Chưa đối chiếu số liệu trong chương với repo mã nguồn (số test, số tài liệu `docs/`, định dạng được hỗ trợ ở chương 3 đến 7).
- Chưa biết khoa có yêu cầu riêng cho kỳ HK261 ngoài template và bài mẫu đã có.
- Mã lớp/nhóm `DAGD1-045` là suy luận từ mã đề tài, chưa xác nhận.
