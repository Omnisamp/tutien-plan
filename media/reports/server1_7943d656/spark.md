# Kênh Báo Cáo Plugin: spark (server1_7943d656)

- **Mã kênh (Unit ID)**: `spark`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Giám sát hiệu năng và chẩn đoán hệ thống (Performance Profiler & Diagnostics - Tích hợp sẵn trong Purpur/Paper 1.21.11)
- **Trạng thái**: Đang bật và hoạt động (được kích hoạt từ config/paper-global.yml với spark.enabled: true và chạy profiler nền trong plugins/spark/config.json với backgroundProfiler: true).

## 1. Vai Trò & Tóm Tắt
Plugin/module chẩn đoán hiệu năng CPU, TPS, MSPT và phân tích bộ nhớ JVM (Heap dump) được tích hợp sẵn trong nhân Paper/Purpur 1.21.11 trên server server1_7943d656.

## 2. Dùng Cho Việc Gì Trong Gameplay
Spark không tham gia trực tiếp vào cơ chế gameplay Tu Tiên (không tạo vật phẩm, linh thạch, cảnh giới, phó bản hay hệ thống chiến đấu cho người chơi). Vai trò duy nhất của spark là công cụ kỹ thuật giúp đội ngũ quản trị viên theo dõi mức sử dụng CPU, phát hiện nguyên nhân tụt TPS/MSPT và phân tích rò rỉ bộ nhớ RAM (heap memory) phát sinh từ các plugin MMORPG nặng như MythicMobs, MythicLib, MMOItems, Skript hay các tác vụ đồng bộ trên server Purpur 1.21.11.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tích hợp sẵn từ nhân Purpur/Paper 1.21.11: Trong config/paper-global.yml thiết lập spark.enabled là true và spark.enable-immediately là false, do đó không cần file JAR riêng trong thư mục plugins (jar_name là null, kind là plugin_dir_only).
- Bật backgroundProfiler (plugins/spark/config.json đặt backgroundProfiler: true): Spark chạy bộ thu thập dữ liệu hiệu năng ở chế độ nền để sẵn sàng ghi nhận tải CPU và tick khi vận hành server Tu Tiên.
- Lưu trữ lịch sử hoạt động chẩn đoán (plugins/spark/activity.json): Ghi lại 7 lần chạy Profiler và Heap dump từ tháng 4/2026 đến tháng 10/2026 bởi CONSOLE, DragonDirt và NedaHirofumi, gồm cả kết xuất cục bộ (.sparkprofile, .hprof) và báo cáo trực tuyến (https://spark.lucko.me/ZZp5O2L9tt).
- Thư mục dữ liệu tạm riêng (plugins/spark/tmp/about.txt): Cấu hình lưu các tệp tạm .tmp nội bộ thay cho thư mục tạm của hệ điều hành nhằm tăng độ ổn định khi xử lý profiler hoặc heap dump.

## 4. Lệnh & Quyền Chính
- Không có cấu hình lệnh tùy biến hoặc node quyền spark.* nào được khai báo riêng trong các file dữ liệu của thư mục plugins/spark hoặc các plugin khác thuộc snapshot server1_7943d656.
- Trong plugins/spark/activity.json ghi nhận các tác nhân đã thực thi lệnh spark gồm CONSOLE, người chơi DragonDirt (UUID: c969ed92-dcb2-30d9-9c6e-707695dd3e7f) và người chơi NedaHirofumi (UUID: f32c9297-f5df-3e9e-bf47-2be13724a771).
- Các tác vụ đã được kích hoạt qua lệnh spark trong lịch sử: Profiler xuất ra file .sparkprofile hoặc tải lên URL spark.lucko.me, và Heap dump xuất ra file .hprof.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crates), tỷ lệ rơi/mở (rates), menu GUI, cửa hàng (shop), quái vật (mobs) hay thế giới (worlds) nào thuộc về spark vì đây là plugin thuần chẩn đoán hiệu năng và bộ nhớ.
- Dữ liệu tệp thực tế hiện có trong snapshot plugins/spark/ gồm đúng 3 tệp (tổng 2,589 bytes): plugins/spark/config.json, plugins/spark/activity.json và plugins/spark/tmp/about.txt.
- Các tệp kết quả xuất cục bộ được tham chiếu trong activity.json (heap-2026-04-28_19.54.18.hprof, heap-2026-06-16_12.22.24.hprof, profile-2026-06-16_12.55.09.sparkprofile, profile-2026-06-28_19.51.48.sparkprofile, heap-2026-06-28_23.50.14.hprof, profile-2026-07-12_16.17.35.sparkprofile) không còn tồn tại trong thư mục snapshot hiện tại.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Purpur / Paper 1.21.11 (config/paper-global.yml): Quản lý trạng thái bật tắt spark (enabled: true, enable-immediately: false) ở tầng lõi server.
- LagFixer (plugins/LagFixer/config.yml): Tùy chọn errors_reporter: true được chú thích là tự động gửi báo cáo lỗi LagFixer kèm dữ liệu Spark profiler cho đội ngũ hỗ trợ của LagFixer khi xảy ra sự cố.
- Không ghi nhận tích hợp placeholder %spark_*% trong PlaceholderAPI hay TAB, cũng như không thấy cấu hình quyền spark.* riêng biệt trong dữ liệu các plugin khác thuộc snapshot.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Hoạt động đúng chuẩn Purpur 1.21.11: Việc không có file JAR riêng trong thư mục plugins là bình thường vì spark đã được tích hợp sẵn trong Paper/Purpur, được kiểm soát bởi config/paper-global.yml (spark.enabled: true).
- Tác động của backgroundProfiler: Tùy chọn backgroundProfiler: true giúp luôn có dữ liệu khi server bất ngờ lag hoặc treo nhẹ, tiêu tốn một phần nhỏ tài nguyên CPU nền. Nếu server chịu tải cao khi nhiều người chơi farm quái hoặc đánh boss Tu Tiên cùng lúc, có thể cân nhắc tắt nếu muốn tối ưu từng phần trăm CPU, nhưng nên giữ bật để hỗ trợ điều tra lag đột xuất.
- Rủi ro rò rỉ thông tin từ báo cáo công khai và heap dump: Trong activity.json có bản ghi tải profiler lên liên kết công khai https://spark.lucko.me/ZZp5O2L9tt. Ngoài ra, LagFixer đang bật errors_reporter: true có thể gửi thông tin profiler ra bên ngoài. Heap dump (.hprof) chứa toàn bộ dữ liệu trong RAM tại thời điểm trích xuất (bao gồm cấu hình, chuỗi token hoặc thông tin kết nối database nếu đang nạp trong bộ nhớ), nên tuyệt đối không chia sẻ file .hprof ra ngoài và cần xóa ngay sau khi phân tích xong để tránh đầy ổ cứng.
- Quyền truy cập của quản trị viên trong game: Lịch sử activity.json cho thấy hai tài khoản người chơi DragonDirt và NedaHirofumi đã từng chạy Profiler và Heap dump trực tiếp trong game. Lệnh tạo Heap dump có thể gây khựng server (freeze) trong vài giây đến vài chục giây tùy dung lượng RAM, vì vậy cần kiểm soát chặt quyền spark.heapdump và spark.profiler trong LuckPerms, chỉ cấp cho nhân sự kỹ thuật tin cậy và tránh chạy heap dump vào giờ cao điểm.
