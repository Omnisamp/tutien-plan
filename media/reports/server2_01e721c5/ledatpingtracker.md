# Kênh Báo Cáo Plugin: LeDatPingTracker (server2_01e721c5)

- **Mã kênh (Unit ID)**: `ledatpingtracker`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatPingTracker-0.5.0.jar`
- **Nhóm chức năng**: Giám sát mạng, đo độ trễ (Ping/RTT) và chẩn đoán hiệu năng máy chủ
- **Trạng thái**: Đang hoạt động thực tế và ghi nhận dữ liệu liên tục từ ngày 2026-11-12 đến 2026-12-07 (giai đoạn 2026-11-09 đến 2026-11-11 có báo cáo nhưng ở trạng thái NO_DATA).

## 1. Vai Trò & Tóm Tắt
LeDatPingTracker (phiên bản 0.5.0) là plugin giám sát mạng, đo độ trễ kết nối (Ping/RTT) kết hợp chẩn đoán hiệu năng máy chủ (TPS, MSPT, CPU, GC và quét plugin gây nghẽn luồng). Plugin không tạo tính năng gameplay trực tiếp cho người chơi mà phục vụ vận hành hệ thống và hỗ trợ đội ngũ quản trị điều tra nguyên nhân lag trên máy chủ TuTien Skyblock.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong môi trường Skyblock TuTien có lượng người chơi online đồng thời cao (ghi nhận tối đa 119 đến 120 người chơi trong các ngày cao điểm như 2026-11-24 và 2026-12-07), hoạt động cày cuốc đảo, boss, dungeon hay chiến đấu rất dễ phát sinh giật lag. Plugin đóng vai trò phân tách rõ ràng giữa lỗi đường truyền phía người chơi (theo nhà mạng VNPT, Viettel, FPT, MobiFone hoặc IP nước ngoài, độ biến thiên jitter cao) với lỗi hiệu năng máy chủ (sụt TPS, tăng MSPT, đứng tick hoặc nghẽn Garbage Collection), giúp ban quản trị xử lý đúng nguyên nhân thay vì phán đoán cảm tính.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Định danh cụm và máy chủ: server.id là minerua-skytutien, server.cluster-id là minerua, datacenter.id là singapore-primary (tên hiển thị Singapore Primary, tọa độ 1.3521, 103.8198).
- Lấy mẫu thích ứng (Adaptive Sampling): Quét mỗi 5 tick (4 lần/giây), giới hạn 128 route mỗi chu kỳ, hàng đợi ingest dung lượng 32768 (rút tối đa 4096 mẫu mỗi 100 ms), bộ đệm vòng 900 giây (15 phút). Chu kỳ đo là 5 giây khi bình thường, tự tăng lên 2 giây khi ping đạt từ 150 ms hoặc jitter đạt từ 50 ms, lên 1 giây khi ping đạt từ 220 ms, giữ trạng thái phục hồi 120 giây.
- Đo RTT thụ động và chỉ số máy chủ: Bật keepalive-rtt-enabled (chỉ quan sát gói KeepAlive vanilla, không tự gửi gói mới, tuổi RTT tối đa 30 giây). Đo chỉ số máy chủ mỗi 5 giây, cảnh báo trễ lịch (scheduler-drift-warning-ms) từ 75 ms. Bật tích hợp Spark Developer API (prefer-metrics: true, kiểm tra lại mỗi 30 giây, tự dự phòng sang Paper/JVM nếu lỗi 3 lần).
- Phát hiện sự cố và chụp stack: Kích hoạt incident khi ping trung bình server đạt từ 200 ms, kéo dài tối thiểu 60 giây, có tối thiểu 5 người chơi online, tối thiểu 3 mẫu/người chơi, thời gian xác nhận phục hồi 120 giây. Bật stack-sampler (chạy 20 giây, 5 mẫu/giây, độ sâu tối đa 64, hồi chiêu 10 phút), bật class-index và incident-raw-capture (lưu trước sự cố 180 giây cho tối đa 100 người chơi có ping từ 150 ms trở lên, tối đa 240 mẫu/người).
- Lưu trữ SQLite và dọn dữ liệu: Dùng SQLite (data.db, synchronous NORMAL, busy-timeout 5000 ms, checkpoint mỗi 5 phút), gộp dữ liệu người chơi theo block 10 phút, hàng đợi ghi 20000, batch 500, flush mỗi 250 ms. Giữ dữ liệu chi tiết 3 ngày trong database, tối đa 150000 dòng/bảng, bắt buộc có file summary cục bộ trước khi xóa (require-summary-before-delete: true). Phần cấu hình MySQL đang để mặc định và không sử dụng.
- Định vị GeoIP/ASN: Bật tra cứu từ giai đoạn pre-login, cache 24 giờ (tối đa 50000 mục, cache âm 15 phút), dùng 2 luồng tra cứu riêng. Ưu tiên nguồn MAXMIND_LOCAL với hai tệp geo/GeoLite2-City.mmdb và geo/GeoLite2-ASN.mmdb, tắt ipinfo. Làm tròn tọa độ 2 chữ số thập phân, cho phép hiển thị vị trí mức REGION trên webhook.
- Báo cáo tự động hằng ngày: Xuất định dạng MARKDOWN và JSON vào thư mục summary lúc 00:10 theo múi giờ Asia/Bangkok, tự chạy bù 3 ngày gần nhất khi khởi động lại, giữ tối đa 25 mục top mỗi bảng, không tự xóa file summary (file-retention-days: 0).
- Discord Webhook: Đang bật gửi thông báo dưới tên Ping Tracker, cooldown 15 phút, tự gửi tin phục hồi và báo cáo hằng ngày kèm tệp đính kèm (giới hạn 7500000 bytes, thử lại tối đa 3 lần).
- Tài nguyên nội bộ: 3 luồng worker, hàng đợi worker 4096, giới hạn 10 mục hiển thị trên lệnh danh sách, giữ trạng thái offline 20 phút, tắt debug.

## 4. Lệnh & Quyền Chính
- /pingtracker gui: Mở giao diện rương giám sát trực quan 54 ô.
- /pingtracker status: Xem tổng quan ping đại diện, trung vị, p95, TPS, MSPT, CPU, RAM, sự cố và kích thước các hàng đợi nội bộ.
- /pingtracker spark: Xem chi tiết TPS (5s, 10s, 1m, 5m, 15m), MSPT 10s, CPU, thông tin GC và plugin gây tải trong 90 giây gần nhất từ Spark.
- /pingtracker lag [giây]: Quét trực tiếp stack luồng Tick, Netty, Async trong khoảng từ 2 đến 20 giây để xác định plugin gây nghẽn.
- /pingtracker player <tên> [giờ]: Xem ping hiện tại, API ping, KeepAlive RTT, thống kê 15 phút (trung bình, trung vị, p95, p99, đỉnh, jitter) và lịch sử theo khoảng giờ.
- /pingtracker geo <tên>: Xem vị trí gần đúng theo GeoIP, nhà mạng (ASN/Organization), loại mạng và khoảng cách đến datacenter Singapore Primary.
- /pingtracker top [giờ]: Bảng xếp hạng người chơi có ping cao.
- /pingtracker server [giờ]: Thống kê các khung giờ cao điểm ping, TPS, MSPT và CPU.
- /pingtracker incidents [trang]: Xem danh sách các sự cố mạng hoặc nghẽn tick đã ghi nhận.
- /pingtracker incident <uuid>: Xem chi tiết sự cố và danh sách plugin nghi vấn chiếm dụng stack.
- /pingtracker causes [giờ]: Thống kê nguyên nhân gốc của các sự cố (như SERVER_TICK_STALL, GC_PAUSE).
- /pingtracker doctor: Chẩn đoán sức khỏe nội bộ của plugin.
- /pingtracker webhook test: Gửi thông báo kiểm tra lên Discord Webhook.
- /pingtracker export <json|yaml|markdown> [giờ]: Xuất báo cáo lịch sử theo định dạng chọn lọc (tối đa 30 ngày tương đương 720 giờ).
- /pingtracker reload: Tải lại file config.yml và messages.yml.
- Lưu ý về quyền (permissions): Tệp LeDatPingTracker-0.5.0.jar bị lỗi đọc descriptor trong quá trình trích xuất (lỗi unpack requires a buffer of 32 bytes), nên không lấy được danh sách permission node và tên lệnh gốc khai báo trong plugin.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm gameplay, rương (crates), shop, quái vật hay thế giới riêng vì đây là plugin kỹ thuật thuần về giám sát mạng và hiệu năng.
- Menu GUI duy nhất: Giao diện rương 54 ô (tự làm mới mỗi 5 giây) cấu hình trong mục gui của config.yml, nền lấp đầy bằng GRAY_STAINED_GLASS_PANE.
- Ô số 4 (BEACON - Thông Tin Cụm Máy Chủ): Hiển thị trạng thái chung, tên máy chủ, datacenter, ping đại diện, trung vị/p95, số người online và số người đang lag, trạng thái sự cố, TPS 1m/5s, MSPT trung bình/p95/đỉnh, CPU/RAM, nguồn đo (SPARK) kèm độ phủ và plugin gây tải hàng đầu (action: NONE).
- Ô số 48 (CLOCK - Làm Mới Dữ Liệu): Cập nhật ngay lập tức số liệu thống kê trong GUI (action: REFRESH).
- Ô số 50 (BARRIER - Đóng Bảng Điều Khiển): Đóng menu giám sát (action: CLOSE).
- 28 ô danh sách người chơi (các ô 10-16, 19-25, 28-34, 37-43 - PLAYER_HEAD): Hiển thị thứ hạng, tên người chơi, ping hiện tại, chế độ đo, khu vực/ISP và thống kê 15 phút (trung bình, p95, jitter). Khi người quản trị bấm vào đầu người chơi sẽ in tóm tắt lịch sử kết nối của người đó ra khung chat.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Tích hợp trực tiếp với plugin spark (đã xác nhận có thư mục plugins/spark trên máy chủ) thông qua Spark Developer API để thu thập TPS, MSPT, CPU, GC và plugin hotspot, đạt tỷ lệ phủ dữ liệu 99.9% đến 100.0% trong các báo cáo ngày.
- Tích hợp cơ chế mạng gốc của Purpur/Paper (Player Ping API và quan sát gói tin KeepAlive vanilla).
- Sử dụng cơ sở dữ liệu địa lý ngoại tuyến MaxMind GeoLite2 (City và ASN) và đẩy cảnh báo ra ngoài qua Discord Webhook.
- Không phát hiện cấu hình của plugin khác (như LuckPerms, SuperiorSkyblock2, TuTien, DeluxeMenus hay PlaceholderAPI) gọi hoặc phụ thuộc ngược lại vào LeDatPingTracker.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Báo cáo thực tế cảnh báo mức CRITICAL liên tục do lỗi đứng tick và GC Pause trên máy chủ: Dữ liệu trong thư mục summary cho thấy server thường xuyên rơi vào trạng thái CRITICAL (điểm 17/20 hoặc 18/20). Ngày 2026-11-18 ghi nhận 9 sự cố SERVER_TICK_STALL với TPS thấp nhất 10.46, MSPT đỉnh 12631.80 ms và scheduler drift 1502 ms. Ngày 2026-11-24 có 120 người chơi tối đa, TPS tụt xuống 9.79, tổng GC pause 69324 ms, scheduler drift 3205 ms. Từ 2026-11-26 đến 2026-12-04 liên tiếp có sự cố GC_PAUSE và SERVER_TICK_STALL, đỉnh điểm ngày 2026-12-02 ghi nhận TPS thấp nhất 6.51 và MSPT đỉnh 33006.65 ms. Ngày gần nhất 2026-12-07 vẫn còn MSPT đỉnh 3713.67 ms và TPS thấp nhất 15.58 dù không chạm ngưỡng sự cố ping toàn cụm.
- Rủi ro lộ thông tin nhạy cảm: Tệp config.yml đang lưu URL Discord Webhook kèm token xác thực dưới dạng văn bản thuần (đã ẩn trong báo cáo này). Thư mục plugin còn chứa 1 tệp .key và cơ sở dữ liệu SQLite (data.db, WAL, SHM) làm tổng dung lượng thư mục lên tới khoảng 192.7 MB. Cần che hoặc loại bỏ các tệp nhạy cảm này khi đóng gói sao lưu hoặc chia sẻ cấu hình.
- Lỗi trích xuất mô tả JAR: File LeDatPingTracker-0.5.0.jar báo lỗi unpack requires a buffer of 32 bytes khi đọc jar_descriptor, do đó không xác minh được plugin.yml/paper-plugin.yml, danh sách permission node và khai báo tương thích Folia/Purpur trực tiếp từ file JAR.
- Vấn đề bản địa hóa và đồng bộ thương hiệu: Tên plugin LeDatPingTracker, định danh server.id là minerua-skytutien (cluster-id là minerua), toàn bộ messages.yml, giao diện GUI trong config.yml và các file summary đang sử dụng tiếng Việt kèm nhiều ký tự trang trí Unicode. Nếu chuẩn hóa sang hệ sinh thái quốc tế hoặc thương hiệu mới, cần tách cấu hình ngôn ngữ sạch sẽ và viết lại mã định danh cụm.
- Giới hạn giao diện và cấu hình theo thế giới: Hệ thống giao diện hiện tại chỉ hỗ trợ Chest GUI 54 ô và tin nhắn chat MiniMessage, chưa có tùy chọn Dialog UI gốc của phiên bản 1.21.6+ và chưa có phân tách theo từng thế giới (world) trong Skyblock.
