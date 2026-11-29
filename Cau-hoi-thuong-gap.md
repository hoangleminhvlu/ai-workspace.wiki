# Câu hỏi thường gặp

**Ứng dụng mở ra AI Workspace của AI-TECH Center, Tổ chức của tôi ở đâu?**
Lần đầu mở, ứng dụng tự vào AI Workspace của AI-TECH Center. Trên màn hình đăng nhập, chọn Tổ chức của bạn trong ô
"Chọn Tổ chức" rồi bấm "Chuyển". Ứng dụng ghi nhớ Tổ chức sau lần đăng nhập thành công đầu tiên.

**Tổ chức của tôi không có trong danh sách?**
Thường là Tổ chức có máy chủ AI chỉ chạy trong mạng nội bộ. Chọn mục cuối "Tổ chức khác: nhập địa chỉ do Quản trị viên
cung cấp…", nhập địa chỉ mà Quản trị viên của Tổ chức cung cấp rồi bấm "Kết nối". Máy tính, điện thoại phải nối vào mạng của Tổ chức (Wi-Fi nội bộ hoặc VPN).
Ứng dụng không hiển thị lại địa chỉ này.

**Windows báo "Windows protected your PC" khi cài?**
Bộ cài bản dùng thử chưa được ký số. Bấm "More info", rồi "Run anyway" nếu tệp tải từ trang
[Releases](https://github.com/hoangleminhvlu/ai-workspace/releases) chính thức. Kiểm tra mã SHA-256 theo hướng dẫn trong tệp ZIP.

**Android không cho cài, hoặc Play Protect cảnh báo?**
Ứng dụng chưa phát hành trên Google Play. Khi Android hỏi, cho phép cài ứng dụng không rõ nguồn gốc ("Install unknown apps")
đối với ứng dụng dùng để mở tệp APK; nếu Play Protect cảnh báo, chọn "Thông tin chi tiết" rồi "Vẫn cài đặt". Chỉ làm vậy với tệp
tải từ trang [Releases](https://github.com/hoangleminhvlu/ai-workspace/releases) chính thức. Đã cài bản trước: cài đè lên, không cần gỡ.

**Làm sao biết tệp APK là bản chính thức?**
Tệp APK được ký bằng chứng thư của iThunder AI Workspace, dấu vân tay SHA-256:
`394558b8f8f5026123e861d7e4b5b16fac1240131e1833720c192055d8700328`
(ghi trong `HUONG_DAN_CAI_DAT.txt` và trên trang phát hành). Mã SHA-256 của từng tệp nằm trong `SHA256SUMS.txt`.

**Android báo không cài được bản mới đè lên bản cũ?**
Bản đang cài là bản thử nghiệm nội bộ ký bằng khóa khác. Gỡ bản cũ, cài bản mới, rồi chọn lại Tổ chức và đăng nhập. Các bản
phát hành trên trang Releases (từ 6.11.16) cùng chứng thư nên cài đè được.

**Mã SHA-256 của tệp ZIP không khớp với trang phát hành?**
Tệp ZIP có thể đã được đóng gói lại cùng phiên bản (ví dụ thay tài liệu TL1 mới). Tải lại từ trang phát hành; tệp cài đặt
bên trong không đổi, đối chiếu với `SHA256SUMS.txt`.

**Có bản cho iPhone, iPad không?**
Chưa có. Trên iPhone, iPad, hãy dùng AI Workspace qua trình duyệt web (Safari) tại địa chỉ do Quản trị viên của Tổ chức cung cấp.

**Bản Web hiện thông báo "Nên dùng ứng dụng AI Workspace"?**
Bản Web luôn phải kiểm tra người thật khi quét FaceID; ứng dụng Windows, Android an toàn và tiện lợi hơn. Đây là khuyến nghị, không
bắt buộc: bấm "Windows Desktop" hoặc "Android Mobile" để mở trang phát hành, hoặc "Tiếp tục bằng Web App" để đăng nhập như bình thường.
Thông báo hiện một lần trong mỗi thẻ (tab) trình duyệt; xem lại bằng "Tải ứng dụng Windows / Android" ở cuối trang Đăng nhập. Bạn chỉ
thấy thông báo khi Tổ chức đã cập nhật bản Web mới.

**Bấm nút tải ứng dụng nhưng không mở được trang GitHub?**
Mạng của bạn có thể không vào được Internet hoặc chặn GitHub. Dùng mạng khác để tải, hoặc nhận bộ cài từ Quản trị viên của Tổ chức.

**Quét khuôn mặt yêu cầu quay mặt, nhắm mắt?**
Đó là bước kiểm tra người thật, để ảnh chụp không dùng để đăng nhập được. Làm theo hướng dẫn trên màn hình, ở nơi đủ sáng.
Bước này luôn có trên bản Web và trên ứng dụng 6.11.21 trở về trước. Từ bản ứng dụng 6.11.23, khi AI Gateway của Tổ chức đã cập nhật,
ứng dụng Windows và Android chỉ cần bạn nhìn thẳng vào camera.

**Ứng dụng hỏi mã xác nhận 8 số gửi qua Email?**
Từ bản ứng dụng 6.11.23, mỗi máy tính, điện thoại phải được xác nhận một lần. Sau khi khuôn mặt khớp trên thiết bị mới, hệ
thống gửi mã tới Email đăng ký của bạn; nhập mã trên chính thiết bị đó rồi bấm "Đăng ký thiết bị". Mã có hiệu lực 10 phút, nhập sai tối đa
5 lần. Những lần sau không cần nhập mã. Bản Web không hỏi mã này.

**Đã cài 6.11.23 mà ứng dụng vẫn yêu cầu quay mặt, không hỏi mã?**
AI Gateway của Tổ chức chưa cập nhật. Làm theo hướng dẫn kiểm tra người thật như trước; khi Tổ chức cập nhật xong, ứng dụng tự chuyển sang cách mới,
không cần cài lại.

**Không nhận được mã xác nhận thiết bị?**
Kiểm tra thư mục Spam, chờ 60 giây rồi bấm "Gửi lại mã". Nếu báo đã có quá nhiều yêu cầu gửi Email, hãy chờ khoảng 15 phút. Tài khoản chưa có
Email đăng ký: nhờ Quản trị viên của Tổ chức thêm Email.

**Nhận được thư mã xác nhận mà tôi không đăng nhập?**
Không đưa mã cho bất kỳ ai, kể cả người tự xưng là Quản trị viên. Báo ngay Quản trị viên của Tổ chức để cấp lại PassCode, và nên bật xác thực hai
lớp cho hộp thư.

**Mất điện thoại, máy tính đã đăng ký?**
Đăng nhập AI Workspace ở thiết bị khác hoặc bản Web, mở Hồ sơ cá nhân, mục "Thiết bị FaceID", bấm "Thu hồi"; đồng thời nhờ Quản trị viên cấp lại
PassCode. Thu hồi nhầm thì bấm "Khôi phục".

**Vì sao có lúc không phải quét khuôn mặt?**
Sau khi quét thành công, bạn được miễn quét trong thời hạn PassTime (mặc định 5 giờ, do Quản trị viên đặt), dùng chung cho bản Web và ứng dụng.

**Quên PassCode?**
Dùng "Tôi quên PassCode (GetCode)" trên màn hình đăng nhập; PassCode mới gửi về Email đã đăng ký.

**Chữ trên màn hình quá nhỏ (Windows)?**
Từ bản 6.11.29: nút "Cỡ chữ" chỉ phóng to chữ, khung giữ nguyên (Ctrl Shift + / Ctrl Shift - / Ctrl Shift 0); nút "Cỡ hiển thị"
phóng to cả giao diện (Ctrl + / Ctrl - / Ctrl 0). Hai nút nằm ở cuối thanh bên trái của AI Chat/Work và cuối danh sách hội thoại
của Trao đổi trực tuyến. Trên Android, chữ to nhỏ theo cỡ chữ trong Cài đặt của điện thoại.

**Đổi mô hình AI cho Trợ lý AI (@ai) trong nhóm?**
Từ bản 6.11.29, khi AI Gateway của Tổ chức đã cập nhật: dùng ô "Trợ lý AI dùng" dưới ô soạn tin. Mô hình chọn riêng cho từng hội
thoại, dùng chung cho cả nhóm, thành viên nào cũng đổi được, không ảnh hưởng mô hình ở AI Chat/Work cá nhân. Mô hình On-Clouds chỉ
có khi trong nhóm có Quản trị, Quản trị Đơn vị, Giảng viên hoặc Nhân viên.

Câu hỏi khác: xem tài liệu Hướng dẫn sử dụng (TL1) có trong gói tải về (mục 2.8 cài đặt, mục 12 câu hỏi thường gặp), hoặc gửi Email **ai-tech.center@vlu.edu.vn**.
