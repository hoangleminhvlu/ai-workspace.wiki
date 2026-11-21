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

**Quét khuôn mặt yêu cầu quay mặt, nhắm mắt?**
Đó là bước kiểm tra người thật, để ảnh chụp không dùng để đăng nhập được. Làm theo hướng dẫn trên màn hình, ở nơi đủ sáng.

**Quên PassCode?**
Dùng "Tôi quên PassCode (GetCode)" trên màn hình đăng nhập; PassCode mới gửi về Email đã đăng ký.

**Chữ trên màn hình quá nhỏ (Windows)?**
Dùng nút "Cỡ hiển thị" ở cuối thanh bên trái, hoặc Ctrl + / Ctrl - / Ctrl 0.

Câu hỏi khác: xem tài liệu Hướng dẫn sử dụng (TL1) có trong gói tải về (mục 2.8 cài đặt, mục 12 câu hỏi thường gặp), hoặc gửi Email **ai-tech.center@vlu.edu.vn**.
