# Kênh Báo Cáo Plugin: bStats (server2_01e721c5)

- **Mã kênh (Unit ID)**: `bstats`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Telemetry và Thống kê Plugin (Thư mục dữ liệu dùng chung, không có file JAR riêng)
- **Trạng thái**: Chỉ có thư mục trong danh mục snapshot_index.json (plugin_dir_only), thiếu dữ liệu cấu hình chi tiết trên ổ đĩa snapshot.

## 1. Vai Trò & Tóm Tắt
Thư mục dữ liệu dùng chung của thư viện thống kê bStats (chỉ có tên thư mục trong danh mục plugin của server gốc, không có file JAR độc lập và không có file cấu hình được trích xuất trong snapshot).

## 2. Dùng Cho Việc Gì Trong Gameplay
bStats không cung cấp bất kỳ tính năng gameplay nào cho người chơi (không tạo vật phẩm, rương, menu, nhiệm vụ, thế giới hay quái vật). Đây là thư viện thu thập số liệu thống kê hoạt động nền (telemetry) mà các nhà phát triển plugin nhúng vào JAR để gửi dữ liệu sử dụng ẩn danh như số người chơi, phiên bản server, phiên bản Java và biểu đồ tính năng về máy chủ bstats.org.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái dữ liệu trích xuất: kind là plugin_dir_only, jar_name là null, dir_report là null, sample_files rỗng và config_excerpts rỗng.
- Trong snapshot_index.json (dòng 247, mục plugin_dirs_all), thư mục bStats được ghi nhận có tồn tại trong plugins/ trên server gốc, nhưng thư mục plugins/bStats không có mặt trong bản snapshot cục bộ trên ổ đĩa nên không đọc được plugins/bStats/config.yml.
- Theo cấu trúc chuẩn của bStats, đây chỉ là thư mục cấu hình chung (thường chứa config.yml để bật/tắt gửi dữ liệu thống kê toàn cục cho các plugin sử dụng thư viện bStats). Do thiếu file thực tế trong snapshot, không thể xác minh giá trị enabled hay logFailedRequests hiện tại.

## 4. Lệnh & Quyền Chính
- Không có lệnh (command) hoặc quyền (permission) nào thuộc riêng bStats trong dữ liệu cấu hình và snapshot.
- Không có jar_descriptor (plugin.yml/paper-plugin.yml) do bStats không phải plugin độc lập mà là thư viện nhúng trong các plugin khác.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (item), tỷ lệ (rate), rương (crate), menu GUI, lệnh người chơi, thế giới (world), quái (mob) hay cửa hàng (shop) nào thuộc về bStats trong dữ liệu thực tế.

## 6. Liên Kết Hệ Sinh Thái Plugin
- LPX (plugins/LPX/config.yml): đang bật bstats: true.
- NBTAPI (plugins/NBTAPI/config.yml): đang bật bStats.enabled: true.
- VoidGen (plugins/VoidGen/settings.yml): đang bật enable_metrics: 'yes' kèm chú thích thu thập bStats metrics.
- LagFixer (plugins/LagFixer/config.yml): đang tắt bStats: false.
- Các plugin khác có cấu hình metrics riêng hoặc tương tự trong snapshot: ProtocolLib (metrics: true), WorldGuard (custom-metrics-charts: true), floodgate (metrics.enabled: true), AxAPI (metrics.yml trỏ về hệ thống metrics riêng của Artillex Studios), và thư mục faststats cũng được liệt kê trong plugin_dirs_all của snapshot_index.json.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu kiểm toán (Audit Gap): Thư mục plugins/bStats không được tải về trong snapshot cục bộ (dir_report: null, config_excerpts: {}), nên không thể kiểm tra trực tiếp trạng thái bật/tắt toàn cục trong plugins/bStats/config.yml hoặc các cờ debug log như logSentData và logFailedRequests.
- Rủi ro rò rỉ thông tin cấu trúc server: Nhiều plugin đang bật bStats/metrics trong file config riêng (LPX, NBTAPI, VoidGen). Nếu bStats toàn cục vẫn bật, server sẽ gửi kết nối HTTP ra ngoài tới bstats.org và có thể hiển thị thống kê công khai theo biểu đồ của từng plugin.
- Rủi ro kết nối mạng khi chạy môi trường đóng gói hoặc staging: Nếu server bị chặn kết nối internet ra ngoài mà bStats vẫn bật và bật log lỗi, console có thể phát sinh cảnh báo timeout/kết nối thất bại định kỳ.
- Khuyến nghị vận hành và đóng gói: Khi nhân bản hoặc đóng gói setup sạch, không sao chép thư mục plugins/bStats cũ (chứa định danh máy chủ riêng), mà tạo mới plugins/bStats/config.yml với cấu hình rõ ràng (tắt enabled: false nếu muốn giữ kín hoàn toàn thông tin vận hành và giảm kết nối ngoài không cần thiết).
