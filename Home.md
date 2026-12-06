# iThunder AI Workspace

AI Workspace là giao diện người dùng của **iThunder AI OS**, nền tảng AI dùng chung chạy trên hạ tầng của Tổ chức
(On-Premise), do Trung tâm AI-TECH, Trường Đại học Văn Lang phát triển. Dùng được qua trình duyệt web, ứng dụng Windows 11
và ứng dụng Android (bản dùng thử).

## Tải về
Bản dùng thử mới nhất: **6.12.6**, tại [trang phát hành](https://github.com/hoangleminhvlu/ai-workspace/releases/latest).

| Thiết bị | Tệp tải về | Gồm |
|---|---|---|
| Máy tính Windows 11 (64-bit) | `iThunder-AI-Workspace-6.12.6-Windows.zip` | Bộ cài `.exe`, tài liệu Hướng dẫn sử dụng (TL1) bản 0.27, hướng dẫn cài đặt, mã kiểm tra |
| Điện thoại, máy tính bảng Android 7.0 trở lên | `iThunder-AI-Workspace-6.12.6-Android.zip` | Tệp cài đặt `.apk`, TL1 bản 0.27, hướng dẫn cài đặt, mã kiểm tra |
| iPhone, iPad | Chưa có | Dùng AI Workspace qua trình duyệt web |

Đã thử bản 6.12.6 (06/12/2026):
- **Windows 11**: bộ cài chạy được, cài đè bản cũ, giữ nguyên Tổ chức đã chọn và các tùy chọn, cập nhật lối tắt Start Menu và
  Desktop; ứng dụng kết nối AI Gateway, chọn chế độ Tự động và nhận câu trả lời (dữ liệu giả lập), nút Cỡ chữ; lựa chọn được giữ
  sau khi mở lại ứng dụng.
- **Android**: APK cài đè bản 6.11.30 trên máy ảo Android 16; kết nối AI Gateway, chọn chế độ Tự động và nhận câu trả lời (dữ
  liệu giả lập), lựa chọn được giữ sau khi mở lại ứng dụng. Đang thử thêm trên điện thoại thật.
- Chưa thử với tài khoản thật: đăng nhập PassCode + FaceID, gọi thoại và video. Gặp lỗi, xin báo theo [Góp ý và báo lỗi](Gop-y-va-bao-loi).

- **Trình duyệt web**: mở địa chỉ AI Workspace do Quản trị viên của Tổ chức cung cấp. Khi Tổ chức đã cập nhật bản Web mới, trước
  trang Đăng nhập có thông báo "Nên dùng ứng dụng AI Workspace" dẫn tới trang phát hành này; bấm "Tiếp tục bằng Web App" để đăng
  nhập trên trình duyệt như bình thường ([Câu hỏi thường gặp](Cau-hoi-thuong-gap)).

**Nên dùng ứng dụng khi xác thực FaceID.** Bản Web luôn kiểm tra người thật (quay mặt, nhắm mắt theo hướng dẫn). Ứng dụng Windows,
Android chỉ cần nhìn thẳng vào camera; mỗi thiết bị có khóa riêng và được xác nhận một lần qua Email (từ bản 6.11.23, khi AI
Gateway của Tổ chức đã cập nhật).

### Cài đặt nhanh
**Windows 11**
1. Tải và giải nén tệp ZIP Windows, mở tệp `.exe`.
2. Nếu Windows hiện "Windows protected your PC": bấm "More info", rồi "Run anyway" (bộ cài bản dùng thử chưa ký số).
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

Đã cài bản trước (từ 6.11.16): cài đè lên, không cần gỡ; Tổ chức đã chọn được giữ nguyên. Hướng dẫn đầy đủ: tệp
`HUONG_DAN_CAI_DAT.txt` trong gói và tài liệu TL1, mục 2.8.

Ứng dụng Windows và Android mở sẵn AI Workspace của AI-TECH Center; người dùng Tổ chức khác chọn Tổ chức của mình trên màn hình
đăng nhập ([Câu hỏi thường gặp](Cau-hoi-thuong-gap)).

## Tài liệu
- [Hướng dẫn sử dụng AI Workspace (TL1)](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs), bản mới nhất 0.28 (gói tải về 6.12.6 kèm bản 0.27; bản 0.28 thêm kết quả thử ứng dụng ở mục 2.8)
- [Cài đặt và Vận hành AI Platform (TL2)](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs), dành cho đội kỹ thuật, bản mới nhất 0.28
- [Hướng dẫn Bản Giáo dục (TL3)](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs), dành cho trường, khoa quan tâm Bản Giáo dục, bản mới nhất 0.2 (tải về từ kho; xem [Bản Giáo dục](Ban-Giao-duc))
- [Câu hỏi thường gặp](Cau-hoi-thuong-gap)

## Góp ý, báo lỗi, đặt hàng phát triển
AI Workspace đang ở giai đoạn **dùng thử**. Mọi phản hồi của người dùng và Tổ chức đều được ghi nhận:
- [Góp ý và báo lỗi](Gop-y-va-bao-loi)
- [Đặt hàng phát triển và tích hợp](Dat-hang-phat-trien-va-tich-hop)
- Email: **ai-tech.center@vlu.edu.vn**, Trung tâm AI-TECH, Trường Đại học Văn Lang
