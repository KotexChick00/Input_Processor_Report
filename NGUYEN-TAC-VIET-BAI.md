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
