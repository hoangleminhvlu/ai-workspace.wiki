# iThunder AI Workspace

AI Workspace là giao diện người dùng của **iThunder AI OS**, nền tảng AI dùng chung chạy trên hạ tầng của Tổ chức
(On-Premise), do Trung tâm AI-TECH, Trường Đại học Văn Lang phát triển. Dùng qua **Desktop App** (Windows 11, khuyến nghị; Linux, bản thử nghiệm)
và **Mobile App** (Android, để trải nghiệm). Từ ngày 09/12/2026 bản Web trên trình duyệt đã đóng (xem bên dưới).

## Tải về
Bản mới nhất: **6.12.21** (ngày 21/12/2026), tại [trang phát hành](https://github.com/hoangleminhvlu/ai-workspace/releases/latest).
Một ứng dụng dùng cho mọi AI Platform: bản Doanh nghiệp, Bản Giáo dục và các bản theo lĩnh vực sau này.

| Thiết bị | Tệp tải về | Gồm |
|---|---|---|
| Máy tính Windows 11 (64-bit) | `iThunder-AI-Workspace-6.12.21-Windows.zip` | Bộ cài `.exe`, tài liệu Hướng dẫn sử dụng (TL1) bản 0.41, hướng dẫn cài đặt, mã kiểm tra |
| Máy tính Linux 64-bit: Ubuntu 22.04, Debian 12 trở lên (bản thử nghiệm) | `iThunder-AI-Workspace-6.12.21-Linux.zip` | Gói `.deb` và `.AppImage`, TL1 bản 0.41, hướng dẫn cài đặt, mã kiểm tra |
| Điện thoại, máy tính bảng Android 7.0 trở lên | `iThunder-AI-Workspace-6.12.21-Android.zip` | Tệp cài đặt `.apk`, TL1 bản 0.41, hướng dẫn cài đặt, mã kiểm tra |
| iPhone, iPad, máy Mac | Chưa phát hành công khai | Đăng ký cài đặt bằng thẻ **iPhone, iPad, máy Mac** trên trang web của Tổ chức (khi Tổ chức đã cập nhật bản Web, xem điểm mới 6.12.21); trong lúc chờ, dùng máy Windows 11, máy Linux hoặc Android |

**Đã triển khai ngày 09/12/2026.** AI-TECH Center và các Tổ chức đã cập nhật AI Platform và bản Web 6.12.9; người dùng đăng
nhập bằng ứng dụng Windows, Android 6.12.9, không ghi nhận lỗi. TL1 bản 0.32 ghi nhãn **ĐÃ CÓ** cho bản Web đóng, ứng dụng
Windows, Android 6.12.9 và khóa API On-Clouds. Gặp lỗi, xin báo theo [Góp ý và báo lỗi](Gop-y-va-bao-loi).

**Ứng dụng Linux, bản thử nghiệm (thêm ngày 09/12/2026).** Cùng mã 6.12.9 với bản Windows, chạy độc lập trên máy Linux,
không cần bản Web hay NGINX trên máy. Chưa ký số; đã thử trên máy ảo, chưa thử camera (FaceID, gọi thoại, video) trên máy Linux
thật: rất mong được góp ý. Nút tải bản Linux có trên trang web của Tổ chức khi Tổ chức cập nhật bản Web; trước đó tải ở trang phát
hành.

**Bản Web đã đóng (từ ngày 09/12/2026).** Mỗi Tổ chức tự quản lý AI Gateway của mình
(`https://<tên miền>.vn` qua Internet, hoặc `http://<địa chỉ IP>:<cổng>` trong mạng nội bộ, do Quản trị viên cung cấp). Mở địa
chỉ AI Workspace bằng trình duyệt chỉ thấy trang giới thiệu iThunder AI OS, không đăng nhập được. Trang này có:
- nút tải **Desktop App** (Windows 11, khuyến nghị, đầy đủ chức năng; Linux, bản thử nghiệm, khi Tổ chức đã cập nhật bản Web) và **Mobile App** (Android, để trải nghiệm; sau này một số
  chức năng chỉ có trên Desktop App), dẫn tới trang phát hành này;
- địa chỉ AI Gateway của Tổ chức kèm nút **Sao chép**, để nhập trong ứng dụng;
- liên kết tải tài liệu TL1 (PDF mới nhất), TL2, TL3 và Wiki này.

Cài ứng dụng, nhập địa chỉ AI Gateway rồi đăng nhập bằng PassCode như trước. Tổ chức cần dùng bản Web trong một thời gian
(ví dụ đang mở đăng ký học phần) có thể nhờ kỹ sư vận hành mở lại (TL1, mục 2.4). Xem [Câu hỏi thường gặp](Cau-hoi-thuong-gap).

**Nên dùng ứng dụng khi xác thực FaceID.** Bản Web luôn kiểm tra người thật (quay mặt, nhắm mắt theo hướng dẫn). Ứng dụng Windows,
Android chỉ cần nhìn thẳng vào camera; mỗi thiết bị có khóa riêng và được xác nhận một lần qua Email (từ bản 6.11.23, khi AI
Gateway của Tổ chức đã cập nhật).

### Cài đặt nhanh
**Windows 11**
1. Tải và giải nén tệp ZIP Windows, mở tệp `.exe`.
2. Nếu Windows hiện "Windows protected your PC": bấm "More info", rồi "Run anyway" (bộ cài chưa ký số).
3. Làm theo trình cài đặt, rồi mở "iThunder AI Workspace" từ menu Start.

**Android**
1. Tải tệp ZIP Android (trên điện thoại, hoặc tải trên máy tính rồi chép tệp `.apk` sang điện thoại), giải nén, mở tệp `.apk`.
2. Khi Android hỏi, cho phép cài ứng dụng không rõ nguồn gốc ("Install unknown apps") đối với ứng dụng dùng để mở tệp.
3. Nếu Google Play Protect cảnh báo, chọn "Thông tin chi tiết" rồi "Vẫn cài đặt" (ứng dụng chưa có trên Google Play).
4. Mở "iThunder AI Workspace"; khi quét khuôn mặt, cho phép ứng dụng dùng camera.

Từ bản 6.11.23, lần đầu đăng nhập trên mỗi thiết bị cần mã xác nhận gửi qua Email, khi AI Gateway của Tổ chức đã cập nhật
([Câu hỏi thường gặp](Cau-hoi-thuong-gap)).

Điểm mới của 6.11.29: nút **Cỡ chữ** trên Windows (chỉ phóng chữ, khung giữ nguyên); ô **Trợ lý AI dùng** trong Trao đổi trực
tuyến để chọn mô hình AI cho @ai theo từng hội thoại, độc lập với AI Chat/Work. Từ khi AI Gateway của Tổ chức cập nhật, mô hình
On-Clouds chỉ dành cho vai trò từ Nhân viên trở lên ([Câu hỏi thường gặp](Cau-hoi-thuong-gap); TL1 bản 0.23, mục 2.8, 4.3, 8.3).

Từ 6.11.30: **khung mã nguồn** trong câu trả lời (Sao chép, Tải về, CSV dạng bảng). Khi Tổ chức đã cập nhật AI
Platform và bản Web (bản ngày 30/11/2026): **Lịch sử Làm việc** xen kẽ đúng câu hỏi, câu trả lời; **Xuất DOCX** lịch sử nhóm,
**Kết thúc nhóm** (lịch sử lưu nguyên trạng, chỉ Quản trị viên xem ở **Lưu trữ nhóm**)
([Câu hỏi thường gặp](Cau-hoi-thuong-gap); TL1 bản 0.24, mục 4.7, 7, 8.4, C.6). AI Workspace của AI-TECH Center đã cập nhật
ngày 30/11/2026: các chức năng trên dùng được ngay, cả trên bản Web (TL1 bản 0.25 ghi nhãn **ĐÃ CÓ**).

Điểm mới của 6.12.6: **chế độ Tự động chọn mô hình AI.** Trong ô chọn mô hình có thêm mục **Tự động (AI Gateway chọn mô hình)**: AI
Gateway đọc từng câu hỏi (lập trình, phân tích, soạn thảo, dịch, hỏi Kho…) rồi chọn mô hình phù hợp, ưu tiên Tri thức nội bộ và
mô hình On-Premise; mô hình On-Clouds chỉ được dùng khi vai trò của bạn được phép và có khuyến cáo. Dưới câu trả lời có nhãn
"Tự động · <loại câu hỏi>" cho biết vì sao chọn mô hình đó. AI Workspace của AI-TECH Center đã cập nhật ngày 06/12/2026: chế độ
Tự động dùng được ngay trên bản Web và ứng dụng 6.12.6; ứng dụng 6.11.30 trở về trước chưa có mục này, hãy cài bản mới
([Câu hỏi thường gặp](Cau-hoi-thuong-gap); TL1 bản 0.27, mục 4.3, ghi nhãn **ĐÃ CÓ**; TL2 bản 0.28, mục 8.10).

**Cập nhật AI Platform ngày 25/12/2026.** Cả 9 Tổ chức đã chạy bản mới: khi không xóa hoặc không tải được tệp lên Kho Dữ liệu, thông báo
cho biết lý do (thư mục không cho ghi, hết dung lượng, mất kết nối) thay cho lỗi chung. Ứng dụng giữ 6.12.21, không cần cài lại. Xem
[Câu hỏi thường gặp](Cau-hoi-thuong-gap).

Điểm mới của 6.12.21 (ngày 21/12/2026):
- **Tải tập tin lên Kho trên điện thoại.** Giao diện gọn của điện thoại có nút đính kèm ở màn hình **AI** và nút **Tải lên** ở
  trang Kho Dữ liệu (tab **Tra cứu**), cho Kho Cá nhân và Kho Tổ chức mà bạn có quyền Quản trị. Xóa tệp, đồng bộ Kho Tri thức,
  sửa Metadata vẫn làm trên máy tính.
- **Tải ảnh chụp, PDF quét từ văn bản giấy để AI trả lời (OCR).** Khi AI Platform của Tổ chức có OCR (Bản Giáo dục cập nhật
  ngày 21/12/2026 trở đi, Bản Doanh nghiệp cập nhật ngày 22/12/2026 trở đi, và Quản trị viên đã cài bộ nhận dạng chữ trên máy chủ), Kho nhận thêm ảnh `.png .jpg .jpeg .tif .tiff .bmp .webp`;
  ảnh và trang PDF quét được nhận dạng chữ ngay trên máy chủ của Tổ chức (On-Premise) rồi đưa vào Kho Tri thức. AI Platform chưa
  có OCR thì ứng dụng giữ như cũ. Cả 9 Tổ chức đã có từ 22/12/2026.
- **Đăng ký cài đặt trên iPhone, iPad, máy Mac.** Trang web của Tổ chức (trang giới thiệu, tải ứng dụng) có thẻ **iPhone, iPad,
  máy Mac**: người đã đăng ký tài khoản iThunder AI OS điền biểu mẫu, ứng dụng thư trên máy soạn sẵn email gửi bộ phận hỗ trợ kỹ
  thuật; bộ phận này kích hoạt và gửi hướng dẫn cài đặt qua email tài khoản. Email không chứa PassCode. Thẻ hiện khi Tổ chức đã
  cập nhật bản Web (cả 9 Tổ chức đã cập nhật ngày 22/12/2026).

Cài đè lên 6.12.16 hoặc bản trước, không cần gỡ. Đã thử với AI Gateway giả lập, OCR tiếng Việt trên AI Platform giả lập, giao
diện iPhone, iPad, macOS và bản Linux trên GitHub Actions; chưa thử trên máy Windows, Linux, điện thoại Android thật: rất mong
được góp ý. Hướng dẫn: TL1 bản 0.42, mục 2.4 (đăng ký cài đặt trên thiết bị Apple), 3.4 (tải lên trên điện thoại), 5.2 và
Phụ lục C (OCR); gói tải về được đóng gói lại ngày 22/12/2026 với TL1 0.41, tệp cài đặt không đổi.

Điểm mới của 6.12.16 (ngày 16/12/2026): **một ứng dụng cho mọi AI Platform.** Từ bản này chỉ còn một ứng dụng iThunder AI
Workspace cho mọi Tổ chức và mọi bản AI Platform (bản Doanh nghiệp, Bản Giáo dục, các bản dành riêng cho từng lĩnh vực sau này);
ứng dụng riêng iThunder AI Workspace EDU không còn phát triển, mọi chức năng của nó đã có ở đây. Sau khi nhập địa chỉ AI Gateway,
ứng dụng tự nhận biết AI Platform của Tổ chức và chỉ hiện những mục dùng được: trang Đăng nhập có nhãn **Bản Giáo dục** hoặc **Bản
Doanh nghiệp** (khi AI Platform cho biết); mục **Trợ lý AI lập trình** (`/agents`, trên máy tính) chỉ hiện khi AI Platform có chức
năng này (Bản Giáo dục) và Tổ chức đã bật. AI Platform chưa cập nhật vẫn dùng được: mục nào AI Platform không có thì ẩn. Người
đang dùng ứng dụng EDU: cài ứng dụng này rồi gỡ bản EDU (hai ứng dụng khác mã định danh nên không tự cài đè). Cài đè lên 6.12.15
hoặc bản trước, không cần gỡ. Đã thử với AI Gateway giả lập (Bản Giáo dục và bản Doanh nghiệp) và trên GitHub Actions (Linux,
iPhone, iPad, macOS); chưa thử trên máy Windows, Linux, điện thoại Android thật. Các chức năng của 6.12.15, 6.12.14 giữ nguyên. Hướng dẫn: TL1 bản 0.40, mục 2.8, 3.1 và Phụ lục C (Bản Giáo dục: TL3 bản 0.17, mục 1.4, 5.1, 6.1); gói tải về được đóng gói lại ngày 16/12/2026 với TL1 0.40, tệp cài đặt không đổi.

Điểm mới của 6.12.15 (ngày 15/12/2026): **thiết bị tin cậy cho điện thoại.** Sau một lần quét FaceID thành công trên ứng dụng
Android, điện thoại được tin cậy 30 ngày (Tổ chức đổi được số ngày): những lần đăng nhập sau chỉ cần PassCode, không bật camera;
mỗi lần quét FaceID lại gia hạn. Khi đăng nhập bằng thiết bị tin cậy, thao tác quan trọng (quản trị, tải về hoặc xuất tệp Kho và
lịch sử nhóm, xóa tệp, kết thúc nhóm, hỏi On-Clouds với dữ liệu Kho nội bộ) phải nhập lại PassCode. Tab **Tôi** hiện "Thiết bị
này", "Tin cậy đến", nút **Bỏ tin cậy** và **Thu hồi**. Máy tính và bản Web không đổi. **Cần cập nhật AI Platform** của Tổ chức
(cả 9 Tổ chức đã có từ 22/12/2026); với AI Gateway cũ, ứng dụng vẫn đăng nhập bằng FaceID như trước. Cài đè lên bản trước. Đã thử với
AI Gateway giả lập trên trình giả lập Android; chưa thử trên điện thoại thật. Hướng dẫn: TL1 bản 0.39, mục 2.5 và 9.1 (Bản Giáo dục: TL3 bản 0.16, mục 1.4), ghi nhãn **ĐÃ CÓ**
 ([Câu hỏi thường gặp](Cau-hoi-thuong-gap)).

Điểm mới của 6.12.14 (ngày 14/12/2026): **giao diện gọn cho điện thoại.** Trên điện thoại (màn hình hẹp), AI Workspace dành
cho tra cứu và làm việc với AI Cá nhân, Nhóm: thanh tab dưới cùng gồm **AI**, **Trao đổi**, **Tra cứu** (Lịch sử làm việc và
Kho Dữ liệu, chỉ đọc), **Lớp học** (khi Tổ chức bật Bản Giáo dục) và **Tôi** (Hồ sơ cá nhân, Đăng xuất). Các trang quản trị
(Quản trị Định danh, Quản trị Phân vùng Kho Tri thức, Giám sát Hệ thống, Tích hợp MCP, Lưu trữ nhóm) và tải lên, xóa tệp, đồng
bộ Kho Tri thức làm trên máy tính hoặc máy tính bảng. Máy tính bảng, máy tính giữ giao diện đầy đủ; ai muốn dùng giao diện gọn
trên máy tính bảng thì bật **Giao diện gọn** ở tab Hồ sơ của tôi. Chỉ thay cách hiển thị, quyền vẫn do AI Platform kiểm tra;
không cần cập nhật AI Platform. Cài đè lên bản trước. Bản Web của các Tổ chức hiện đã là 6.12.16 trở lên. Đã thử với AI Gateway giả lập
(trình duyệt, trình giả lập iPhone, iPad); chưa thử trên điện thoại thật: rất mong được góp ý. Hướng dẫn: TL1 bản 0.37, mục 3.4
(Bản Giáo dục: TL3 bản 0.15, mục 1.4), ghi nhãn **ĐANG PHÁT TRIỂN** ([Câu hỏi thường gặp](Cau-hoi-thuong-gap)).

Điểm mới của 6.12.11 (ngày 11/12/2026): **giao diện gọn hơn.** Họ tên, vai trò và nút **Đăng xuất** nằm ngay dưới Logo ở đầu thanh
bên trái (trên điện thoại luôn thấy được); mục Định danh chỉ còn một mục: **Quản trị Định danh** (người có quyền) hoặc **Hồ sơ cá
nhân**. Thư mục, tệp, tải lên, đồng bộ của Kho chuyển sang **trang Kho Dữ liệu** đầy đủ: bấm "Kho Dữ liệu" ở thanh bên trái, "Mở Kho
Dữ liệu" trên thẻ thông tin Kho, hoặc gõ `/data`. Thanh bên phải tạm ẩn. Ứng dụng 6.12.11 cũng có **Metadata của Kho Dữ liệu**
(từ 6.12.10), chỉ hiện khi AI Platform của Tổ chức đã có chức năng này (cả 9 Tổ chức đã có từ 22/12/2026; mô tả kỹ thuật ở
TL2 bản 0.34, mục 7.8; cách dùng ở TL1 bản 0.36, mục 5.8; ghi nhãn **ĐÃ CÓ**). Bản Web của các Tổ chức
nay đã có giao diện này. Cài đè lên bản trước, không cần cập nhật AI Platform. Đã thử với AI Gateway giả lập; chưa thử trên máy, điện thoại
thật: rất mong được góp ý (TL1 bản 0.35, mục 3.3, ghi nhãn **ĐANG PHÁT TRIỂN**).

Điểm mới của 6.12.9: **tự nhập địa chỉ AI Gateway của Tổ chức.** Ứng dụng không còn ô "Chọn Tổ chức" và không tự vào AI
Workspace của AI-TECH Center. Lần đầu mở, nhập địa chỉ do Quản trị viên của Tổ chức cung cấp (`https://<tên miền>` hoặc
`http://<địa chỉ IP>:<cổng>`, cũng hiện trên trang web AI Workspace của Tổ chức) rồi bấm "Kết nối". Địa chỉ được ghi nhớ sau
lần đăng nhập thành công đầu tiên: quét FaceID xong (Tổ chức đã chấp nhận thiết bị qua mã xác nhận Email), hoặc nhập PassCode
khi còn trong thời hạn PassTime (kể cả trên thiết bị mới). Muốn vào Tổ chức khác: bấm "Nhập địa chỉ AI Gateway khác".

Điểm mới của 6.12.8: **một ứng dụng cho cả Doanh nghiệp và Giáo dục.** Không có ứng dụng riêng cho Bản Giáo dục: khi đăng nhập
vào AI Gateway của Tổ chức đã bật [Bản Giáo dục](Ban-Giao-duc) (hiện là Khoa CNTT, VLSC), thanh bên trái có thêm mục **Lớp Học phần**;
Tổ chức khác thấy giao diện như trước (ứng dụng riêng iThunder AI Workspace EDU có từ 13/12/2026 đã dừng phát triển; từ 6.12.16
lại chỉ còn một ứng dụng, xem [Bản Giáo dục](Ban-Giao-duc)). Ngoài ra: sửa lỗi trang trắng khi mở lại trang có đường dẫn nhiều cấp (một Lớp Học phần,
Lưu trữ nhóm); ứng dụng Windows mở liên kết ngoài (trong câu trả lời AI, DevOps Lab, trang tải ứng dụng) bằng trình duyệt mặc
định, trước đây bấm không có tác dụng ([Câu hỏi thường gặp](Cau-hoi-thuong-gap)).

Đã cài bản trước (từ 6.11.16): cài đè lên, không cần gỡ; nếu đã đăng nhập thành công, ứng dụng vẫn nhớ AI Gateway của Tổ chức. Hướng dẫn đầy đủ: tệp
**Linux** (Ubuntu, Debian)
1. Tải và giải nén tệp ZIP Linux; kiểm tra bằng `sha256sum -c SHA256SUMS.txt`.
2. Cài: `sudo apt install ./iThunder-AI-Workspace-6.12.21-Linux-amd64.deb`, rồi mở "iThunder AI Workspace" trong danh sách ứng
   dụng. Bản Linux khác: cho phép chạy tệp `.AppImage` (`chmod +x`) rồi mở; nếu báo thiếu FUSE, cài `libfuse2`.

`HUONG_DAN_CAI_DAT.txt` trong gói và tài liệu TL1, mục 2.8.

Ứng dụng Windows, Linux và Android không có danh sách Tổ chức sẵn: mỗi người dùng nhập địa chỉ AI Gateway do Quản trị viên của Tổ
chức mình cung cấp ([Câu hỏi thường gặp](Cau-hoi-thuong-gap)).

## Tài liệu
- [Hướng dẫn sử dụng AI Workspace (TL1)](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs), bản mới nhất 0.47 (lý do khi không xóa, không tải tệp lên được, mục 5.4; chức năng đã chạy tại cả 9 Tổ chức: thiết bị tin cậy, Metadata, OCR; đăng ký cài đặt trên iPhone, iPad, máy Mac, mục 2.4; tải lên trên điện thoại, mục 3.4; OCR ảnh và PDF quét cho cả Bản Doanh nghiệp và Bản Giáo dục, mục 5.2 và Phụ lục C; một ứng dụng cho mọi AI Platform, mục 2.8, 3.1 và Phụ lục C; thiết bị tin cậy cho điện thoại, mục 2.5, có ảnh màn hình; giao diện gọn cho điện thoại, mục 3.4; Metadata của tệp, mục 5.8; gói tải về 6.12.21 kèm bản 0.41)
- [Cài đặt và Vận hành AI Platform (TL2)](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs), dành cho đội kỹ thuật, bản mới nhất 0.42 (cập nhật AI Platform tại cả 9 Tổ chức ngày 25/12/2026, mục 9.4; quyền thư mục Kho Cá nhân qua SSHFS, mục 7.5; cài và vận hành OCR ảnh, PDF quét, mục 7.9, đã chạy ở cả hai bản; gói triển khai AI Platform ngày 22/12/2026 và kết quả tại cả 9 Tổ chức, một máy chủ chạy nhiều AI Platform, mục 9.4; thiết bị tin cậy, mục 6.4; Metadata cho Kho Dữ liệu, mục 7.8, đã chạy ở cả hai bản; giao diện AI Workspace 6.12.11 và cách đóng gói, mục 4.6; gói triển khai 6.12.9 dùng chung cho mọi Tổ chức, mục 9.4; mở lại bản Web bằng WEB_APP_ACCESS, mục 4.3; build thử iOS, iPadOS, macOS và ứng dụng Linux trên GitHub Actions, mục 4.6)
- [Hướng dẫn Bản Giáo dục (TL3)](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs), dành cho trường, khoa quan tâm Bản Giáo dục, bản mới nhất 0.23 (cập nhật tại Khoa CNTT, VLSC ngày 22/12 và 24/12/2026, mục 5.1; nhập danh mục đào tạo từ tệp Excel, mục 5.2; tài liệu scan, mục 1.4; một ứng dụng cho mọi AI Platform, mục 1.4, 5.1; Lớp Học phần và đăng nhập trên điện thoại, mục 1.4; Trợ lý AI lập trình, chương 6, Khoa CNTT đã bật; tải về từ kho); đang dùng thử tại Khoa CNTT, xem [Bản Giáo dục](Ban-Giao-duc)
- [Câu hỏi thường gặp](Cau-hoi-thuong-gap)

## Góp ý, báo lỗi, đặt hàng phát triển
AI Workspace đang ở giai đoạn **dùng thử**. Mọi phản hồi của người dùng và Tổ chức đều được ghi nhận:
- [Góp ý và báo lỗi](Gop-y-va-bao-loi)
- [Đặt hàng phát triển và tích hợp](Dat-hang-phat-trien-va-tich-hop)
- Email: **ai-tech.center@vlu.edu.vn**, Trung tâm AI-TECH, Trường Đại học Văn Lang
