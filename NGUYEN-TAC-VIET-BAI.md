# Nguyên tắc viết bài

Áp dụng cho nội dung báo cáo (`front/`, `chapters/`). Các nguyên tắc dưới đây đã được nêu hoặc được áp dụng trong quá trình soạn; sửa tại đây khi có thay đổi.

## 1. Giữ văn bản gọn

- Ghi kết quả và điều kiện cần để hiểu kết quả. Không kể cách lấy số liệu, quá trình sửa lỗi hay lý do đổi cấu hình, nếu người đọc không cần chúng để hiểu hoặc kiểm lại kết quả.
- Không chen vào câu chính một ngoặc đơn dài giải thích nguồn gốc con số (ví dụ "đọc từ thư mục X ngày Y, sau khi nâng Z vì ..."). Con số cần có ngày thì ghi ngày, còn lại bỏ.
- Không lặp một thông tin ở hai nơi (ví dụ cấu hình máy chỉ ghi ở mục môi trường, mục khác chỉ trỏ lại).
- Không thêm câu giải thích khi bảng hoặc hình đã nói đủ.
- Không dùng câu báo trước cấu trúc ("Mỗi quyết định ghi: vấn đề, phương án, lựa chọn, đánh đổi") và không lặp một khuôn nhãn đậm (Vấn đề / Phương án / Lựa chọn / Đánh đổi) cho mọi mục. Viết thành đoạn văn liền, để thứ tự ý tự hiện ra.

## 2. Không nhắc đến AI trong nội dung

- Nội dung báo cáo không nêu tên công cụ AI, tệp cấu hình của chúng, hay tên nhánh, thư mục có chữ đó. Dùng mô tả chung ("tài liệu quy tắc thiết kế của repo", "nhánh tích hợp của repo").
- Cây thư mục và đường dẫn vẫn phải đúng với repo: bỏ một mục thì ghi chú cây chỉ liệt kê mức thư mục chính.
- Nếu khoa yêu cầu khai báo việc dùng công cụ AI, khai báo đó viết ở `front/loicamdoan.tex`, không bỏ. Cần xác nhận với GVHD trước khi nộp.

## 3. Đúng với mã nguồn và thực tế đã làm

- Nội dung kỹ thuật phải khớp repo mã nguồn (một namespace `CoreEngine` cho `Core/`; tầng `Core` ← `Domain` ← `Editor`; client không thấy system; hiện chỉ có OpenGL 4.1 và wxWidgets; importer đi qua `AssimpSceneImporter` → `ModelNodeBuilder`). Các giới hạn ở chương 7 phải kiểm lại với mã trước khi nộp.
- Chỉ khẳng định 8 định dạng mà hộp thoại mở tệp của Editor liệt kê, và chỉ ghi "đạt" cho định dạng đã mở thử một tệp thật.
- Chưa đo thì ghi "chưa đo", không đoán. Chỗ còn thiếu đánh dấu `\TODO{...}`; gỡ hết trước khi nộp.
- Lý do thật của các quyết định thiết kế do nhóm viết hoặc xác nhận; không suy ra lý do rồi trình bày như thể nhóm đã cân nhắc.
- Số liệu phải ghi rõ nguồn và ngày (đếm test, số commit, phiên bản thư viện). Khi mã hoặc thư viện đổi, cập nhật lại các số liệu phụ thuộc.

## 4. Nguồn, trích dẫn và hình

- Chỉ trích sách và bài mà nhóm thật sự dùng. Mục `references.bib` chưa kiểm ghi `[CHƯA KIỂM TRA]` cho đến khi đối chiếu xong.
- Không thêm số liệu từ nhóm đối tượng ít người trả lời (ví dụ AAA) nếu không kèm lưu ý đó.
- Ảnh giao diện tự chụp, ghi phiên bản phần mềm và "Nguồn: ảnh chụp của nhóm". Không chép ảnh từ web khi chưa có phép.
- Ảnh xếp theo chương trong `figures/chuongNN/`.

## 5. Hình thức

- Dùng macro ở `macros.tex`: `\TODO{}`, `\code{}`, `\hinhcho{}`; khi có ảnh thật, thay `\hinhcho` bằng `figure` và `\includegraphics`.
- Không đổi nhãn đã được tham chiếu chéo (`ch:gioithieu`, `tab:muctieu`, M1 đến M6).
- Thống nhất thuật ngữ trong toàn bài ("model" hay "mô hình", "trình xem" hay "Editor").
- Sau khi sửa, biên dịch đủ lượt (`pdflatex`, `biber`, `pdflatex` hai lần) và xem lại lỗi `undefined` và `Overfull`.
- Sau khi thay đổi, hiển thị file `main.pdf` mới cho người dùng (gửi đường dẫn đầy đủ, hoặc mở trong panel) và nói rõ đã biên dịch lại.

## 6. Thứ tự làm việc

- Phần phân công và tỉ lệ đóng góp (`front/phancong.tex`, cột nhân sự chương 7) làm sau cùng.
- Không dùng tiếng Việt có dấu trong \code{} (phông đánh máy không có dấu: "tên" thành chữ lỗi); dùng tên tham số tiếng Anh hoặc đưa chữ có dấu ra ngoài \code.
- Sơ đồ thành phần được phép thu nhỏ phông chữ và lấn lề, mỗi lề tối đa 10% bề rộng trang A4 (21 mm). Hiện dùng `\hspace*{-17mm}\resizebox{190mm}`: lấn 17 mm trái, 13 mm phải. Các cột (nhóm) cách nhau rõ, mỗi nhóm chỉ một mũi tên từ đường chung.
- Trong sơ đồ, đường nối (mũi tên, đường sống của sequence diagram) không được cắt qua chữ. Nếu cắt qua thì dời chữ tới chỗ không bị cắt, gần thành phần mà chữ nhắc đến (nhãn của message đặt ở khoảng giữa hai đường sống, dùng tham số \msg[pos]{...}; nhãn tên nhóm đặt ở góc không có đường đi qua).

## 7. Mức độ và cách diễn đạt theo bài mẫu cùng cấp (`dacn.md`)

`dacn.md` là một báo cáo ĐACN CO4029 cùng khoa (05/2025, 53 trang, đề tài ứng dụng di động). Chỉ dùng để tham khảo cách trình bày; không chép nội dung, không commit tệp này (có thông tin cá nhân của nhóm khác).

**Lấy theo:**
- Mỗi bảng, hình, danh sách có câu dẫn nêu nó dùng để làm gì ("Bảng X so sánh … theo …, giúp làm rõ …"), không đặt bảng ngay sau tiêu đề.
- Câu nối giữa các mục: mục sau mở bằng ý của mục trước ("Xuất phát từ mục tiêu trên, …"), để người đọc thấy mạch vấn đề → mục tiêu → phạm vi → giải pháp.
- Đặc tả ca sử dụng theo khuôn cố định (tác nhân, mô tả, điều kiện đầu, luồng chính đánh số, luồng thay thế, điều kiện cuối); **luồng thay thế ghi rõ bước rẽ nhánh**: "Ở bước 3, nếu tệp lỗi …".
- Yêu cầu chức năng viết theo góc người dùng và kiểm được; câu "Hệ thống phải …" dùng được khi cần rõ chủ thể.
- Kế hoạch: mỗi việc có mô tả, thời gian, người thực hiện, kết quả mong đợi đo được (đã có ở `tab:kehoach`).
- Phần Tổng kết của toàn bài gồm các đoạn ngắn theo thứ tự: kết quả chính, đóng góp, hạn chế, hướng tiếp theo.
- Thuật ngữ tiếng Anh lần đầu ghi kèm trong ngoặc, sau đó dùng một cách gọi.

**Không lấy theo** (điểm yếu của bài mẫu):
- Số liệu không có nguồn, trích lời nhân vật, câu cảm thán ("phát minh vĩ đại nhất thế kỷ 21").
- Danh sách gạch đầu dòng với nhãn đậm "Mục đích / Thành phần / Chức năng" thay cho đoạn văn (trái mục 1).
- Tài liệu tham khảo thiếu URL, ngày truy cập, không theo IEEE.
- Lỗi chính tả, dính chữ, xưng "chúng em" lẫn "nhóm"; bài này xưng "nhóm" thống nhất.

**Về độ dài:** bài mẫu 53 trang và dừng ở phân tích, thiết kế; bài này đã có hiện thực và kiểm thử nên dài hơn là hợp lý, nhưng không thêm chi tiết mã chỉ để tăng độ dài. Chương 5 giữ ≤ 24 trang.


## 8. Chuẩn biên tập toàn bài (chốt 18/12/2026, theo nhận xét phản biện)

Mục đích: mỗi trang đều có thông tin cần thiết, người đọc hiểu ngay lần đầu. Không đặt mục tiêu số trang.

**Mỗi chương trả lời một câu hỏi** (nhắc lại ý chương trước thì dùng `\ref`, không viết lại):

| Chương | Câu hỏi | Mức cô đọng |
|---|---|---|
| 1. Giới thiệu | Vì sao cần làm đề tài? | Rất cao: chỉ vấn đề, lý do, mục tiêu, phạm vi, đóng góp |
| 2. Hệ thống liên quan | Giải pháp hiện có là gì? | Cao: mỗi hệ thống chỉ nêu đặc điểm liên quan và nhận xét |
| 3. Cơ sở lý thuyết | Cần kiến thức nào? | Trung bình: giữ công thức, nguyên lý thực sự dùng đến |
| 4. Phân tích yêu cầu | Hệ thống phải làm được gì? | Cao: ưu tiên bảng yêu cầu, ca sử dụng, tiêu chí chấp nhận |
| 5. Thiết kế | Tổ chức và giải quyết thế nào? | Trung bình: chỉ thiết kế cuối cùng, không liệt kê phương án đã xét (chốt 19/12/2026) |
| 6. Hiện thực và kiểm thử | Làm được gì, bằng chứng ra sao? | Trung bình: giữ quy trình thực nghiệm, số liệu, phân tích |
| 7. Tổng kết | Đạt gì, còn hạn chế gì? | Rất cao: theo mục tiêu, giới hạn, hướng phát triển |

**Quy tắc khi sửa từng đoạn:**
- Một đoạn một luận điểm: vấn đề → hệ quả → cách giải quyết, viết gọn trong vài câu. Không diễn giải lại cùng một lợi ích ở nhiều đoạn.
- Viết kết quả phân tích, không kể quá trình suy nghĩ của nhóm.
- Câu chủ động, ngắn, trực tiếp. Mỗi thuật ngữ chỉ giải nghĩa một lần (lần đầu xuất hiện trong bài).
- Chọn cấu trúc theo loại nội dung: so sánh nhiều đặc điểm → bảng; các bước xử lý → danh sách đánh số hoặc sơ đồ; nhóm chức năng → danh sách; một quyết định → một đoạn ngắn; thông số → bảng thông số; kết quả kiểm thử → bảng kèm nhận xét.
- Tách luận điểm chính khỏi chi tiết: chi tiết triển khai (thứ tự tìm kiếm, ngoại lệ, giới hạn) để ở chương 5, 6, không đưa vào chương 1, 3.
- Không xóa giải thích kỹ thuật quan trọng ở chương 3, 5, 6 chỉ để giảm trang. Không thêm kết quả chưa kiểm chứng; tránh khẳng định khó chứng minh như "hiển thị đúng" nếu không kèm tiêu chí.
- **Định dạng trước, văn xuôi sau** (người dùng chốt 18/12/2026): nội dung so sánh dùng bảng, các bước dùng danh sách đánh số hoặc sơ đồ, nhóm chức năng dùng danh sách, thông số dùng bảng thông số, kết quả kiểm thử dùng bảng kèm nhận xét; chỉ giải thích một quyết định mới viết thành một đoạn ngắn. Bảng chuẩn ở KE-HOACH giai đoạn 7.
- **Cô đọng không phải viết cụt** (người dùng nhận xét 18/12/2026, bản 3 trang "ngắn quá"). Theo bài mẫu `datn_chi.md` (ĐATN cùng khoa, chỉ đọc tham khảo, không commit vì có họ tên và MSSV):
  - Câu dẫn và đoạn giải thích viết đủ câu, có câu nối giữa các ý ("Bên cạnh đó", "Từ những khó khăn trên", "Xuất phát từ bài toán trên"); mỗi đoạn mở bằng câu chủ đề.
  - Chương 1 của bài mẫu: bối cảnh có ví dụ cụ thể → hạn chế hiện có → hướng giải quyết → "Xuất phát từ..., nhóm lựa chọn đề tài... Đề tài không chỉ... mà còn..."; mục tiêu là một câu dẫn + danh sách, mỗi mục 1–3 câu; phạm vi là danh sách có mục con.
  - Chương khảo sát: mỗi hệ thống gồm đoạn giới thiệu, tính năng nổi bật, đoạn nhận xét (điểm mạnh, "Tuy nhiên" hạn chế); cuối mục là bảng so sánh và đoạn chỉ ra khoảng trống mà đề tài giải quyết.
  - Chương lý thuyết: định nghĩa → đặc điểm → so sánh bằng bảng → đoạn tổng hợp. Chương thiết kế: yêu cầu đặt ra cho thiết kế → bảng so sánh phương án theo yêu cầu → lựa chọn.
  - Không theo bài mẫu ở chỗ lặp nhãn "Ưu điểm/Nhược điểm" (quyết định đã chốt trong CLAUDE.md).
- Chương 1 hiện tại (5 trang, commit kèm mục này) là bản mẫu cho cách viết này.
