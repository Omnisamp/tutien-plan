# Kênh Báo Cáo Plugin: LeDatPingTracker (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatpingtracker`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatPingTracker-0.5.0.jar`
- **Nhóm chức năng**: Giám sát mạng, độ trễ (Ping/RTT) và hiệu năng máy chủ (Telemetry & Diagnostics)
- **Trạng thái**: Đang hoạt động và thu thập dữ liệu thực tế từ 2026-11-06 đến 2026-12-07 với độ phủ Spark 100%, nhưng tồn tại rủi ro lộ Discord Webhook token dạng văn bản rõ trong config.yml và lỗi đọc metadata từ file JAR.

## 1. Vai Trò & Tóm Tắt
LeDatPingTracker (phiên bản 0.5.0, file JAR dung lượng 3.739.205 bytes, tổng thư mục plugin 102 file khoảng 85,36 MB) là plugin giám sát ping thụ động, định vị GeoIP, theo dõi hiệu năng Spark/JVM và truy vết plugin gây lag được cài đặt trên server tutien (cụm is7mc, datacenter Singapore Primary). Plugin đóng vai trò công cụ kỹ thuật giúp đội ngũ vận hành theo dõi chất lượng mạng và sức khỏe tick của máy chủ theo thời gian thực thông qua Chest GUI, bộ lệnh /pingtracker, báo cáo ngày tự động và cảnh báo Discord Webhook.

## 2. Dùng Cho Việc Gì Trong Gameplay
Plugin vận hành và chẩn đoán hạ tầng mạng (không tác động trực tiếp tới vật phẩm, nhiệm vụ hay cơ chế gameplay Tu Tiên). Công dụng thực tế trên server tutien là theo dõi độ trễ kết nối của người chơi Việt Nam tới máy chủ đặt tại Singapore Primary, phân tách rõ nguyên nhân lag do đường truyền mạng/nhà mạng (RTT, Jitter, GeoIP/ASN) với nguyên nhân lag do máy chủ xử lý chậm (MSPT cao, scheduler drift, GC pause hoặc plugin gây nghẽn luồng Tick/Netty/Async), cung cấp GUI giám sát trực tiếp cho quản trị viên và lưu trữ báo cáo chất lượng kết nối theo từng ngày.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Định danh cụm và Datacenter : server.id là tutien, cluster-id là is7mc, datacenter là singapore-primary (Singapore Primary, tọa độ 1.3521, 103.8198), múi giờ báo cáo Asia/Bangkok.
- Lấy mẫu thích ứng (Adaptive Sampling) : coordinator-period-ticks là 5 (4 lần mỗi giây), giới hạn max-routes-per-cycle là 128 để tránh dồn task EntityScheduler. Chu kỳ lấy mẫu mặc định 5 giây, tăng lên 2 giây khi ping từ 150 ms hoặc jitter từ 50 ms, tăng lên 1 giây khi ping từ 220 ms, giữ trạng thái hồi phục 120 giây, ring-buffer 900 giây (15 phút). Hàng đợi ingest chứa tối đa 32768 mẫu, xả tối đa 4096 mẫu mỗi 100 ms.
- Theo dõi gói tin thụ động : packet-tracking.keepalive-rtt-enabled bật (true), chỉ quan sát packet KeepAlive vanilla hiện có và không tự gửi KeepAlive mới, giới hạn tuổi RTT tối đa 30 giây.
- Thu thập chỉ số máy chủ và Spark : server-metrics.interval-seconds là 5 giây, cảnh báo scheduler drift ở ngưỡng 75 ms. Tích hợp Spark Developer API (prefer-metrics bật, kiểm tra lại mỗi 30 giây, ngưỡng lỗi 3 lần và nghỉ 60 giây rồi tự fallback sang Paper/JVM).
- Phát hiện sự cố (Incidents) : Kích hoạt khi ping trung bình server vượt 200 ms, kéo dài tối thiểu 60 giây, có tối thiểu 5 người chơi online (minimum-online-players: 5), tối thiểu 3 mẫu mỗi người chơi, thời gian xác nhận hồi phục 120 giây.
- Chẩn đoán sâu (Diagnostics) : Bật stack-sampler (chạy 20 giây, 5 mẫu mỗi giây, độ sâu stack tối đa 64, hồi chiêu 10 phút), bật class-index, bật incident-raw-capture (lưu dữ liệu thô 180 giây trước sự cố với ngưỡng ping tối thiểu 150 ms, tối đa 100 người chơi và 240 mẫu mỗi người).
- Lưu trữ và chính sách giữ dữ liệu : Sử dụng SQLITE (file data.db, busy-timeout 5000 ms, synchronous NORMAL, checkpoint mỗi 5 phút), gộp dữ liệu người chơi theo block 10 phút, read path riêng (query-threads: 1), MySQL đang tắt. Chỉ lưu time-series và incident chi tiết trong database 3 ngày (tối đa 150000 dòng mỗi bảng) và yêu cầu phải có summary trước khi xóa.
- GeoIP và quyền riêng tư : Bật tra cứu khi pre-login (lookup-on-pre-login: true), 2 luồng tra cứu riêng, cache 24 giờ tối đa 50000 mục, negative cache 15 phút. Ưu tiên MAXMIND_LOCAL (geo/GeoLite2-City.mmdb và geo/GeoLite2-ASN.mmdb), IPINFO đang tắt. Làm tròn tọa độ 2 chữ số thập phân và chỉ hiển thị mức REGION lên webhook.
- Báo cáo tự động hàng ngày : Xuất vào thư mục summary lúc 00:10 hàng ngày (múi giờ Asia/Bangkok) theo hai định dạng MARKDOWN và JSON kèm file .complete.json chống tạo trùng, giữ file báo cáo vô thời hạn (file-retention-days: 0). Snapshot đang có 32 ngày báo cáo từ 2026-11-06 đến 2026-12-07.
- Discord Webhook : Đang bật (enabled: true), tên hiển thị Ping Tracker, cooldown 15 phút, bật gửi thông báo hồi phục và báo cáo ngày kèm file đính kèm (tối đa 7500000 bytes), thử lại 3 lần.
- Hiệu năng nội bộ : 3 worker threads, hàng đợi worker 4096, cảnh báo rớt mẫu mỗi 60 giây, giữ trạng thái offline 20 phút, debug đang tắt (false).

## 4. Lệnh & Quyền Chính
- /pingtracker help : Hiển thị danh sách các lệnh quản trị và giám sát của plugin.
- /pingtracker gui : Mở giao diện Chest GUI 54 ô giám sát mạng và hiệu năng trực quan trong game.
- /pingtracker status : Xem nhanh ping đại diện, trung vị, p95, TPS, MSPT, CPU, RAM, sự cố và độ dài hàng đợi.
- /pingtracker spark : Xem chi tiết TPS (5s, 10s, 1m, 5m, 15m), MSPT 10s, CPU (10s, 1m), thống kê GC và plugin gây tải trong 90 giây gần nhất.
- /pingtracker lag [giây] : Quét trực tiếp stack luồng Tick, Netty và Async trong khoảng 2 đến 20 giây để tìm plugin gây nghẽn.
- /pingtracker player <tên> [giờ] : Xem ping hiện tại (API, KeepAlive), thống kê 15 phút (trung bình, trung vị, p95, p99, đỉnh, jitter, trễ lịch) và lịch sử kết nối của người chơi.
- /pingtracker geo <tên> : Tra cứu vị trí GeoIP gần đúng, nhà mạng (ASN), loại mạng và khoảng cách ước tính tới datacenter Singapore Primary.
- /pingtracker top [giờ] : Xem bảng xếp hạng người chơi có ping cao nhất theo khung giờ.
- /pingtracker server [giờ] : Xem thống kê các khung giờ cao điểm có ping và tải máy chủ cao nhất.
- /pingtracker incidents [trang] : Xem lịch sử các sự cố mạng hoặc lag đã được ghi nhận.
- /pingtracker incident <uuid> : Xem chi tiết một sự cố cụ thể cùng danh sách plugin nghi vấn chiếm dụng stack.
- /pingtracker causes [giờ] : Thống kê nguyên nhân gốc của các sự cố trong khoảng thời gian chọn.
- /pingtracker doctor : Chẩn đoán tình trạng sức khỏe nội bộ của các thành phần đo lường, lưu trữ và GeoIP.
- /pingtracker webhook test : Gửi thông báo kiểm tra kết nối tới Discord Webhook.
- /pingtracker export <json|yaml|markdown> [giờ] : Xuất báo cáo dữ liệu theo định dạng JSON, YAML hoặc Markdown (tối đa 30 ngày).
- /pingtracker reload : Tải lại cấu hình config.yml và messages.yml.
- Phân quyền (Permissions) : Không đọc được metadata từ file LeDatPingTracker-0.5.0.jar do lỗi descriptor (unpack requires a buffer of 32 bytes), đồng thời không tìm thấy node quyền của pingtracker trong cấu hình LuckPerms của snapshot nên chưa xác minh được danh sách permission node cụ thể.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm gameplay, rương quà (crates), shop, quái vật (mobs) hay thế giới (worlds) trong plugin này. Toàn bộ cấu hình GUI là bảng điều khiển quản trị dạng Chest Menu 54 ô trong config.yml:
- Cửa sổ Chest GUI : Tiêu đề chứa {server_id}, kích thước 54 ô, tự động làm mới mỗi 5 giây, nền lấp bằng GRAY_STAINED_GLASS_PANE (action mặc định).
- Ô số 4 (BEACON - Thông Tin Cụm Máy Chủ, action NONE) : Hiển thị trạng thái cụm, máy chủ, datacenter, ping đại diện, trung vị/p95, số người chơi online/lag, trạng thái sự cố, TPS 1m/5s, MSPT TB/p95/đỉnh, CPU/RAM, nguồn đo Spark và plugin gây tải hàng đầu.
- Ô số 48 (CLOCK - Làm Mới Dữ Liệu, action REFRESH) : Nút làm mới bảng thống kê ngay lập tức.
- Ô số 50 (BARRIER - Đóng Bảng Điều Khiển, action CLOSE) : Nút thoát giao diện giám sát.
- 28 ô người chơi (PLAYER_HEAD tại các slot 10 đến 16, 19 đến 25, 28 đến 34, 37 đến 43) : Hiển thị thứ hạng, tên người chơi, ping hiện tại, thanh ping, chế độ đo, khu vực/ISP, trung bình/p95/jitter trong 15 phút; khi nhấn vào sẽ gửi chi tiết lịch sử kết nối của người chơi đó vào khung chat.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Spark : Tích hợp trực tiếp qua Spark public Developer API để lấy TPS, MSPT, CPU, GC pause và danh sách plugin gây tải 90 giây gần nhất. Dữ liệu thực tế trong các file summary ghi nhận Spark coverage đạt 100.0%.
- Purpur / Paper / Folia và Netty : Quan sát packet KeepAlive vanilla không xâm lấn và giới hạn số route mỗi chu kỳ để an toàn với bộ lập lịch tick/EntityScheduler.
- MaxMind GeoLite2 : Đọc cơ sở dữ liệu nội bộ GeoLite2-City.mmdb và GeoLite2-ASN.mmdb để xác định khu vực, nhà mạng (FPT Telecom AS18403, Viettel AS7552) và khoảng cách tới cụm Singapore Primary.
- SQLite và Discord Webhook : Lưu trữ dữ liệu lịch sử cục bộ vào data.db và đẩy cảnh báo/báo cáo ngày ra kênh Discord vận hành qua Webhook.
- Không ghi nhận cấu hình tích hợp trực tiếp với PlaceholderAPI, Vault hay các plugin gameplay Tu Tiên khác trong thư mục plugin.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro bảo mật nghiêm trọng - Lộ Discord Webhook Token : Trường webhook.url trong config.yml đang lưu trực tiếp URL đầy đủ kèm secret token của Discord Webhook ở dạng văn bản rõ (plaintext). Cần thu hồi token hiện tại, tạo webhook mới và tách URL bí mật ra khỏi file cấu hình dùng chung hoặc quản lý qua biến môi trường. Ngoài ra thư mục plugin có 1 file .key nhị phân cần kiểm tra mục đích sử dụng và quyền truy cập.
- Lỗi đọc JAR Descriptor : Quá trình kiểm tra LeDatPingTracker-0.5.0.jar báo lỗi unpack requires a buffer of 32 bytes, không trích xuất được plugin.yml hoặc paper-plugin.yml, danh sách lệnh khai báo và danh sách permission node. Cần kiểm tra lại file JAR trên máy chủ thực tế để chắc chắn file không bị hỏng hay bị làm xáo trộn bất thường.
- Thiếu kiểm soát phân quyền rõ ràng trong snapshot : Không tìm thấy node quyền của pingtracker trong dữ liệu LuckPerms đi kèm snapshot. Quản trị viên cần kiểm tra kỹ permission cho /pingtracker geo (tránh lộ thông tin nhà mạng/vị trí gần đúng của người chơi khác), /pingtracker lag (tránh người chơi kích hoạt stack sampler gây tải) và /pingtracker webhook test.
- Thực trạng hiệu năng server tutien qua dữ liệu 32 ngày báo cáo : Trong giai đoạn 2026-11-06 đến 2026-12-07, server chủ yếu chạy kiểm thử QA với lượng người chơi ít (các tài khoản như QAPha*, QAGrind*, TTBot*, QATT02..05, SalyVn, Uncle_Crazy, zonecluck), trung bình 1 đến 2 người online nên không kích hoạt sự cố tự động (incidentCount đều bằng 0 do config yêu cầu minimum-online-players là 5). Tuy nhiên vẫn ghi nhận hai ngày mức CRITICAL: ngày 2026-11-11 (MSPT đỉnh 987,43 ms, scheduler drift 760 ms, GC pause 29891 ms) và ngày 2026-11-17 (MSPT đỉnh 21279,83 ms, TPS tụt xuống 13,39). Cần dùng /pingtracker lag hoặc /spark profiler để xử lý triệt để các đợt nghẽn tick này trước khi mở server đón đông người chơi.
- Vấn đề chuẩn hóa thương hiệu và bản địa hóa (nếu chuyển sang chuẩn OmniSMP) : Tên plugin LeDatPingTracker mang dấu ấn thương hiệu cũ, toàn bộ giao diện GUI, messages.yml và báo cáo ngày đang viết bằng tiếng Việt có nhiều ký tự trang trí Unicode, chưa hỗ trợ tiếng Anh chuẩn và chưa có chế độ Native Mojang Dialogs cho phiên bản 1.21.6 trở lên.
- Lưu trữ dài hạn : Cấu hình reports.file-retention-days đang đặt là 0 (giữ file báo cáo vô thời hạn). Dù hiện tại 96 file summary chỉ chiếm 752 KB, về lâu dài cần thiết lập lịch dọn dẹp hoặc nén lưu trữ định kỳ cùng với file data.db.
