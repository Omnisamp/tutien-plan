# Kênh Báo Cáo Plugin: AntiSpam (server2_01e721c5)

- **Mã kênh (Unit ID)**: `antispam`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Chat Moderation & Anti-Spam
- **Trạng thái**: plugin_dir_only - Chỉ tồn tại thư mục cấu hình (5 tệp .yml và 1 tệp .db, tổng 39.057 byte), không có tệp .jar trong snapshot và cấu hình hầu như đang giữ nguyên mặc định của nhà phát triển.

## 1. Vai Trò & Tóm Tắt
Plugin kiểm duyệt và bảo vệ kênh chat (AntiSpam 3.2.0 của tác giả Kijler) cho server Purpur 1.21.11, gồm chống spam tin nhắn, chặn lặp ký tự, lọc từ cấm, báo cáo chat qua giao diện sách và xử phạt tự động theo thang bậc. Trong snapshot chỉ có thư mục cấu hình và cơ sở dữ liệu (.db), không có tệp .jar.

## 2. Dùng Cho Việc Gì Trong Gameplay
Bảo vệ kênh chat cộng đồng trong server TuTien Skyblock khỏi tình trạng spam tin nhắn rao bán, kéo dài ký tự gây rối mắt và ngôn từ thô tục. Đồng thời cung cấp cơ chế để người chơi báo cáo người vi phạm và giúp đội ngũ quản lý xem lại 5 tin nhắn gần nhất cùng lịch sử xử phạt qua ID hoặc giao diện sách.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chống lặp tin nhắn (block-repeated-messages: true): chặn gửi tin nhắn giống nhau với thời gian chờ repeat-message-delay là 60 giây và ngưỡng độ tương đồng similarity-percentage là 80.0 phần trăm.
- Thời gian hồi chat toàn cục (delay: 3): yêu cầu người chơi chờ tối thiểu 3 giây giữa các tin nhắn chat.
- Chống lặp ký tự (block-repeated-characters: true): giới hạn tối đa max-repeating-characters là 5 ký tự giống nhau liên tiếp.
- Lọc từ cấm (BlockedWords.yml): hiện chỉ khai báo 2 từ mẫu mặc định là badword1 và badword2, chưa có danh sách từ cấm thực tế.
- Hệ thống báo cáo chat (report-feature.enabled: true): lưu tối đa 5 tin nhắn gần nhất (report-messages-count: 5) của người bị báo cáo để staff xem xét.
- Xử phạt tự động theo thang bậc (punishments): bật cả 3 nhóm blocked-word (ngưỡng 3 lần), spam (ngưỡng 5 lần) và flood (ngưỡng 5 lần); cả 3 nhóm đều bật ladder-enabled với 4 bậc tăng nặng (bậc 1 tempmute 30m, bậc 2 tempmute 2h, bậc 3 tempmute 10d, bậc 4 ban vĩnh viễn).
- Thông báo staff và Discord Webhook: bật thông báo cho staff trong game (punishment-notifications.enabled: true, người phát hành AntiSpam); discord-webhook hiện đang tắt (enabled: false) với URL mẫu.
- Lưu trữ và ngôn ngữ: sử dụng SQLITE (tệp .db cục bộ, MySQL đang để thông số mặc định và chưa kích hoạt); ngôn ngữ đang chọn là EN (Locale_EN.yml), trong thư mục languages có thêm Locale_CZ.yml và Locale_DE.yml; server-name vẫn để mặc định là Lobby.

## 4. Lệnh & Quyền Chính
- /antispam reload - Tải lại cấu hình và tệp ngôn ngữ của plugin (chưa có node quyền cụ thể trong yml do thiếu plugin.yml).
- /antispam check <ID> - Tra cứu chi tiết án phạt theo ID gồm ID, tên người chơi, nhóm vi phạm và nội dung tin nhắn.
- /chatreport <player> - Người chơi báo cáo hành vi chat không phù hợp của người chơi khác (có kiểm tra tự báo cáo, miễn nhiễm và cooldown).
- /chatreportlogs - Nhân viên quản lý xem danh sách báo cáo chat gần đây và mở giao diện sách để kiểm tra hoặc đóng báo cáo.
- antispam.punishnotify - Quyền nhận thông báo trực tiếp trong game khi hệ thống xử phạt tự động một người chơi vi phạm.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, shop, quái vật hay thế giới nào được cấu hình trong plugin này.
- Giao diện người dùng duy nhất là giao diện sách báo cáo chat (Report #%id%, tác giả AntiSpam System) được mở từ /chatreportlogs gồm 2 trang: Trang 1 hiển thị Server, người bị báo cáo, người báo cáo, ngày giờ và nút [CLOSE REPORT] để xóa báo cáo; Trang 2 (Recent messages) liệt kê các tin nhắn gần nhất.
- Thông số tỷ lệ và ngưỡng cụ thể: similarity-percentage 80.0 phần trăm, repeat-message-delay 60 giây, delay 3 giây, max-repeating-characters 5 ký tự, report-messages-count 5 tin nhắn, ngưỡng blocked-word 3 lần, ngưỡng spam 5 lần, ngưỡng flood 5 lần.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Phụ thuộc plugin quản lý xử phạt bên ngoài (như LiteBans, EssentialsX hoặc AdvancedBan) để thực thi các lệnh tempmute và ban khi người chơi vượt ngưỡng vi phạm.
- Tích hợp tính năng gửi cảnh báo báo cáo chat sang Discord thông qua Webhook (hiện đang tắt trong config.yml).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu tệp .jar trong snapshot (kind: plugin_dir_only): không thể xác minh plugin có đang thực sự chạy trên Purpur 1.21.11 hay không, cũng như không đọc được plugin.yml để kiểm tra đầy đủ danh sách quyền và tính tương thích.
- Cấu hình chưa được tùy biến cho server TuTien Skyblock: server-name vẫn để là Lobby, BlockedWords.yml chỉ có badword1 và badword2 nên bộ lọc từ cấm gần như không có tác dụng thực tế, ngôn ngữ đang dùng tiếng Anh (Locale_EN.yml) thay vì tiếng Việt.
- Mức phạt bậc 4 là ban vĩnh viễn cho cả 3 nhóm blocked-word, spam và flood: rủi ro khóa nhầm vĩnh viễn người chơi nếu họ rao bán hoặc spam nhẹ nhiều lần trong thời gian dài mà không có cơ chế xóa hoặc giảm bậc vi phạm theo thời gian.
- Lệnh xử phạt tempmute và ban sẽ thất bại nếu server không cài đặt plugin quản lý hình phạt hỗ trợ đúng cú pháp lệnh này.
- Discord Webhook đang tắt (enabled: false) và thông số MySQL vẫn để mặc định, phù hợp cho server đơn lẻ nhưng cần cấu hình lại nếu muốn theo dõi báo cáo từ xa hoặc đồng bộ liên máy chủ.
- Tệp ngôn ngữ đang sử dụng mã màu truyền thống và định dạng khung trong Locale_EN.yml; khi chuyển sang bản Việt hóa hoặc nâng cấp cần chuẩn hóa lại để phù hợp với giao diện server.
