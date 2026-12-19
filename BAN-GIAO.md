# Bàn giao: báo cáo đồ án chuyên ngành CO4029 (InputProcessor)

Cập nhật: 2026-12-10. Repo `InputProcessor_REPORT` (LaTeX). Repo mã nguồn mà báo cáo mô tả: `D:\InputProcessor` (C++20, engine ECS + Editor wxWidgets); nội dung kỹ thuật phải khớp `CLAUDE.md` của repo đó.

Đề tài `HK261-DAGD1-045`: **Viết chương trình hiển thị các dạng file mô hình trong đồ họa máy tính.** GVHD: ThS. Trần Giang Sơn. Sinh viên: Hoàng Ngọc Trần Huy (2211170), Trịnh Việt Cường (2210447). Sản phẩm được định vị là **trình xem mô hình 3D** trên một engine nhỏ kèm Editor.

## 1. Hiện trạng

- **Biên dịch:** `pdflatex main`, `biber main`, `pdflatex main` hai lần (bìa dùng `tikz` `remember picture` cần hai lượt). Thiếu `biber` thì trích dẫn hiện tên khóa thay vì `[n]`.
- **Git:** repo report làm việc trên nhánh phái sinh rồi gộp vào `main`. **Quy tắc:** khi người dùng nói "push report lên repo" thì (1) gộp nhánh hiện tại vào `main`, (2) push `main` lên `origin`; chỉ áp dụng cho repo report, không áp dụng cho repo mã nguồn, không tự mở pull request. Repo mã nguồn: nhánh `claude/editor-perf-metrics` (commit `4f7c762`, bộ đếm FPS và thời gian nạp trên thanh trạng thái của Editor) đã push, chưa gộp vào `master`.
- **Kích thước:** 89 trang vật lý, 79 trang nội dung (footer `x/79` từ chương 1). Đánh số theo template khoa; cờ `\ifnoidungchinh` trong `main.tex` bật tổng `/N`.
- **Mẫu đối chiếu:** `examples/2212243_2212432_DACN_251.pdf` (thư mục `examples/` chưa theo dõi bởi git); template khoa ở `template/`.
- **Tài liệu tham khảo:** `references.bib` 32 mục. Tám mục của mục 3.10 (`objspec`, `stlwiki`, `plyspec`, `collada`, `iso17506`, `fbxsdk`, `fbxblender`, `spec3ds`) ghi `[CHƯA KIỂM TRA]`; `iso12113` mới đối chiếu qua tìm kiếm.

### Nội dung theo chương

| Phần | Trạng thái |
|---|---|
| Bìa (`thongtin.tex`) | Hai sinh viên. Chưa có dòng HỘI ĐỒNG, GVPB của template; mã lớp `DAGD1-045` suy từ mã đề tài, chưa xác nhận |
| Tóm tắt | Đã có kết quả đo; viết lại lần cuối khi các chương chốt |
| Chương 1 | Đủ: số liệu Perforce và JetBrains 2025, mục tiêu M1 đến M6 (`tab:muctieu`), phạm vi 8 định dạng |
| Chương 2 | Unity, Unreal, Blender, glTF Sample Viewer, ba hướng tiếp cận; logo ở đầu mỗi mục, ghi chú nhãn hiệu trước mục 2.6. Không còn `\TODO`. Nguồn trích dẫn và hàng "Định dạng mô hình mở được" của `tab:sosanhengine` **chưa đối chiếu tài liệu chính thức**. Chưa có ảnh giao diện |
| Chương 3 | Khớp mã nguồn; mục 3.10 so sánh 8 định dạng (`sec:dinhdang`) |
| Chương 4 | Ràng buộc, FR1 đến FR13, NFR1 đến NFR8, bảy ca sử dụng UC1 đến UC7. NFR5 đã có ngưỡng (60 FPS, nạp model nhỏ dưới 1 giây; do người soạn đề xuất, nhóm có thể đổi). Pan bằng Shift + chuột giữa lấy từ mô tả cũ, chưa đối chiếu `EditorCameraScript` |
| Chương 5 | 3 tầng, D1-D8, dữ liệu trung gian, năm sơ đồ tuần tự (`fig:sequence`, `fig:seqimport`, `fig:seqpick`, `fig:seqpreset`, `fig:seqreparent`), ba sơ đồ thành phần, xử lý lỗi, truy vết yêu cầu, thiết kế giao diện. Không còn `\TODO`; sơ đồ đã đối chiếu với mã ngày 10/12/2026 |
| Chương 6 | Môi trường, kiểm chứng 11 tệp (`tab:kiemchung`, `fig:dinhdang`), **đo hiệu năng** (`sec:hieunang`, `tab:hieunang`), kiểm thử, ba sự cố. Còn 2 `\hinhcho` |
| Chương 7 | Đối chiếu nhiệm vụ của đề và mục tiêu, giới hạn, kế hoạch 15 tuần (`tab:kehoach`). Thứ tự ưu tiên do người soạn đề xuất, chưa được nhóm và GVHD xác nhận |

**Đo hiệu năng (ngày 10/12/2026).** Bản Release dựng bằng MSVC, `MaxFPS` nâng lên 100000 (mặc định 60 làm FPS dính ở 60), cảnh `Fox.gltf` (576 tam giác) bật bóng PCF: khoảng 4470 FPS (0,22 đến 0,23 ms mỗi khung), nạp 2,2 đến 2,6 ms, riêng lần nạp đầu 12 đến 14 ms. Chạy trên card AMD tích hợp (chương 6 ghi vậy theo "đúng cấu hình trong report"; sửa nếu thực tế là RTX 3050). Mới một cảnh nhỏ, một máy, ba lần đo, nên chương ghi rõ giới hạn.

**Kiểm chứng theo định dạng.** Nhập thử bằng `ModelImport::Load`: một GLB, một glTF (`Fox.gltf`), ba FBX, OBJ, DAE, hai 3DS, STL, PLY đều nhập được. Mở trong Editor: `spider.obj` đúng texture; `spider.fbx` mất texture (ảnh không nằm cạnh lúc chụp); STL rất tối; DAE mang xoay -90 độ và co giãn 0,025.

**Cấu hình máy.** Ryzen 7 6800H, 15,2 GB RAM, Windows 11 Pro 10.0.26300; GPU rời RTX 3050 Laptop (driver 621.14) và card tích hợp AMD Radeon. Windows chọn card AMD khi chạy Editor; chưa chạy Editor trên card rời.

**Repo mã nguồn.** `master` đến commit `508b1b4` (nâng baseline vcpkg lên `504152f`; baseline cũ không dựng được vì gói `kubazip` đổi hash). Dựng phải dùng shell x64 (Developer PowerShell, `Launch-VsDevShell.ps1 -Arch amd64 -HostArch amd64`); shell x86 làm Assimp báo sai số bit. Fixture ở `tests/assets`: `models/<định dạng>/` (model để xem) và `features/` (tệp kiểm tính năng). Chó sói glTF/GLB đã thay bằng `Fox.gltf` (model CC0 của PixelMannen, rigging CC-BY 4.0 của tomkranis, chuyển glTF CC-BY 4.0 của @AsoboStudio và @scurest; nếu trích phải ghi tác giả). Giấy phép tệp Assimp và chó sói FBX chưa kiểm.

### Còn phải điền

16 `\TODO` và 2 `\hinhcho` (đếm bằng grep ngày 10/12/2026): `front/loicamon.tex` 1, `front/phancong.tex` 5, `chapters/06` 2 `\hinhcho` (`fig:alpha`, `fig:gizmo`), `chapters/07` 10. Các chương 1 đến 5 và tóm tắt đã sạch.

## 2. Việc cần nhóm hoặc GVHD

- **Đồng bộ mã với báo cáo (quyết định 19/12/2026):** chọn công cụ Move/Rotate/Scale và căn camera phải là Ctrl+W/E/R/F. Mã ở `4f7c762` và `master` (`EditorApplication::HandleViewportInput`) hiện nhận W/E/R/F không kèm Ctrl; sửa mã trước khi nộp, rồi chạy lại MT3 và MT7.
- **Tệp kiểm M2 (19/12/2026):** mục 6.3.4 dùng `AlphaBlendModeTest.glb`, `TextureSettingsTest.glb` (Khronos, CC BY 4.0) và hai tệp tự viết `overlap_blend.gltf`, `overlap_blend_back.gltf`. Các tệp này nằm ở `InputProcessor/tests/assets/features/{khronos,gltf}`, **chưa commit** vào repo mã; nhóm cần commit (kèm `LICENSE.md` của Khronos) để người đọc chạy lại được. Kết quả: `TextureSettingsTest` chỉ đúng 3/8 hàng (importer không đọc wrap của sampler và `doubleSided`), nên M2 vẫn "Đạt một phần".
- **Phân công và tỉ lệ đóng góp (làm sau cùng):** `front/phancong.tex` và cột nhân sự, mục phân công ở chương 7.
- **Lời của nhóm:** đoạn "điều nhóm học được" (chương 7); lời cảm ơn gia đình, bạn bè nếu muốn.
- **Xác nhận kế hoạch 15 tuần** (chương 7) và ngưỡng NFR5 (chương 4).
- **Đối chiếu nguồn chương 2** với tài liệu chính thức (phiên bản, giấy phép, phần cứng) và hàng định dạng của `tab:sosanhengine`.
- **Ảnh chụp Editor:** gizmo cùng hộp bao (`fig:gizmo`) và so sánh alpha Opaque/Mask/Blend (`fig:alpha`).
- **Hỏi GVHD:** khoa có yêu cầu khai báo dùng công cụ AI không (nếu có, viết ở `front/loicamdoan.tex`); tên đề tài và mã lớp; kiểu tiêu đề chương (mẫu: chữ thường căn trái; hiện tại: IN HOA căn giữa); có giữ mục "Bố cục báo cáo" và trang phân công không; có cần dòng HỘI ĐỒNG, GVPB trên bìa không; logo Unity, Unreal, Blender, glTF ở chương 2 có được chấp nhận không.

## 3. Việc cần làm, theo thứ tự

1. Chụp ảnh cho hai `\hinhcho` còn lại; xếp vào `figures/chuongNN/`, tham chiếu `chuongNN/tên.png` (`\graphicspath` trỏ `figures/`).
2. Đo thêm một cảnh nặng hơn Fox và, nếu được, trên card rời; cập nhật `tab:hieunang`.
3. Chương 6: mở lại `Cube.fbx`, `spider.fbx` và `cube_with_diffuse_texture.3DS` để xác nhận; chụp lại `fbx-spider.png` (ảnh hiện có thêm đèn do người chụp tạo); kiểm giấy phép tệp Assimp và chó sói FBX.
4. Chương 2 (khoảng 58% số từ của bài mẫu): đối chiếu nguồn; thêm ảnh giao diện tự chụp của Unity, Unreal, Blender, glTF Sample Viewer, ghi phiên bản và "Nguồn: ảnh chụp của nhóm".
5. Chương 3 (khoảng 60% số từ của bài mẫu): chỉ trích sách mà nhóm thật sự dùng (Angel, Kessenich và Sellers, Wright và cộng sự, Gordon và Clevenger; tên "Engel" trong đề cần kiểm); mở rộng mục OpenGL nếu GVHD muốn.
6. Chương 7: điền các `\TODO` không thuộc phân công.
7. Phụ lục A (cây thư mục repo) và B (phím tắt, ảnh chụp); phụ lục C đã có.
8. Chạy `citation-check` trên `references.bib`; đối chiếu các mục `[CHƯA KIỂM TRA]`; thay `stlwiki` bằng nguồn chính thức.
9. Rà soát: biên dịch đủ lượt, đọc lại toàn văn thống nhất thuật ngữ, đối chiếu `front/loicamdoan.tex` với bài mẫu (6 ý).
10. Sau cùng: điền phân công, gỡ mọi `\TODO` đỏ còn lại, biên dịch lại trước khi nộp.

## 4. Chuẩn kiến thức của đề

Mô tả đề: nghiên cứu và xây dựng chương trình đọc, xử lý, hiển thị các dạng file mô hình 3D; tìm hiểu cấu trúc dữ liệu (hình học, vật liệu, tọa độ texture, ánh sáng); dùng biến đổi ma trận, phép chiếu, xử lý lưới đa giác, hiển thị bằng GPU; người dùng xoay, phóng to, thu nhỏ, đổi camera. Giai đoạn 1 (ĐACN, báo cáo này): tìm hiểu định dạng, kỹ thuật đồ họa, OpenGL, viết demo, viết báo cáo; bảng đối chiếu ở mục đầu chương 7. Giai đoạn 2 (ĐATN): hoàn thiện chương trình và viết báo cáo tốt nghiệp. Chỉ khẳng định 8 định dạng mà hộp thoại mở tệp của Editor liệt kê, và chỉ ghi "đạt" cho định dạng đã mở thử một tệp thật.

## 5. Điều cần giữ khi sửa

- Đọc `NGUYEN-TAC-VIET-BAI.md` trước khi sửa nội dung. Sau khi sửa phải biên dịch lại và gửi `main.pdf` cho người dùng.
- Khớp `CLAUDE.md` repo mã nguồn; kiểm lại các giới hạn ở chương 7 với mã nguồn trước khi nộp.
- Macro ở `macros.tex`: `\TODO{}` (chữ đỏ), `\code{}`, `\hinhcho{caption}{label}{gợi ý}`. Không đặt chữ có dấu trong `\code{}` (phông đánh máy hiện chữ lỗi); dùng tên tham số tiếng Anh.
- **Sơ đồ tuần tự** (kiểu hình 13 của bài mẫu, vẽ bằng TikZ): `\seqpart`, `\seqactor`, `\seqact`, `\seqmsg`, `\seqret`, `\seqself`, `\seqnote`, `\seqframe`, `\seqelse` (cú pháp ở `macros.tex`). Thứ tự trong `tikzpicture`: đối tượng, thanh kích hoạt, khung, thông điệp, ghi chú; thanh kích hoạt phải vẽ trước khung để chữ điều kiện không bị che. Khoảng cách đường sống 2,6 đến 4 cm; gói trong `\resizebox{\textwidth}{!}`. Hai macro cũ `\lifeline` và `\msg` đã gỡ.
- **Header bảng:** hàng tiêu đề của mọi bảng dữ liệu tô nền `headgray` bằng `\rowcolor{headgray}[5.2pt][5.2pt]` ở đầu hàng, kèm `\noalign{\vskip0.5pt}` ngay sau `\hline` phía trên; `\arrayrulewidth` 0,6 pt. Bỏ một trong ba thì mất vạch viền trên trình xem PDF không khử răng cưa. Trong `xltabular`, tô cả hàng ở `\endfirsthead` và `\endhead`. Bảy bảng use case UC1 đến UC7 không có hàng tiêu đề nên không tô. Bảng dài dùng `xltabular`.
- **Ba sơ đồ thành phần** (`fig:component*`) được lấn lề tối đa 10% bề rộng trang mỗi bên (`\hspace*{-17mm}\resizebox{190mm}`); các sơ đồ khác giữ trong lề.
- **Logo (chương 2):** `figure` căn giữa, chú thích "Logo của ...", cao 0,8 cm (glTF 1,0 cm), tệp ở `figures/chuong02/`; dùng nguyên bản, không đổi màu hay tỉ lệ; giữ ghi chú nhãn hiệu trước mục 2.6. Unity chỉ cho dùng logo ở tài liệu phi thương mại; Blender yêu cầu logo là thương hiệu phụ; Khronos yêu cầu cao tối thiểu 0,3 inch; chưa đọc EULA Unreal về logo trong báo cáo học thuật. `gltf-logo.pdf` in từ `gltf.svg` bằng Edge vì LaTeX không chèn SVG.
- **Số hình, bảng:** không ghi cứng trong văn bản hay bàn giao; dùng `\ref` và nhãn.
- Không đổi các nhãn được tham chiếu chéo (`ch:gioithieu`, `tab:muctieu`, M1 đến M6).
- Số liệu chương 1 đã đối chiếu với Perforce (PDF 2025) và JetBrains; không thêm số liệu AAA nếu không kèm lưu ý ít người trả lời.
- Template khoa dùng lớp `book` với `\chapter`; báo cáo dùng `article` với `\section`, chưa đổi. Nguồn web dùng `biblatex` kiểu IEEE, ngày truy cập trong `note`.

## 6. Chưa kiểm chứng

- Chưa đọc kỹ từng mục `references.bib` (ngoài ba mục của chương 1) và nguồn trích dẫn ở chương 2.
- Chưa đối chiếu hết số liệu trong chương với repo mã nguồn (số test, số tài liệu `docs/`).
- Chưa chạy Editor trên card rời RTX 3050; phép đo hiệu năng mới trên một cảnh nhỏ.
- Chưa biết khoa có yêu cầu riêng cho HK261 ngoài template và bài mẫu.
- Header bảng chỉ kiểm bằng `pdftoppm`; chưa thử trên Edge, Chrome hay Acrobat của người dùng.
- Câu tiếng Anh "This report is not an official ... publication" trong ghi chú nhãn hiệu do người soạn viết, không phải văn bản bắt buộc của hãng nào.
