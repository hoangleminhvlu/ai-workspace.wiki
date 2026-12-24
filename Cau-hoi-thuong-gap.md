# Câu hỏi thường gặp

**Mở ứng dụng lần đầu, tôi vào Tổ chức của mình thế nào?**
Từ bản 6.12.9, ứng dụng không có danh sách Tổ chức sẵn và không tự vào AI Workspace của AI-TECH Center. Hỏi Quản trị viên của
Tổ chức địa chỉ AI Gateway, dạng `https://<tên miền>` (qua Internet) hoặc `http://<địa chỉ IP>:<cổng>` (trong mạng nội bộ; máy
tính, điện thoại phải nối vào mạng của Tổ chức qua Wi-Fi nội bộ hoặc VPN). Địa chỉ cũng hiện trên trang web AI Workspace của
Tổ chức, có nút "Sao chép". Nhập vào màn hình đăng nhập rồi bấm "Kết nối"; kiểm tra khung "AI Workspace của Tổ chức" đúng tên
Tổ chức của bạn rồi nhập PassCode.

**Khi nào ứng dụng ghi nhớ địa chỉ AI Gateway?**
Sau lần đăng nhập thành công đầu tiên: quét FaceID xong (lần đầu trên thiết bị mới, Tổ chức chấp nhận thiết bị khi bạn nhập mã
xác nhận gửi tới Email), hoặc nhập PassCode khi thời hạn PassTime còn hiệu lực (kể cả trên thiết bị mới, không phải quét khuôn
mặt). Lần sau ứng dụng vào thẳng Tổ chức đó và không hiển thị lại địa chỉ. Muốn vào Tổ chức khác: bấm "Nhập địa chỉ AI Gateway
khác". Đã đăng nhập bằng bản 6.12.8 trở về trước: cài bản mới đè lên, ứng dụng vẫn nhớ Tổ chức của bạn.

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

**Có bản cho máy tính Linux không?**
Có, bản thử nghiệm từ 6.12.9 (ngày 09/12/2026), bản mới nhất 6.12.21: tệp `iThunder-AI-Workspace-6.12.21-Linux.zip` trên
[trang phát hành](https://github.com/hoangleminhvlu/ai-workspace/releases/latest), gồm gói `.deb` (Ubuntu 22.04, Debian 12 trở lên:
`sudo apt install ./<tệp .deb>`) và `.AppImage` (bản Linux khác, cần `libfuse2`). Máy Linux cũ hơn Ubuntu 22.04 (glibc dưới 2.35)
không chạy được. Gỡ: `sudo apt remove i-thunder-ai-workspace`. Camera cho FaceID, gọi thoại, video chưa thử trên máy Linux thật;
gặp lỗi xin báo kèm bản Linux đang dùng (TL1, mục 2.8).

**Có bản cho iPhone, iPad không?**
Chưa phát hành công khai. Từ ngày 21/12/2026, người đã đăng ký tài khoản iThunder AI OS có thể đăng ký cài đặt: mở trang web
AI Workspace của Tổ chức trên iPhone, iPad hoặc máy Mac, bấm thẻ **iPhone, iPad, máy Mac**, điền biểu mẫu rồi gửi email do ứng
dụng thư soạn sẵn; bộ phận hỗ trợ kỹ thuật sẽ trả lời qua email tài khoản của bạn (thẻ hiện khi Tổ chức đã cập nhật bản Web).
Trong lúc chờ, hãy dùng máy Windows 11, máy Linux hoặc điện thoại Android. Trình duyệt web (Safari) chỉ đăng nhập được khi Tổ chức
chưa đóng bản Web. Bản iOS, iPadOS và macOS đang được build thử (chưa ký, chưa cài được), sẽ phát hành
qua TestFlight khi có tài khoản Apple Developer (TL2, mục 4.6).

**Bản Web hiện thông báo "Nên dùng ứng dụng AI Workspace"?**
Bản Web luôn phải kiểm tra người thật khi quét FaceID; ứng dụng Windows, Android an toàn và tiện lợi hơn. Đây là khuyến nghị, không
bắt buộc: bấm "Windows Desktop" hoặc "Android Mobile" để mở trang phát hành, hoặc "Tiếp tục bằng Web App" để đăng nhập như bình thường.
Thông báo hiện một lần trong mỗi thẻ (tab) trình duyệt; xem lại bằng "Tải ứng dụng Windows / Android" ở cuối trang Đăng nhập. Thông
báo này chỉ có ở Tổ chức chưa đóng bản Web.

**Mở AI Workspace bằng trình duyệt chỉ thấy trang giới thiệu, không có ô PassCode?**
Tổ chức của bạn đã đóng bản Web: AI Workspace chỉ dùng qua Desktop App (Windows 11, khuyến nghị; Linux, bản thử nghiệm) hoặc Mobile App (Android, để trải
nghiệm). Trên trang đó, bấm "Desktop App" hoặc "Mobile App" để tải, cài theo `HUONG_DAN_CAI_DAT.txt`, rồi nhập địa chỉ AI Gateway hiện
trên trang (nút "Sao chép") vào màn hình đăng nhập của ứng dụng. iPhone, iPad, máy Mac: bấm thẻ đăng ký cài đặt trên trang (nếu có) hoặc liên hệ Quản trị viên.
Tài liệu TL1 (PDF) tải ngay trên trang này (TL1 bản 0.35, mục 2.4).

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

**Điện thoại của tôi không còn hỏi quét khuôn mặt? (thiết bị tin cậy)**
Từ ứng dụng Android 6.12.15, khi AI Platform của Tổ chức đã cập nhật: sau một lần quét FaceID thành công, điện thoại được tin cậy
30 ngày (Tổ chức đổi được số ngày, hoặc tắt), lần sau chỉ cần PassCode; mỗi lần quét FaceID lại gia hạn. Khi đó, thao tác quan trọng
(quản trị, tải về hoặc xuất tệp, xóa tệp, kết thúc nhóm, hỏi On-Clouds với dữ liệu Kho nội bộ; Bản Giáo dục: nộp bài thi) hiện hộp
**Xác nhận PassCode**. Xem, bỏ tin cậy ở tab **Tôi**, mục "Thiết bị FaceID" (nhãn "Thiết bị này", "Tin cậy đến"); bỏ tin cậy điện thoại
đang dùng thì phiên kết thúc, lần sau phải quét lại. Mất điện thoại: "Thu hồi" như câu ở trên. Máy tính và bản Web không có thiết bị
tin cậy. Cả 9 Tổ chức đã có từ 22/12/2026. Xem TL1 bản 0.47, mục 2.5 và 9.1; Bản Giáo dục: TL3
bản 0.21, mục 1.4.

**Quên PassCode?**
Dùng "Tôi quên PassCode (GetCode)" trên màn hình đăng nhập; PassCode mới gửi về Email đã đăng ký.

**Chữ trên màn hình quá nhỏ hoặc quá lớn (Windows)?**
Từ bản 6.11.29: nút "Cỡ chữ" chỉ phóng to, thu nhỏ chữ, khung và biểu tượng giữ nguyên (Ctrl Shift + / Ctrl Shift - / Ctrl
Shift 0); nút "Cỡ hiển thị" phóng to cả giao diện (Ctrl + / Ctrl - / Ctrl 0). Hai nút nằm ở cuối thanh bên trái của AI Chat/Work
và cuối danh sách hội thoại của Trao đổi trực tuyến; bấm vào số phần trăm để về 100%, mức đã chọn được ghi nhớ trên máy. Trên
Android, chữ to nhỏ theo cỡ chữ trong Cài đặt của điện thoại; trên trình duyệt, dùng chức năng phóng to của trình duyệt (TL1,
mục 2.8).

**Đổi mô hình AI cho Trợ lý AI (@ai) trong nhóm?**
Từ bản 6.11.29, khi AI Gateway của Tổ chức đã cập nhật: dùng ô "Trợ lý AI dùng" dưới ô soạn tin. Mô hình chọn riêng cho từng hội
thoại, dùng chung cho cả nhóm, thành viên nào cũng đổi được và mọi người thấy ngay; để "Mặc định" thì dùng mô hình mặc định của
Tổ chức. Lựa chọn này không ảnh hưởng mô hình ở AI Chat/Work cá nhân, và ngược lại. Trước khi AI Gateway cập nhật, ô này không
hiện và @ai dùng mô hình đang chọn ở AI Chat/Work (TL1, mục 8.3).

**Vì sao tôi không thấy mô hình On-Clouds?**
Khi AI Gateway của Tổ chức đã cập nhật, mô hình On-Clouds (dịch vụ AI qua Internet, tốn phí của Tổ chức) chỉ dành cho Quản trị
viên, Quản trị Đơn vị, Giảng viên và Nhân viên; mô hình On-Premises thì mọi vai trò đều dùng được (TL1, mục 4.3). Trong Trao đổi
trực tuyến, danh sách của ô "Trợ lý AI dùng" theo vai trò cao nhất trong các thành viên của hội thoại: nhóm có một Nhân viên thì
chọn được mô hình On-Clouds, kể cả khi bạn là Sinh viên hay Đối tác. Bên cạnh ô chọn ghi vai trò đó.

**Trợ lý AI báo "Vai trò … không được dùng mô hình On-Clouds …"?**
Vai trò của bạn, hoặc với Trợ lý AI là vai trò cao nhất trong hội thoại, không được dùng mô hình đã chọn; thường gặp khi người có
vai trò cao đã rời nhóm. Chọn mô hình On-Premises (trong Trao đổi trực tuyến: ô "Trợ lý AI dùng"); liên hệ Quản trị viên nếu công
việc cần mô hình này (TL1, mục 12.2).

**Chế độ "Tự động" chọn mô hình AI thế nào?**
Khi Tổ chức đã cập nhật AI Platform và bản Web (AI-TECH Center: từ 06/12/2026), trên bản Web và ứng dụng từ 6.12.6, ô chọn mô hình (AI Chat/Work và ô "Trợ lý AI dùng" của Trao đổi trực tuyến) có mục
**Tự động (AI Gateway chọn mô hình)**. AI Gateway nhận ra loại câu hỏi và độ phức tạp rồi chọn mô hình On-Premise phù hợp nhất.
Mô hình On-Clouds chỉ được dùng khi vai trò được phép (trong nhóm: vai trò cao nhất) **và** có khuyến cáo: câu hỏi cần tin mới trên
Internet, tác vụ nặng mà mô hình On-Clouds tốt hơn rõ rệt, hoặc Máy chủ AI nội bộ chưa phục vụ được. Câu trả lời dùng tài liệu trong
Kho, tệp đính kèm luôn chạy On-Premise. Rê chuột lên nhãn "Tự động · <loại câu hỏi>" để xem lý do; muốn dùng một mô hình cố định
thì chọn mô hình đó như trước (TL1, mục 4.3, 4.6, 8.3; TL2, mục 8.10).

**Ứng dụng có mục "Lớp Học phần" (Bản Giáo dục) không?**
Có, từ ứng dụng 6.12.8. Từ 6.12.16, một ứng dụng dùng cho mọi AI Platform, có cả trang Trợ lý AI lập trình (TL1 bản 0.41, mục 2.8); ứng dụng riêng
iThunder AI Workspace EDU (6.12.13 – 6.12.15) không còn phát triển, hãy cài ứng dụng 6.12.16 rồi gỡ bản EDU. Mục **Lớp Học phần** ở thanh bên trái chỉ hiện khi bạn đăng
nhập vào AI Gateway của Tổ chức đã bật Bản Giáo dục (hiện là Khoa CNTT, VLSC); Tổ chức khác không thấy mục này. Không thấy mục trong
khi Tổ chức của bạn đã bật: kiểm tra ứng dụng đã là 6.12.8, đăng xuất rồi đăng nhập lại. Xem [Bản Giáo dục](Ban-Giao-duc).

**Bấm liên kết trong ứng dụng Windows không mở được trang?**
Ứng dụng Windows 6.12.6 trở về trước không mở liên kết ngoài (trong câu trả lời AI, Code-Server / JupyterLab của DevOps Lab, trang
tải ứng dụng). Từ 6.12.8, liên kết mở bằng trình duyệt mặc định của Windows; hãy cài bản mới. Trên Android, liên kết mở bằng trình
duyệt như trước.

**Mở lại hoặc tải lại trang thì ra trang trắng?**
Gặp ở trang có đường dẫn nhiều cấp (một Lớp Học phần, Lưu trữ nhóm). Ứng dụng 6.12.8 đã sửa. Trên bản Web chưa cập nhật, bấm vào
trang chủ AI Workspace rồi mở lại trang đó từ thanh bên trái.

**Dưới câu trả lời có dòng "Khuyến cáo: … mô hình On-Clouds phù hợp hơn"?**
AI Gateway thấy mô hình On-Clouds phù hợp hơn cho câu hỏi này nhưng vai trò của bạn (hoặc vai trò cao nhất của nhóm) chưa được dùng
mô hình On-Clouds, nên vẫn trả lời bằng mô hình On-Premise. Liên hệ Quản trị viên nếu công việc cần mô hình đó. Dòng "Giữ mô hình
On-Premise vì câu trả lời dùng Tri thức nội bộ" nghĩa là câu trả lời có dùng tài liệu trong Kho nên không gửi ra dịch vụ AI qua
Internet (TL1, mục 4.6, 12.1).

**Sao chép một đoạn mã hay bảng CSV trong câu trả lời?**
Khi AI Gateway và bản Web của Tổ chức đã cập nhật, đoạn mã (Python, SQL, JSON…) và dữ liệu CSV trong câu trả lời hiện trong khung
riêng, có tô màu cú pháp và số dòng. Dùng nút "Sao chép" trên khung để chép đúng nội dung gốc, "Tải về" để lưu thành tệp (.py,
.csv…; tệp CSV mở bằng Excel vẫn đúng tiếng Việt). Dữ liệu CSV hiện dạng bảng, bấm "Văn bản" để xem nguyên văn. Nút "Sao chép"
dưới câu trả lời vẫn chép cả câu trả lời (TL1, mục 4.7).

**Lịch sử Làm việc hiện hết câu hỏi rồi mới tới câu trả lời?**
Đây là lỗi của AI Platform cũ. Khi Tổ chức đã cập nhật, mọi phiên (kể cả phiên cũ) hiện xen kẽ đúng thứ tự Câu hỏi 1, Câu trả lời
1, Câu hỏi 2… Giờ của câu hỏi trong các phiên cũ có thể sớm hơn thực tế 7 giờ cho tới khi Quản trị viên chạy công cụ sửa giờ;
nội dung không bị ảnh hưởng (TL1, mục 7). AI Workspace của AI-TECH Center đã cập nhật và sửa giờ ngày 30/11/2026.

**Xuất lịch sử một nhóm Trao đổi trực tuyến ra Word?**
Bấm biểu tượng thành viên ở đầu hội thoại, chọn "Xuất DOCX". Tệp Word gồm thông tin nhóm, danh sách thành viên và toàn bộ tin
nhắn theo ngày, đúng như bạn thấy trên màn hình (TL1, mục 8.4).

**Kết thúc nhóm thì lịch sử có bị xóa không?**
Không. Người quản lý nhóm bấm "Kết thúc nhóm" thì nhóm biến khỏi danh sách của mọi thành viên, không ai gửi, sửa, xóa tin nhắn được
nữa và không mở lại được. Toàn bộ lịch sử (kể cả tin đã xóa và bản trước khi sửa) được lưu nguyên trạng trong cơ sở dữ liệu của
Tổ chức; chỉ Quản trị viên Tổ chức xem lại được, ở trang "Lưu trữ nhóm", chỉ đọc. Nếu cần giữ lịch sử, hãy "Xuất DOCX" trước khi
kết thúc nhóm (TL1, mục 8.4 và Phụ lục C.6).

**Trên điện thoại, giao diện khác và không thấy các mục quản trị?**
Từ 6.12.14, điện thoại dùng **giao diện gọn**: thanh tab dưới cùng **AI**, **Trao đổi**, **Tra cứu** (Lịch sử làm việc, Kho Dữ liệu),
**Lớp học** (Tổ chức bật Bản Giáo dục), **Tôi**. Kho Dữ liệu xem, tìm được; từ 6.12.21 tải lên được (nút đính kèm ở tab **AI**,
nút **Tải lên** ở Kho Dữ liệu, với Kho bạn có quyền Quản trị). Xóa tệp, đồng bộ Kho Tri thức và các trang
quản trị (Quản trị Định danh, Quản trị Phân vùng Kho Tri thức, Giám sát Hệ thống, Tích hợp MCP, Lưu trữ nhóm) làm trên máy tính
hoặc máy tính bảng. Quyền của bạn không đổi. Máy tính bảng giữ giao diện đầy đủ; muốn dùng giao diện gọn thì bật ô **Giao diện
gọn** ở tab Hồ sơ của tôi (ghi nhớ trên máy đó, tắt lại cùng chỗ). Xem TL1 bản 0.37, mục 3.4; Lớp Học phần trên điện thoại: TL3 bản 0.15, mục 1.4.

**Nút Đăng xuất ở đâu? Trên điện thoại không thấy?**
Từ 6.12.14, trên điện thoại: chạm tab **Tôi** ở thanh dưới cùng, nút "Đăng xuất" nằm ở đầu trang. Từ 6.12.11, họ tên, vai trò và nút "Đăng xuất" nằm ngay dưới Logo ở đầu thanh bên trái, nên trên điện thoại chỉ cần chạm biểu
tượng menu là thấy. Ứng dụng 6.12.9 trở về trước và bản Web chưa cập nhật: nút nằm ở cuối thanh bên trái, hãy cuộn xuống hoặc cài
bản mới (TL1, mục 2.7).

**Thanh bên phải (Kho Dữ liệu) đâu rồi?**
Từ 6.12.11, thanh bên phải tạm ẩn; thư mục, tệp, tải lên, Đồng bộ Kho Tri thức nằm ở trang **Kho Dữ liệu**: bấm "Kho Dữ liệu" ở
thanh bên trái, "Mở Kho Dữ liệu" trên thẻ thông tin Kho, hoặc gõ `/data`. Bấm mũi tên ở đầu trang để về khung AI Chat/Work với
kho đang xem (TL1, mục 3.3).

**Metadata của Kho Dữ liệu là gì? Sao tôi chưa thấy?**
Metadata mô tả từng tệp trong Kho theo mẫu (tiêu đề, tác giả, ngày, số hiệu công văn, chứng từ, ảnh, âm thanh, video...), lưu ngay
cạnh tệp và tìm được không phân biệt dấu; Kho Dữ liệu cũng lưu được ảnh, âm thanh, video, tệp Office (chỉ PDF, DOCX, TXT, MD được
dùng để AI trả lời, thêm ảnh khi AI Platform có OCR). Ứng dụng từ 6.12.11 có giao diện, nhưng chỉ hiện khi AI Platform của Tổ chức đã
cập nhật: cả 9 Tổ chức đã có từ 22/12/2026. Cách xem, thêm, tìm metadata: TL1 bản 0.47, mục 5.8 (kỹ
thuật: TL2 bản 0.40, mục 7.8).

**Xóa hoặc tải tệp lên Kho báo "máy chủ dữ liệu không cho phép ghi"?**
Bạn có quyền với Kho trên AI Workspace, nhưng thư mục đó trên máy chủ dữ liệu không cho ghi. Thử lại nhiều lần không có tác dụng: gửi
Quản trị viên tên thư mục nêu trong thông báo để kiểm tra quyền. Tệp của bạn vẫn còn nguyên. Các thông báo khác: **đã hết dung
lượng** (xóa bớt tệp không cần hoặc báo Quản trị viên), **kết nối đang gián đoạn** (thử lại sau ít phút). Cả 9 Tổ chức đã có từ
25/12/2026, không cần cài lại ứng dụng. Xem TL1 bản 0.47, mục 5.4; Quản trị viên: TL2 bản 0.40, mục 7.5 và 11.3.

**Không thấy mục Hồ sơ cá nhân?**
Từ 6.12.11, người có quyền quản trị định danh chỉ thấy mục "Quản trị Định danh"; hồ sơ của bạn nằm ở tab "Hồ sơ của tôi" trong
trang đó (TL1, mục 9.1).

**Ứng dụng có dùng được với AI Platform của mọi Tổ chức không?**
Có, từ 6.12.16. Ứng dụng đọc bản và chức năng mà AI Platform của Tổ chức có bật, rồi chỉ hiện những mục dùng được; trang Đăng
nhập có nhãn **Bản Giáo dục** hoặc **Bản Doanh nghiệp** khi AI Platform cho biết. Mục **Trợ lý AI lập trình** chỉ hiện khi AI
Platform có chức năng này và Tổ chức đã bật. Tổ chức thêm chức năng mới trên AI Platform: ứng dụng cũ vẫn dùng được (chỉ không
có mục mới), cài bản mới để dùng thêm khi Tổ chức cho phép.

**Tải ảnh chụp, bản scan văn bản giấy lên Kho để hỏi AI được không?**
Được khi AI Platform của Tổ chức có OCR (nhận dạng chữ): Bản Giáo dục cập nhật ngày 21/12/2026 trở đi hoặc Bản Doanh nghiệp
cập nhật ngày 22/12/2026 trở đi, và Quản trị viên đã cài bộ nhận dạng chữ trên máy chủ. Khi đó ứng dụng từ 6.12.21 cho chọn thêm ảnh `.png .jpg .jpeg .tif .tiff .bmp .webp`; PDF quét
được nhận dạng từng trang. Việc nhận dạng chạy trên máy chủ của Tổ chức, dữ liệu không đưa lên On-Clouds; một PDF quét nhiều trang
có thể mất vài phút. Chữ mờ, viết tay, con dấu, bảng biểu có thể nhận dạng sai: kiểm tra lại câu trả lời. **Cả 9
Tổ chức đã có từ 22/12/2026**. Cách dùng: TL1 bản 0.47, mục 5.2; Quản trị viên cài bộ nhận dạng
chữ theo TL2 bản 0.40, mục 7.9.

Câu hỏi khác: xem tài liệu Hướng dẫn sử dụng (TL1) có trong gói tải về (gói 6.12.21 kèm bản 0.41) ở
[kho tài liệu](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs) (mục 2.8 cài đặt, mục 8 Trao đổi trực tuyến,
mục 12 câu hỏi thường gặp và thông báo lỗi), hoặc gửi Email **ai-tech.center@vlu.edu.vn**.
