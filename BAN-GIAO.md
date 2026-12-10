# Bàn giao: báo cáo đồ án chuyên ngành CO4029 (InputProcessor)

Cập nhật: 2026-12-10 (cuối phiên: đối chiếu sơ đồ chương 5, logo chương 2, tô header bảng; tất cả đã gộp vào `main`, commit `7ec6a5c`). Repo `InputProcessor_REPORT` (LaTeX). Repo mã nguồn báo cáo mô tả: `D:\InputProcessor` (C++20, engine ECS + Editor wxWidgets); nội dung kỹ thuật phải khớp `CLAUDE.md` của repo đó.

Đề tài `HK261-DAGD1-045`: **Viết chương trình hiển thị các dạng file mô hình trong đồ họa máy tính.** GVHD: ThS. Trần Giang Sơn. Sinh viên: Hoàng Ngọc Trần Huy (2211170), Trịnh Việt Cường (2210447). Sản phẩm được định vị là **trình xem mô hình 3D** trên một engine nhỏ kèm Editor.

## 1. Hiện trạng

- **Biên dịch:** `pdflatex main`, `biber main`, `pdflatex main` hai lần (bìa vẽ bằng `tikz` `remember picture` cần hai lượt). Thiếu `biber` thì trích dẫn hiện tên khóa thay vì `[n]`.
- **Git:** `origin/main` ở `7ec6a5c` (fast-forward từ `5549319`, ba commit: sơ đồ chương 5, logo chương 2, header bảng); nhánh của phiên đã xóa trên remote. Bản `main` local ở `D:\LaTeX\InputProcessor_REPORT` chưa cập nhật, cần `git pull` ở đó.
- **Kích thước:** 87 trang vật lý, 77 trang nội dung (footer `x/77` từ chương 1). Đánh số theo template khoa: bìa không số, phân công "Trang 1", lời cảm ơn trở đi số La Mã không có tổng, từ chương 1 số Ả Rập. Cờ `\ifnoidungchinh` trong `main.tex` bật tổng `/N`.
- **Mẫu đối chiếu:** `examples/2212243_2212432_DACN_251.pdf` (75 trang, 66 trang nội dung; thư mục `examples/` chưa theo dõi bởi git). Template khoa: `template/`.
- **Tài liệu tham khảo:** `references.bib` 32 mục. Tám mục của mục 3.10 (`objspec`, `stlwiki`, `plyspec`, `collada`, `iso17506`, `fbxsdk`, `fbxblender`, `spec3ds`) ghi `[CHƯA KIỂM TRA]`; `iso12113` mới đối chiếu qua tìm kiếm.

### Nội dung đã có

| Phần | Trạng thái |
|---|---|
| Bìa, thông tin đề tài (`thongtin.tex`) | Hai sinh viên; khung bìa đã sửa (khung 20-200mm quanh chữ 30-190mm). Chưa có dòng HỘI ĐỒNG, GVPB của template. Mã lớp `DAGD1-045` suy từ mã đề tài, chưa xác nhận |
| Tóm tắt | Viết theo thứ tự vấn đề, giải pháp, kiểm chứng, hướng tiếp theo; chờ số đo |
| Chương 1 | Đủ (đặt vấn đề có số liệu Perforce và JetBrains 2025, mục tiêu M1 đến M6 `tab:muctieu`, phạm vi 8 định dạng) |
| Chương 2 | Unity, Unreal, Blender, glTF Sample Viewer, ba hướng tiếp cận; hàng "Định dạng mô hình mở được" viết từ hiểu biết chung, chưa đối chiếu tài liệu; lý do chọn hướng cần nhóm xác nhận. Mỗi mục hệ thống (2.1 đến 2.4) có logo căn giữa kèm chú thích "Logo của ..." (`figures/chuong02/`, nhãn `fig:logounity`, `fig:logounreal`, `fig:logoblender`, `fig:logogltf`) và một đoạn ghi chú nhãn hiệu trước mục 2.6. Chưa có ảnh giao diện. Kết chương đã viết lại |
| Chương 3 | Khớp mã nguồn; mục 3.10 so sánh 8 định dạng (`sec:dinhdang`, `tab:dinhdang`) |
| Chương 4 | Mở rộng ngày 10/12/2026: ràng buộc, FR1 đến FR13, NFR1 đến NFR8, bảy ca sử dụng UC1 đến UC7 có luồng thay thế (bảng `tab:truyvet` nối FR với UC), sơ đồ ca sử dụng hai tác nhân. Chi tiết (phím, trường Inspector, thông báo trạng thái) lấy từ mã `Editor/`; chi tiết pan bằng Shift + chuột giữa lấy từ mô tả cũ, chưa đối chiếu `EditorCameraScript`. NFR5 chờ ngưỡng hiệu năng. Bảng FR dùng `xltabular` (đã thêm vào `main.tex`) |
| Chương 5 | Thiết kế giải pháp: 3 tầng, D1-D8 (viết thành đoạn liền, không dùng khuôn nhãn), dữ liệu trung gian (`tab:imported`), quy trình vẽ một khung hình (`fig:khunghinh`), 5 sequence diagram (`fig:sequence`, `fig:seqimport`, `fig:seqpick`, `fig:seqpreset`, `fig:seqreparent`), 3 sơ đồ thành phần (`fig:component` ba tầng, `fig:componenteditor`, `fig:componentcore`; ba hình này được phép lấn lề tối đa 10% bề rộng trang mỗi lề, hiện lấn 17 mm trái và 13 mm phải bằng `\hspace*{-17mm}\resizebox{190mm}`), bảng trách nhiệm thành phần Editor và Core, bảng giao diện chính, xử lý lỗi, truy vết yêu cầu sang thiết kế, bố cục giao diện. Đặc tả use-case ở chương 4. Sơ đồ đã đối chiếu với mã ngày 10/12/2026 (`RendererSystem::OnUpdate`, `EditorApplication`, `HierarchyPanel`, `SystemManager`) và sửa sáu chỗ lệch: `seqpick` (đọc chuột là polling, thêm `Select` và `RefreshInspector`), `seqimport` (thêm `Register`, `FocusSelected`, `SetStatusText` và nhánh lỗi), `component` và `componenteditor` (mũi tên `GridGizmo` tới resource manager, ba lớp đầu vào wx), `scenetree` (ghi chú `NodeComponent`). Không còn `\TODO`. Lý lẽ chọn D1-D8 và mục 5.10 (kết chương) không cần nhóm xác nhận (nhóm quyết định ngày 10/12/2026); đã gỡ `\TODO` đầu chương và câu "còn cần nhóm xác nhận" ở 5.10. Hình `fig:editor` (Editor lúc mới mở, cảnh trống) đã có ảnh thật, `figures/chuong05/editor-trong.png` |
| Chương 6 | Cấu hình máy và OpenGL (xem dưới), bảng nhập thử 11 tệp (`tab:kiemchung`) và hình `fig:dinhdang` (10 ảnh viewport, gồm Fox và TestCharacter). Chưa có số đo hiệu năng |
| Chương 7 | Mục 7.1 đối chiếu nhiệm vụ của đề (`tab:nhiemvu`); kế hoạch 15 tuần cho đồ án tốt nghiệp (`tab:kehoach`, Gantt `fig:gantt`). Thứ tự ưu tiên do người soạn đề xuất, chưa được nhóm và GVHD xác nhận |

**Kiểm chứng theo định dạng (chương 6).** Nhập thử bằng `ModelImport::Load` không cần màn hình: một GLB, ba FBX, OBJ, DAE, hai 3DS, STL, PLY đều nhập được. Mở trong Editor ngày 10/12/2026 cho tám tệp ngoài repo: `spider.obj` đúng texture; `spider.fbx` mất texture (ảnh không nằm cạnh lúc chụp); STL rất tối; DAE mang xoay -90 độ và co giãn 0,025. Đã thử `animation_with_skeleton.fbx`, bỏ vì không trực quan. Ảnh ở `figures/chuong06/`.

**Cấu hình máy (chương 6).** Ryzen 7 6800H, 15,2 GB RAM, Windows 11 Pro 10.0.26300; GPU rời RTX 3050 Laptop (4096 MiB, driver 621.14) và card tích hợp AMD Radeon. Editor chạy trên card AMD (đo bằng bộ đếm `GPU Engine`); cả hai card cho OpenGL 4.6 và Core 4.1 (chương trình thử riêng, không phải Editor). Chưa chạy Editor trên card rời.

**Repo mã nguồn** (đã push lên `master`, đến commit `508b1b4`; `508b1b4` chỉ nâng baseline vcpkg ở `vcpkg-configuration.json` lên `504152f`, mã của `d25e47c` không đổi). Baseline cũ `47b1d57` không dựng được nữa vì tarball của gói `kubazip` (Assimp dùng) đổi hash ở upstream; bản mới kéo Assimp lên 6.0.6 và stb lên 2026-08-02. Dựng phải dùng shell x64 (Developer PowerShell chạy `Launch-VsDevShell.ps1 -Arch amd64 -HostArch amd64`): shell x86 làm Assimp báo sai số bit và vcpkg không khớp cache. `C:\Strawberry\c\bin` đứng trước cmake của VS trong PATH nhưng không gây lỗi. `tests/assets` chia hai nhóm:
- `models/<định dạng>/`: model mẫu để xem, mỗi định dạng một thư mục (`glb`, `gltf`, `fbx`, `obj`, `dae`, `3ds`, `stl`, `ply`, kèm texture). Gồm các tệp Assimp ở bảng `tab:kiemchung`, `TestCharacter.glb`, model chó sói bản FBX (lấy từ `x64\wolf-test`; nhóm đã xem được trong Editor) và `gltf/Fox.gltf` (Khronos glTF-Sample-Assets, tải ngày 10/12/2026, kèm `Fox-README.md`, `Fox-metadata.json`). Bản glTF và GLB của chó sói đã gỡ vì material lông `Wolf_Fur` không có texture và `baseColorFactor` (mặc định trắng, `BLEND`), nên lông hiện thành mảng trắng đặc; lỗi nằm ở dữ liệu model, không phải ở importer.
- `features/`: tệp kiểm tính năng khác, không phải để xem model: `gltf/` và `glb/` (alpha, đèn, shear, texture, tệp lỗi), `textures/`, `skybox/`. URI ảnh trong glTF là `../textures/...`.

Test `ModelImportFormats` trong `tests/test_editor.cpp` nhập từng tệp trong `models/` và kiểm số node, mesh, đỉnh, tam giác; `test_editor` đạt 13 test, 348 check (sau khi thay chó sói glTF/GLB bằng Fox; số này đo sau lần dựng lại dưới đây, chưa chạy lại `ctest` đủ bốn bộ). Ngày 10/12/2026 dựng lại từ đầu tại `d25e47c` (xóa `build/vcpkg-debug`) và chạy `ctest --preset vcpkg-debug`: bốn bộ đạt 4/4 (core 0,18 s, engine_logic 0,36 s, wx_integration 0,85 s, editor 1,33 s; tổng 2,74 s); chương 6 đã ghi số liệu này và phiên bản thư viện mới. Chó sói FBX: 71 node, 5 mesh, 23552 đỉnh, 11776 tam giác. Fox glTF: 27 node, 1 mesh, 1728 đỉnh, 576 tam giác. Thư mục `obj/` từng bị `.gitignore` (quy tắc `[Oo]bj/` và `*.obj`) bỏ sót, đã thêm ngoại lệ. Quy ước vị trí fixture nằm trong `CLAUDE.md` của repo đó. Giấy phép: Fox đã đọc (model CC0 của PixelMannen; rigging CC-BY 4.0 của tomkranis; chuyển đổi glTF CC-BY 4.0 của @AsoboStudio và @scurest; nếu trích trong báo cáo phải ghi tác giả). Tệp Assimp và chó sói FBX chưa kiểm.

### Còn phải điền

Tìm `CẦN` hoặc `\TODO{` trong `.tex`: 20 chỗ `\TODO` và 2 khung `\hinhcho` rỗng (`fig:alpha`, `fig:gizmo`, đều ở chương 6; đếm bằng grep ngày 10/12/2026 sau khi thêm ảnh Editor và Fox).

| Tệp | `\TODO` | `\hinhcho` |
|---|---|---|
| `front/loicamon.tex` | 1 | 0 |
| `front/phancong.tex` | 5 | 0 |
| `front/tomtat.tex` | 1 | 0 |
| `chapters/02-he-thong-lien-quan.tex` | 1 | 0 |
| `chapters/04-phan-tich-yeu-cau.tex` | 1 | 0 |
| `chapters/05-thiet-ke-giai-phap.tex` | 0 | 0 |
| `chapters/06-hien-thuc-kiem-thu.tex` | 1 | 2 |
| `chapters/07-tong-ket-ke-hoach.tex` | 10 | 0 |
| `chapters/phuluc.tex` | 0 | 0 |

## 2. Việc cần nhóm hoặc GVHD

- **Phân công và tỉ lệ đóng góp (làm sau cùng, quyết định ngày 10/12/2026):** `front/phancong.tex` (đầu việc, tỉ lệ, ngày ký) và cột nhân sự ở chương 7. Để nguyên `\TODO` đến lúc đó.
- **Lời của nhóm:** đoạn "điều nhóm học được" (chương 7). Không còn yêu cầu lý do thực tế của D1-D8 (chương 5) và lý do tháng 10 chỉ có 6 commit (chương 7): phần mềm đã qua hai đợt đại trùng tu codebase, đó cũng là lý do một tháng ít commit; chỉ nhắc ngắn, không trình bày kỹ.
- **Số đo:** FPS, thời gian nạp model (chương 6); từ đó đặt ngưỡng NFR5 (chương 4) và thêm kết quả vào tóm tắt.
- **Ảnh chụp Editor:** còn thiếu gizmo cùng hộp bao (`fig:gizmo`) và so sánh alpha Opaque/Mask/Blend (`fig:alpha`) để thay 2 `\hinhcho` ở chương 6. Đã có ảnh Editor trống (`fig:editor`), Fox đã nhập (`fig:import`) và Editor có model (phụ lục B, `fig:editormodel`).
- **Xác nhận với GVHD:** khoa có yêu cầu khai báo việc dùng công cụ AI không (nếu có, viết ở `front/loicamdoan.tex`); tên đề tài và mã lớp/nhóm; kiểu tiêu đề chương (bài mẫu: chữ thường căn trái; khung hiện tại: IN HOA căn giữa); có giữ mục "Bố cục báo cáo" và trang "Bảng phân công" không (bài mẫu không có trang này); có cần dòng HỘI ĐỒNG, GVPB trên bìa không; khoa hoặc GVHD có chấp nhận logo Unity, Unreal, Blender, glTF trong chương 2 không (xem mục 5, "Logo").

## 3. Việc cần làm, theo thứ tự đề nghị

Phân công và tỉ lệ đóng góp để sau cùng (mục 11); các bước còn lại làm trước.

1. Chụp ảnh Editor cho hai `\hinhcho` còn lại (gizmo và hộp bao, so sánh alpha). Ảnh xếp theo chương vào `figures/chuongNN/`, tham chiếu `chuongNN/tên.png` (`\graphicspath` trỏ `figures/`).
2. Chương 5: đã có sơ đồ và thiết kế giao diện (xem bảng "Nội dung đã có"). Đã đối chiếu các sơ đồ với mã nguồn ngày 10/12/2026 và sửa sáu chỗ lệch (hướng mũi tên đọc chuột, bước `Select`/`RefreshInspector`, nhánh lỗi và các bước sau `Load` ở `fig:seqimport`, mũi tên `GridGizmo` sang resource manager, ba lớp đầu vào wx thiếu ở `fig:componenteditor`, `NodeComponent` ở `fig:scenetree`). Còn lại: đọc lại một lượt trước khi nộp nếu mã nguồn đổi.
3. Chương 6: bảng `tab:kiemchung` đã có `Fox.gltf` (11 tệp) và phần hiển thị đã ghi `TestCharacter.glb`, `Fox.gltf` (mở trong Editor ngày 10/12/2026); chó sói FBX chưa có trong bảng (nhóm đã xem được trong Editor); mục 6.5 đã ghi hash commit sửa lỗi (`7a038ea` cho lật UV và đường dẫn texture FBX, `80e9fa7` cho bóng MASK; cả hai đã có trên `origin/master`); đo hiệu năng (lệnh biên dịch và `ctest` đã chạy thử ngày 10/12/2026, đã ghi trong chương); mở lại `Cube.fbx`, và `spider.fbx`, `cube_with_diffuse_texture.3DS` (texture đã copy cạnh tệp) để xác nhận; chụp lại `fbx-spider.png` (ảnh hiện có thêm đèn do người chụp tạo); kiểm giấy phép tệp Assimp và chó sói FBX.
4. Chương 2 (còn mỏng so với bài mẫu, khoảng 58% số từ; bài mẫu có thêm bảng so sánh tính năng và khảo sát có số liệu): đối chiếu từng nguồn với tài liệu chính thức; thêm ảnh giao diện Unity, Unreal, Blender, glTF Sample Viewer (logo đã có ở đầu mỗi mục; ảnh giao diện tự chụp, ghi phiên bản và "Nguồn: ảnh chụp của nhóm"; không chép ảnh từ web nếu chưa có phép; Unreal cần máy mạnh).
5. Chương 3 (khoảng 60% số từ của bài mẫu): trích các sách của đề chỉ khi nhóm thật sự dùng: Angel (đề ghi "Engel", cần kiểm tên), Kessenich và Sellers, Wright và cộng sự, Gordon và Clevenger. `learnopengl` đã trích. Mở rộng mục OpenGL (VAO/VBO, shader, uniform block) nếu GVHD muốn.
6. Chương 7: điền rủi ro, lời của nhóm, các `\TODO` không thuộc phân công; tháng 10 ít commit đã ghi một câu ngắn (hai đợt đại trùng tu codebase); xác nhận kế hoạch 15 tuần (cột nhân sự để mục 11).
7. Phụ lục A (cây thư mục repo) và B (phím tắt, ảnh chụp); phụ lục C đã có.
8. Chạy `citation-check` trên `references.bib`; đối chiếu các mục `[CHƯA KIỂM TRA]`; thay `stlwiki` bằng nguồn chính thức.
9. Viết lại tóm tắt với số đo thật.
10. Rà soát: biên dịch đủ lượt, đọc lại toàn văn thống nhất thuật ngữ ("model" hay "mô hình", "trình xem" hay "Editor"), đối chiếu `front/loicamdoan.tex` với bài mẫu (6 ý).
11. Sau cùng: điền phân công và tỉ lệ đóng góp (`front/phancong.tex`, cột nhân sự ở chương 7), rồi gỡ mọi `\TODO` đỏ còn lại và biên dịch lại trước khi nộp.

## 4. Chuẩn kiến thức của đề (nhóm cung cấp 10/12/2026)

Mô tả đề: nghiên cứu và xây dựng chương trình đọc, xử lý, hiển thị các dạng file mô hình 3D; tìm hiểu cấu trúc dữ liệu (hình học, vật liệu, tọa độ texture, ánh sáng); dùng biến đổi ma trận, phép chiếu, xử lý lưới đa giác, hiển thị bằng GPU; người dùng xoay, phóng to, thu nhỏ, đổi camera.

| Nhiệm vụ giai đoạn 1 (ĐACN, báo cáo này) | Nơi trình bày | Tình trạng |
|---|---|---|
| Tìm hiểu định dạng file mô hình | Chương 3, mục 3.10; chương 6 | Có bảng so sánh và kiểm chứng; nguồn chưa kiểm |
| Kỹ thuật đồ họa xử lý và hiển thị | Chương 3 | Đủ |
| Thư viện OpenGL | Chương 3, "Pipeline OpenGL" | Ngắn |
| Chương trình demo | Chương 5, 6 | Vượt mức |
| Báo cáo đồ án chuyên ngành | Toàn bộ | Còn các mục ở "Còn phải điền" |

Giai đoạn 2 (ĐATN): hoàn thiện chương trình hiển thị các dạng file mô hình và viết báo cáo tốt nghiệp. Chỉ khẳng định 8 định dạng mà hộp thoại mở tệp của Editor liệt kê (`WxEditorWindow.cpp`), và chỉ ghi "đạt" cho định dạng đã mở thử một tệp thật.

## 5. Điều cần giữ khi sửa

- Đọc `NGUYEN-TAC-VIET-BAI.md` trước khi sửa nội dung (có thêm: không dùng câu báo trước cấu trúc hay khuôn nhãn đậm lặp lại; sau khi sửa phải biên dịch lại và gửi `main.pdf` cho người dùng): giữ văn bản gọn (không kể cách lấy số liệu), không nhắc công cụ AI hay tên tệp, nhánh liên quan trong nội dung báo cáo, đúng với mã nguồn, chưa đo thì ghi chưa đo. Ngày 10/12/2026 đã gỡ các chỗ nhắc `CLAUDE.md` và tên nhánh tích hợp khỏi chương 6, 7 và phụ lục A, và rút các đoạn giải thích dài ở chương 6, 7, phụ lục.

- Khớp `CLAUDE.md` repo mã nguồn: một namespace `CoreEngine` cho `Core/`; tầng `Core` ← `Domain` ← `Editor`; client không thấy system; hiện chỉ có OpenGL 4.1 và wxWidgets; importer đi qua `AssimpSceneImporter` → `ModelNodeBuilder`.
- Giới hạn ở chương 7 (không animation/xương, không normal map, Phong chưa PBR, sắp xếp trong suốt theo mesh, chọn bằng hộp bao, chưa có bản Release và CI) cần kiểm lại với mã nguồn trước khi nộp.
- Macro ở `macros.tex`: `\TODO{}` (chữ đỏ), `\code{}`, `\hinhcho{caption}{label}{gợi ý}`; khi có ảnh thật, thay `\hinhcho` bằng `figure` + `\includegraphics`.
- Sequence diagram: \lifeline{id}{x}{nhãn}{dài} và \msg[pos]{y}{x1}{x2}{nhãn}{solid|dashed}; pos (mặc định 0,5) đặt nhãn dọc mũi tên, dùng 0,75 khi message đi qua một đường sống ở giữa để nhãn không bị cắt. Khoảng cách đường sống 3,3 đến 4,2 cm tùy độ dài nhãn.
- Không đặt chữ có dấu trong `\code{}` (phông đánh máy thiếu dấu, hiện chữ lỗi); dùng tên tham số tiếng Anh.
- Bảng dài dùng xltabular (ngắt trang được), cột đầu p{5.4cm}; tên lớp dài trong cột đầu ngắt dòng bằng \newline.
- Ba sơ đồ thành phần ở mục 5.5 (ig:component*) được lấn lề mỗi bên tối đa 10% bề rộng trang; các sơ đồ khác giữ trong lề. Đường nối không cắt qua chữ.
- **Header bảng:** hàng tiêu đề của mọi bảng dữ liệu (28 bảng) tô nền xám `headgray` (xám 85%, `main.tex`, gói `colortbl`) bằng `\rowcolor{headgray}[5.2pt][5.2pt]` ở đầu hàng, và `\noalign{\vskip0.5pt}` ngay sau `\hline` phía trên. `\arrayrulewidth` là 0,6 pt. Ba chi tiết này giữ viền header khi trình xem PDF không khử răng cưa; bỏ một trong ba thì mất vạch (đã đo bằng `pdftoppm -aa no -aaVector no`). Bảng mới có hàng tiêu đề phải theo đúng mẫu này. Trong `xltabular`, tô cả hàng ở `\endfirsthead` và `\endhead`. Bảy bảng đặc tả use case UC1 đến UC7 không có hàng tiêu đề nên không tô.
- **Logo (chương 2):** mỗi logo là một `figure` căn giữa, chú thích "Logo của ...", cao 0,8 cm (glTF 1,0 cm), tệp ở `figures/chuong02/` (`unity-logo-ngang.png`, `unreal-logo-ngang.png`, `blender-logo-ngang.png`, `gltf-logo.pdf` kèm `gltf.svg` gốc). Dùng nguyên bản, không đổi màu, tỉ lệ hay chữ. Lấy từ trang chính thức của từng hãng; giữ ghi chú nhãn hiệu trước mục 2.6. Unity chỉ cho dùng logo ở tài liệu thông tin phi thương mại và không được giống tài liệu chính thức; Blender yêu cầu logo là thương hiệu phụ; Khronos yêu cầu cao tối thiểu 0,3 inch. Chưa đọc kỹ EULA của Unreal về việc dùng logo trong báo cáo học thuật. `gltf-logo.pdf` do Edge in ra từ `gltf.svg` vì LaTeX không chèn SVG trực tiếp.
- **Số hình:** không ghi cứng số hình hay số bảng trong văn bản hay bàn giao; dùng `\ref` và nhãn. Thêm hình ở chương 2 đã làm số hình lùi 4 số trở đi.
- Nhãn và mã được tham chiếu chéo: `ch:gioithieu`, `tab:muctieu`, M1 đến M6 (chương 2 và 7 dùng); không đổi khi sửa bảng.
- `main.tex`: dòng `geometry` và khối `fancyhdr` (`\headheight` đủ cho logo, nếu không `fancyhdr` báo cảnh báo mọi trang); màu liên kết ở `\hypersetup` (`citecolor=blue`, đổi `black` nếu bản in cần).
- Số liệu chương 1 đã đối chiếu với Perforce (PDF 2025) và JetBrains; không thêm số liệu AAA nếu không kèm lưu ý ít người trả lời từ AAA.
- Template khoa dùng lớp `book` với `\chapter`; báo cáo dùng `article` với `\section`, chưa đổi. Nguồn web dùng `biblatex` kiểu IEEE, ngày truy cập trong `note` của `references.bib`.

## 6. Chưa kiểm chứng

- Chưa đọc kỹ chương 6, 7 và từng mục `references.bib` (ngoài ba mục của chương 1).
- Chưa đối chiếu số liệu trong chương với repo mã nguồn (số test, số tài liệu `docs/`); riêng kết quả `ctest` và phiên bản thư viện ở chương 6 đã lấy từ lần dựng lại ngày 10/12/2026.
- Phần "Cấu hình máy" ở chương 6 mới đọc lại ngày 10/12/2026; chưa chạy Editor trên card rời RTX 3050.
- Chưa biết khoa có yêu cầu riêng cho HK261 ngoài template và bài mẫu.
- Header bảng chỉ kiểm bằng `pdftoppm` ở 96, 110 và 150 dpi; chưa thử trên Edge, Chrome hay Acrobat của người dùng. Trang 2 (bảng phân công) có dải xám phụ báo "CHECK" ở bộ kiểm, chưa xem bằng mắt.
- Văn bản ghi chú nhãn hiệu (tiếng Anh) trước mục 2.6 gồm một câu do người soạn viết ("This report is not an official ... publication"), không phải văn bản bắt buộc của hãng nào.
