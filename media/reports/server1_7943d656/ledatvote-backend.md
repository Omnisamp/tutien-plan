# Kênh Báo Cáo Plugin: LeDatVote-Backend (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatvote-backend`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatVote-Backend-1.2.0.jar`
- **Nhóm chức năng**: Hệ thống Vote và Sự kiện Vote Party liên server (Backend)
- **Trạng thái**: Đang bật và cấu hình cho máy chủ tutien (mode: BACKEND, config-version: 11); chưa đọc được metadata descriptor từ file JAR do lỗi giải nén header.

## 1. Vai Trò & Tóm Tắt
LeDatVote-Backend (phiên bản 1.2.0, file JAR kích thước 5,055,863 bytes) là plugin xử lý nhận thưởng vote và sự kiện Vote Party phía máy chủ con (chế độ BACKEND, định danh id: tutien) trên Purpur 1.21.11, kết nối với cơ sở dữ liệu MySQL dùng chung (s49_vote) để đồng bộ hàng đợi phát quà, mã giftcode vote và sự kiện gõ từ khóa GG/GGWP toàn mạng.

## 2. Dùng Cho Việc Gì Trong Gameplay
Plugin đóng vai trò cầu nối phía backend trên máy chủ Tu Tiên (tutien) để nhận và trả thưởng cho người chơi sau khi họ bình chọn (vote) cho cụm máy chủ. Người chơi có thể nhận quà trực tiếp khi online, nhận mã quà vote (tiền tố VOTE, hạn 7 ngày) để bấm sao chép hoặc kích hoạt nhanh qua /code, và tham gia sự kiện Vote Party toàn mạng bằng cách gõ từ khóa GG hoặc GGWP trên chat để nhận ngẫu nhiên Xu, tiền tệ, Điểm Vote và XP tại server Tu Tiên.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chế độ máy chủ BACKEND với định danh server.id là tutien (config-version: 11 ở cả config.yml và messages.yml).
- Kết nối MySQL tập trung (database s49_vote tại host 11.11.11.20 cổng 3306, tắt SSL use-ssl: false, mức cô lập TRANSACTION_READ_COMMITTED) sử dụng 4 luồng bất đồng bộ (async.database-threads: 4) và HikariCP pool (minimum-idle: 3, maximum-pool-size: 5, connection-timeout-ms: 3000, validation-timeout-ms: 1000, idle-timeout-ms: 600000, max-lifetime-ms: 1700000, keepalive-time-ms: 120000, leak-detection-threshold-ms: 10000, tối ưu JDBC cachePrepStmts và rewriteBatchedStatements).
- Hệ thống mã quà vote (gift-code): tiền tố VOTE, thời hạn sử dụng 168 giờ (7 ngày), thông báo qua MiniMessage hỗ trợ bấm để sao chép mã và bấm [Dùng] để chạy /code {code}, kèm các trạng thái hết hạn, không có mã hoặc chưa lấy được mã.
- Hàng đợi nhận quà vote (claim và backend): quét mỗi 100 ticks (5 giây) tối đa 20 lượt mỗi lần, tự động xử lý khi người chơi vào server (process-on-join: true), chỉ xử lý và chạy lệnh khi người chơi đang online, độ trễ 1 tick giữa các lệnh, tính là thất bại nếu lệnh trả về false (fail-claim-when-command-returns-false: true), thử lại tối đa 3 lần (max-attempts: 3) sau mỗi 300 giây (5 phút).
- Sự kiện Vote Party (gg-event): bật (enabled: true), quét sự kiện mỗi 40 ticks (2 giây), công bố người thắng (broadcast-winner: true), từ khóa hợp lệ trên chat gồm GG và GGWP, hiển thị Title, Subtitle, BossBar đếm ngược theo giây, thông báo bắt đầu và tổng kết số người gửi GG hợp lệ toàn mạng kèm tiến độ mốc vote kế tiếp.
- Quà nội bộ tại máy chủ Tu Tiên khi tham gia Vote Party: cộng 5 XP (local-gift-xp: 5) cùng thông báo đã gửi lệnh phát quà.
- Trong thư mục plugins/LeDatVote-Backend còn có thư mục backups cùng 2 file không phải văn bản (.pre-db-20261020-075112 và .uuid) phản ánh quá trình chuyển đổi dữ liệu sang database.

## 4. Lệnh & Quyền Chính
- Không trích xuất được plugin.yml hoặc paper-plugin.yml từ file LeDatVote-Backend-1.2.0.jar (kích thước 5,055,863 bytes) do lỗi đọc descriptor (unpack requires a buffer of 32 bytes, permissions_count: 0), nên chưa xác minh được danh sách lệnh và permission node nội bộ của plugin.
- Lệnh được tham chiếu trong messages.yml: /code {code} (gắn vào nút bấm [Dùng] để kích hoạt mã quà vote).
- Lệnh được cấu hình trong config.yml: points give {player} {xu} (lệnh dự phòng phát Xu trong gg-event) và eco give {player} 5000 (lệnh phát tiền trong phần thưởng money_5k).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có cấu hình vật phẩm tùy chỉnh, rương quà (crate), menu GUI, thế giới, quái vật hay shop trong dữ liệu của LeDatVote-Backend. Toàn bộ phần thưởng được định nghĩa qua trọng số trong gg-event.rewards và gg-event.default-rewards (tổng trọng số bằng 100):
- Phần thưởng xu_1: enabled true, trọng số 35 (tỷ lệ 35%), nhãn hiển thị +1 Xu, giá trị xu: 1.
- Phần thưởng xu_2: enabled true, trọng số 20 (tỷ lệ 20%), nhãn hiển thị +2 Xu, giá trị xu: 2.
- Phần thưởng xu_3: enabled true, trọng số 10 (tỷ lệ 10%), nhãn hiển thị +3 Xu, giá trị xu: 3.
- Phần thưởng money_5k: enabled true, trọng số 20 (tỷ lệ 20%), nhãn hiển thị +5,000$, chạy lệnh eco give {player} 5000.
- Phần thưởng vote_credit_1: enabled true, trọng số 15 (tỷ lệ 15%), nhãn hiển thị +1 Điểm Vote, giá trị credits: 1.
- Thưởng XP nội bộ khi tham gia Vote Party (local-gift-xp): 5 XP tại máy chủ tutien.
- Từ khóa Vote Party hợp lệ (gg-event.keywords): GG, GGWP.
- Mã quà vote (gift-code): tiền tố VOTE, thời hạn 168 giờ (7 ngày).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Cơ sở dữ liệu MySQL dùng chung (s49_vote): đồng bộ dữ liệu vote, claim, gift-code và tiến trình Vote Party toàn mạng giữa hệ thống trung tâm (Proxy hoặc Web/Vote listener) với máy chủ backend tutien.
- PlayerPoints (đã cài đặt trên server1_7943d656): tích hợp qua gg-event.xu-fallback-command (points give {player} {xu}) khi phát thưởng Xu từ sự kiện GG.
- Essentials hoặc plugin kinh tế tương thích lệnh /eco (Essentials đã cài đặt trên server1_7943d656): tích hợp qua lệnh eco give {player} 5000 ở phần thưởng money_5k.
- TurtleGiftCode hoặc hệ thống lệnh /code (TurtleGiftCode đã cài đặt trên server1_7943d656): giao diện nhận mã quà vote trong messages.yml gắn sự kiện click chạy lệnh /code {code} cho các mã mang tiền tố VOTE.
- Hệ thống Điểm Vote và XP nội bộ: sử dụng khóa cấu hình credits: 1 và local-gift-xp: 5 trong gg-event để cộng điểm vote và XP tại máy chủ Tu Tiên.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không đọc được plugin.yml hoặc paper-plugin.yml từ LeDatVote-Backend-1.2.0.jar (lỗi unpack requires a buffer of 32 bytes): cần kiểm tra lại file JAR trên server để xác minh danh sách lệnh, quyền, thư viện phụ thuộc và tính tương thích Folia/Purpur 1.21.11.
- Kết nối MySQL (11.11.11.20:3306, database s49_vote) đang đặt use-ssl: false: mật khẩu đã được ẩn trong snapshot, nhưng vẫn cần đảm bảo kết nối chỉ đi qua mạng nội bộ được bảo vệ bằng tường lửa và giới hạn IP truy cập DB.
- Tần suất truy vấn MySQL dày: gg-event quét mỗi 40 ticks (2 giây) và claim quét mỗi 100 ticks (5 giây) với pool tối đa 5 kết nối trên mỗi backend. Nếu nhiều server backend cùng trỏ về s49_vote, cần theo dõi tải CPU/IOPS của MySQL và độ trễ kết nối (connection-timeout-ms: 3000, leak-detection-threshold-ms: 10000).
- Rủi ro sót hoặc kẹt phát thưởng khi lệnh trả về false: fail-claim-when-command-returns-false đang bật true và giới hạn max-attempts là 3 (thử lại sau 300 giây). Nếu plugin đích (như Essentials hoặc PlayerPoints) trả về false dù đã thực thi hoặc gặp lỗi tạm thời, claim có thể bị đánh dấu thất bại sau 3 lần thử.
- Rủi ro phụ thuộc cấu hình không đồng nhất ở phần thưởng: các mục xu_1, xu_2, xu_3 có xu-fallback-command (points give {player} {xu}), nhưng mục vote_credit_1 chỉ khai báo credits: 1 mà không có lệnh dự phòng tương ứng trong config.yml nên phụ thuộc hoàn toàn vào cơ chế ghi DB nội bộ của plugin.
- Chuỗi thông báo trong messages.yml là tiếng Việt 100% và có chứa một số ký tự trang trí/emoji ở giao diện BossBar, Title và Broadcast; nếu cần tái sử dụng cho hệ thống đa ngôn ngữ hoặc tiêu chuẩn sạch ký tự trang trí, cần rà soát và thay thế lại messages.yml.
