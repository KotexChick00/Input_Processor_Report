# Báo cáo Đồ án chuyên ngành CO4029: trình xem mô hình 3D (InputProcessor)

Repo LaTeX của báo cáo cho đề tài "Viết chương trình hiển thị các dạng file mô hình trong đồ họa máy tính" (HCMUT). Nội dung viết bằng tiếng Việt.

## Cấu trúc repo

- `main.tex` ghép `front/` (bìa, lời cảm ơn, lời cam đoan, tóm tắt, phân công) và `chapters/01..07`, `chapters/phuluc.tex`. Macro ở `macros.tex`, kiểu trình bày ở `styles.tex`, tài liệu tham khảo ở `references.bib` (biblatex, kiểu IEEE), ảnh ở `figures/chuongNN/`.
- Tài liệu làm việc (đọc trước khi sửa bài):
  - `NGUYEN-TAC-VIET-BAI.md`: nguyên tắc viết, **bắt buộc**.
  - `BAN-GIAO.md`: hiện trạng bàn giao.

## Biên dịch và kiểm

```sh
pdflatex -interaction=nonstopmode main.tex && biber main && pdflatex -interaction=nonstopmode main.tex && pdflatex -interaction=nonstopmode main.tex
grep -c Overfull main.log; grep -i undefined main.log
```

- Phải đạt: 0 `undefined`, 0 cảnh báo biber. Chỉ chấp nhận 3 Overfull khoảng 37 pt của ba sơ đồ thành phần (được lấn lề theo NGUYEN-TAC mục 6).
- Biên dịch lỗi sau một lần hỏng giữa chừng: xóa `main.bcf`, `main.bbl` rồi chạy lại.
- Sửa hình, bảng hay bố cục trang thì xuất trang PDF ra ảnh (`pdftoppm -f N -l N -r 70 -png main.pdf out`) và xem lại. Số trang PDF = số trang in + 13.
- Số trang hiện tại (19/12/2026): ch1 1–4, ch2 5–9, ch3 10–25, ch4 26–36, ch5 37–57, ch6 58–73, ch7 74–78, phụ lục 82–88. Chương 5 không quá 24 trang.

## Mã nguồn mà báo cáo mô tả

- Repo gốc: `/home/xchinh/workspace/InputProcessor` (remote `KotexChick00/InputProcessor`), **chỉ đọc**, không checkout, không sửa. Bản sao cục bộ có thể cũ: `git fetch origin` trước. `D:\InputProcessor` trong BAN-GIAO.md là bản trên Windows.
- Commit mốc của báo cáo: `4f7c762`. Đọc bằng cách giải nén ra scratchpad:
  `git -C /home/xchinh/workspace/InputProcessor archive 4f7c762 | tar -x -C <scratchpad>/ip`.
- `/home/xchinh/workspace/InputProcessor/dac-ta.md` (chưa commit, viết nháp) **không được coi là đặc tả của nhóm** (chốt 18/12/2026): bài không trình bày bốn thành phần INPUT_READER, MODEL_PROCESSOR, INTERACTIVE_HANDLER, OUTPUT_DISPLAYER, không có cột TP, không có bảng ánh xạ thành phần; không đưa trở lại. Tài liệu kỹ thuật: `docs/01-LY-THUYET-NEN-TANG.md`, `02-KIEN-TRUC-MA-NGUON.md`, `03-TOAN-HOC-VA-VAT-LY-NEN-TANG.md`.
- Mọi khẳng định kỹ thuật trong bài phải đối chiếu được với mã tại `4f7c762` hoặc tài liệu trên; ghi tệp:dòng khi báo cáo kiểm.

## Quyết định đã chốt (không tự thay đổi)

1. **Không gỡ văn bản nội bộ** (`\TODO`, ghi chú "người soạn", "chữ đỏ", "các việc nhóm cần điền", ghi chú ở phụ lục B) cho tới khi nhóm chốt ai làm nội dung nào. Việc gỡ làm sau cùng. Ngoại lệ (19/12/2026): lời cảm ơn, lời cam đoan, tóm tắt đã gỡ hết ghi chú đỏ; không thêm lại.
2. **Thành viên đã rút** (chốt lại 19/12/2026, thay quyết định cũ): bài trình bày kiến trúc nền và mọi phần khác là công việc và quyết định của cả nhóm, không nêu ai làm phần nào, không có đoạn ghi nhận riêng ở lời cảm ơn, lời cam đoan hay chương 5. Không đưa trở lại.
3. **Khai báo dùng công cụ AI** chờ GVHD trả lời: không thêm vào `front/loicamdoan.tex`; không nêu tên công cụ AI trong nội dung báo cáo.
4. **Không dựng mã trên Linux**, không bịa số đo. Việc cần máy Windows của nhóm ghi `[W]`, việc cần nhóm quyết ghi `[N]`; bỏ qua và liệt kê lại.
5. **Chương 3 chỉ trình bày kiến thức cốt lõi** (chốt lại 18/12/2026, điều chỉnh 19/12/2026): không đoạn "Trong đề tài", không tên lớp, hàm, hằng số hay cách làm của mã nhóm (thuộc chương 5, 6). Không đưa vào chương 3: vòng lặp thời gian thực, skybox, camera quỹ đạo, mẫu thiết kế. Lý thuyết **chọn vật thể bằng tia** (dựng tia từ điểm bấm, giao tia với AABB theo phương pháp slab) được đưa lại (19/12/2026). Chương 3 viết đầy đủ hơn để thể hiện nhóm có tìm hiểu (19/12/2026): phép quay (Euler, quaternion), ma trận nhìn, Phong và Blinn--Phong có hình vector, vật liệu trong các định dạng (MTL, PBR metallic/roughness), lấy mẫu texture (wrap, lọc, mipmap, cubemap), shadow map (ma trận không gian đèn, PCF, bias), cấu trúc cảnh của Assimp; chỉ thêm kiến thức chương 5, 6 có dùng. Ví dụ trên tệp thật rút gọn, chỉ giữ phần chương 6 dẫn tới.
6. **Mở chương tối đa 2 câu, kết chương tối đa 3 câu**, không kể lại các mục; kết chương nêu chương **đạt được gì** (kết quả cụ thể), không tóm tắt nội dung; riêng chương lý thuyết (chương 3) nêu các kiến thức đã trình bày (19/12/2026). Mỗi thông tin chỉ trình bày đầy đủ ở một nơi; nơi khác dùng `\ref`.
7. Không đổi nhãn đã được tham chiếu (`ch:*`, `tab:muctieu`, M1–M6, FR1–FR12, NFR1–NFR8). FR13 đã bỏ theo quyết định 11.
8. Lý do của quyết định thiết kế chỉ ghi khi có nguồn (tài liệu kỹ thuật, mã, hoặc nhóm xác nhận); nếu không, để `\TODO{nhóm xác nhận lý do}`.

9. **Thuật ngữ** (chốt 18/12/2026): dùng thuật ngữ tiếng Anh cho khái niệm kỹ thuật (mesh, vertex, normal, texture, shader, framebuffer, depth buffer, shadow map, scene graph, node, picking, gizmo, use case...), giải thích ở bảng thuật ngữ phần đầu báo cáo thay vì diễn giải trong câu. Từ 19/12/2026 dùng "mô hình" (không "model", trừ tên menu và tên lớp), "kiểm thử" (không "test"), "inspector" cho phần hiển thị một loại component, "node mẫu" (không "preset").
10. **Chương 2** chỉ giữ bốn hệ thống tiêu biểu (Unity, Blender, glTF Sample Viewer, F3D), mỗi hệ thống một ảnh giao diện lấy từ trang chính thức của phần mềm, ghi nguồn; không dùng logo. **Chương 4** gom FR, NFR theo nhóm; đặc tả use case: ô trái ghi "Luồng chính"/"Luồng thay thế", ô phải chứa toàn bộ các bước đánh số, mỗi bước một dòng (macro `\ucb`); luồng thay thế ngắn.

11. **Use case và chương 5** (chốt 19/12/2026):
    - Bỏ UC7 "Viết ứng dụng trên engine", tác nhân "Lập trình viên ứng dụng" và FR13; ý engine dùng lại được (client dựng cảnh, gắn script không truy cập system, chương trình ví dụ) gộp vào NFR8.
    - Sáu use case, đều của người dùng Editor: UC1 Mở mô hình; UC2 Chọn và biến đổi node; UC3 Chỉnh thuộc tính node (sửa giá trị, thêm/gỡ component, gán texture; không còn preset); UC4 Quản lý cảnh và cây phân cấp (thêm node mẫu, đổi tên, xóa, kéo thả đổi cha, tạo cảnh mới); UC5 Điều khiển camera; UC6 Chỉnh ánh sáng, bóng đổ và skybox (FR11 mở rộng thêm skybox, không tạo FR mới).
    - Chương 5 không còn mục "Các quyết định thiết kế" (D1–D9) và bảng `tab:quyetdinh`: chỉ trình bày thiết kế cuối cùng; nội dung thiết kế của D1–D9 (slab, Kahn, quy đổi vật liệu, tìm texture, mesh, hệ tọa độ...) chuyển vào mục thành phần tương ứng; phương án đã xét bỏ. Không còn chữ "quyết định Dn" trong bài, dùng `\ref` tới mục.
    - Thứ tự chương 5: Kiến trúc tổng thể (ba tầng, sơ đồ thành phần) → Thiết kế các thành phần (Core, nhập mô hình, renderer, Editor; bảng giao diện chính và mẫu thiết kế đặt trong phần này) → Luồng xử lý chính → Xử lý lỗi → Thiết kế giao diện Editor → Truy vết yêu cầu sang thiết kế → Kết chương.

12. **Chương 6** (chốt 19/12/2026): Môi trường và công cụ → Hiện thực các thành phần (Engine, nhập mô hình, renderer và bóng đổ, Editor; mỗi phần nêu cách làm, đoạn mã ngắn trích từ `4f7c762` và vấn đề đã gặp) → Kết quả hiển thị → Kiểm thử (tự động TC1–TC10, thủ công MT1–MT8 theo UC1–UC6, hiệu năng) → Đánh giá theo yêu cầu → Kết chương. Chương 5 nói thiết kế gồm gì, chương 6 nói làm thế nào và kết quả ra sao. Không viết giọng nhật ký làm việc; giới hạn gom ở chương 7; hướng dẫn biên dịch ở phụ lục A. Cột kết quả của MT1–MT8 chờ nhóm chạy trên Windows [W], không tự điền.

13. **Chương 7** (chốt 19/12/2026): Kết quả đạt được (bảng mục tiêu, mức đạt, căn cứ; so với chương 2) → Giới hạn hiện tại (bảng giới hạn, ảnh hưởng, hướng xử lý) → Kế hoạch đồ án tốt nghiệp (Gantt, bảng 15 tuần, rủi ro) → Kết luận. Không đưa lại bảng số commit. Mọi giới hạn nêu là sẽ xử lý phải có trong bảng kế hoạch, nếu không ghi "Chưa xếp lịch". M2, M4 ghi "Đạt một phần" cho tới khi có bằng chứng.

## Quy ước khi sửa

- `\code{}` dùng `\detokenize`: viết `_` trần, không `\_`, không chữ có dấu bên trong.
- Biên tập theo chuẩn ở NGUYEN-TAC mục 8 (mỗi chương một câu hỏi, một đoạn một luận điểm, chọn bảng/danh sách theo loại nội dung); chương 1 là bản mẫu. Bài mẫu tham khảo: `dacn.md` (ĐACN), `datn_chi.md` (ĐATN); chỉ đọc, **không commit** (có họ tên, MSSV).
- Viết thành đoạn văn liền, không lặp khuôn nhãn đậm (Ưu điểm / Nhược điểm / Kết luận...).
- Đánh số bảng, hình: thân bài chạy liền từ 1 (đặt lại bộ đếm bảng sau danh mục thuật ngữ trong `main.tex`); phụ lục đánh riêng A.1, B.1. Bảng phụ lục xếp theo thứ tự được nhắc lần đầu. Không dẫn vượt tới số bảng của chương sau, dùng `\ref` tới mục.
- Bảng: hàng tiêu đề `\rowcolor{headgray}[5.2pt][5.2pt]` sau `\noalign{\vskip0.5pt}`; bảng dài dùng `xltabular`; cột chữ dài dùng `>{\raggedright\arraybackslash}X`.
- Hình và bảng: `[H]` ở mọi mục của chương 5 và đa số chỗ khác; sơ đồ tuần tự ở mục 5.3 dùng `y=0.72cm` để vừa một trang cùng phần chữ. Không để hình đứng trước tiêu đề mục chứa nó, không để trang trống quá nửa (trừ trang cuối chương).
- Nguồn web mới trong `references.bib` ghi `note = {Truy cập ngày dd/mm/yyyy.}` và chỉ ghi điều đã đọc được ở nguồn chính thức.
- Git: commit theo chương hoặc theo cụm việc, thông điệp tiếng Việt dạng "Chương N: ..."; **không push**, không đổi nhánh (nhánh do Orca đặt). Người thực hiện phần sửa bài là Việt Cường (19/12/2026): commit với tác giả và người commit là `vietcuong13 <cuong.trinhvietk22@hcmut.edu.vn>` qua biến môi trường `GIT_AUTHOR_*`, `GIT_COMMITTER_*`, không đổi `git config`. Giữ ít commit: gộp theo chương, không tách commit nhỏ. Lịch sử trước khi gộp ở `refs/backup/truoc-khi-gop-20261219` (chỉ cục bộ).

## Quy trình ba agent (Orca)

Bài được sửa theo vòng: **gvhd** lập danh sách việc → **update** thực hiện → **test** kiểm → update sửa lỗi test báo → test kiểm lại. Vai trò, đầu vào, đầu ra và yêu cầu của từng agent ở `.claude/agents/gvhd.md`, `update.md`, `test.md`.

- **update** là phiên chính (pane "update"); gvhd và test chạy trong **các pane người dùng đã mở sẵn** cùng worktree, tên pane "gvhd" và "test".
- **Không mở terminal hay worker mới** (không dùng `worker-start --agent`, `--retry-of ... --agent`). Handle của pane đổi sau mỗi lần Orca khởi động lại, nên trước mỗi lần giao việc tìm lại theo tên pane:
  `orca terminal list` (lọc theo worktree này). Handle cũ báo `orphaned` hoặc `agent_unconfigured` là dấu hiệu đã đổi. Nếu agent trong pane đã thoát, báo người dùng mở lại agent trong pane đó rồi mới giao.
- Giao việc: viết spec vào `.claude/agent-work/spec-<agent>-vongN.md`, rồi
  `orca orchestration worker-start --environment local --spec-file <spec> --task-title "<tiêu đề>" --run <run> --terminal <handle pane>`.
  Spec phải nêu: phạm vi commit (`A..B`), tệp cần đọc, tiêu chí chấp nhận, đường dẫn báo cáo đầu ra, và nhắc đọc CLAUDE.md cùng `.claude/agents/<agent>.md`.
- Mở rộng phạm vi khi worker đang chạy: `orca orchestration send --to dispatch:<id> --subject ... --body ...`.
- Đọc tin: chỉ khi Orca báo, chạy `orca orchestration check --run <run> --terminal <handle của update>`; nếu báo `stable_pane_required` thì dùng `orca orchestration inbox --run <run>`. Không poll.
- Run hiện tại: `run_1d67b53efd78`.
- Báo cáo của các vòng lưu ở `.claude/agent-work/`: `gvhd-vongN.md`, `update-vongN.md`, `test-vongN.md`.
