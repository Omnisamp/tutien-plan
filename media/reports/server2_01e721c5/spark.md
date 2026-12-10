# Kênh Báo Cáo Plugin: spark (server2_01e721c5)

- **Mã kênh (Unit ID)**: `spark`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Giám sát hiệu năng và chẩn đoán hệ thống (Performance Profiler - Tích hợp sẵn trong Purpur)
- **Trạng thái**: Đang hoạt động (dạng tích hợp sẵn của Purpur, không có JAR rời trong plugins/). Tổng cộng có 24 tệp trong plugins/spark với dung lượng 4,438,384,516 bytes (khoảng 4.13 GiB), gồm 19 tệp .sparkprofile, 2 tệp .tmp, 2 tệp .json và 1 tệp .txt.

## 1. Vai Trò & Tóm Tắt
Module giám sát hiệu năng và lấy mẫu call-stack (Profiler) tích hợp sẵn trong nhân Purpur 1.21.11, đóng vai trò theo dõi TPS, MSPT, tải CPU/RAM và chẩn đoán nguyên nhân giật lag cho toàn bộ cụm TuTien Skyblock (SuperiorSkyblock2, TuTien, Turtle, Rozen).

## 2. Dùng Cho Việc Gì Trong Gameplay
spark là công cụ kỹ thuật phục vụ giám sát hiệu năng, không trực tiếp tạo vật phẩm, rương, quái hay cơ chế Tu Tiên cho người chơi. Trong vận hành server TuTien Skyblock, spark giúp quản trị viên theo dõi TPS, MSPT, CPU, GC và truy vết plugin gây nghẽn ở các giờ cao điểm (dữ liệu ngày 2026-12-05 ghi nhận tối đa 96 người chơi, trung bình 47.78 người chơi, TPS trung bình 19.896 nhưng từng tụt xuống 15.581 và MSPT đỉnh chạm mức 9105.68 ms), đồng thời cung cấp nguồn số liệu chính cho hệ thống cảnh báo nội bộ và Discord.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình lõi Purpur/Paper trong config/paper-global.yml (dòng 129-131): spark.enabled = true, spark.enable-immediately = false (bật module spark tích hợp sẵn, không ép chạy profiler ngay lúc khởi động server).
- Cấu hình plugins/spark/config.json: backgroundProfiler = true, cho phép bộ lấy mẫu nền chạy liên tục để ghi nhận dữ liệu khi xảy ra giật lag đột biến.
- Thư mục plugins/spark/tmp/: chứa tệp plugins/spark/tmp/about.txt giải thích cơ chế lưu tệp tạm trên đĩa của spark và hiện có 2 tệp .tmp bên trong.
- Nhật ký hoạt động plugins/spark/activity.json: ghi nhận tổng cộng 49 lượt chạy từ 2026-09-27 đến 2026-12-07 (theo giờ UTC), gồm 29 phiên 'Profiler' và 20 phiên 'Profiler (live)'.
- Phân loại đầu ra trong activity.json: 30 lượt tải lên liên kết công khai dạng https://spark.lucko.me/... và 19 lượt lưu thành tệp cục bộ plugins/spark/profile-*.sparkprofile (khớp đúng với 19 tệp .sparkprofile trong thư mục, từ profile-2026-09-27_21.59.52.sparkprofile đến profile-2026-12-02_18.52.44.sparkprofile).

## 4. Lệnh & Quyền Chính
- Dữ liệu trong plugins/CMDCooldowns/config.yml xác nhận lệnh 'spark tps' được dùng để lấy chỉ số TPS gửi tự động lên Discord mỗi 120 giây.
- Báo cáo trong plugins/LeDatPingTracker/summary/ping-summary_minerua-skytutien_2026-11-27.md và 2026-11-28.md khuyến nghị quản trị viên chạy lệnh '/spark profiler' vào khung giờ cao điểm để tìm plugin gây tải.
- Trong toàn bộ các tệp cấu hình văn bản đã trích xuất của snapshot (kể cả thư mục LuckPerms), không tìm thấy khai báo node quyền riêng dạng 'spark.*'. Trong lịch sử activity.json, ngoài CONSOLE (43 lần) chỉ có hai tài khoản người chơi từng chạy lệnh Profiler là RozentyMC (UUID 788de1d5-3610-31c9-b288-c3ffa1df38bd, 5 lần) và NedaHirofumi (UUID f32c9297-f5df-3e9e-bf47-2be13724a771, 1 lần), nhiều khả năng thông qua quyền OP hoặc quyền thừa kế nhóm quản trị.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crates), tỷ lệ rơi đồ, quái vật, cửa hàng hay thế giới riêng do spark tạo ra.
- Dữ liệu đo từ spark được hiển thị gián tiếp trong menu BEACON có tiêu đề 'Thông Tin Cụm Máy Chủ' tại plugins/LeDatPingTracker/config.yml (dòng 175-195) thông qua các placeholder {spark_tps_5s_badge}, {spark_mspt_max}, {spark_coverage} cùng chỉ số TPS 1m/5s, MSPT TB/p95, CPU/RAM và nguồn đo.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Purpur 1.21.11 / Paper (config/paper-global.yml): tích hợp trực tiếp spark vào nhân máy chủ nên thư mục plugins chỉ có dữ liệu cấu hình và nhật ký (plugin_dir_only), không có file JAR rời.
- LeDatPingTracker (plugins/LeDatPingTracker/config.yml): bật server-metrics.spark (enabled: true, prefer-metrics: true, resolve-interval-seconds: 30, failure-threshold: 3, failure-backoff-seconds: 60) để lấy chỉ số TPS/MSPT/CPU qua public Developer API của spark, tự động fallback sang Paper/JVM nếu API lỗi. Trong tệp tổng hợp ngày 2026-12-05 (ping-summary_minerua-skytutien_2026-12-05.json), dominantMetricSource là SPARK với averageSparkCoverageRatio đạt 0.9986.
- CMDCooldowns (plugins/CMDCooldowns/config.yml): bật discord.tps-report (enabled: true, interval-seconds: 120) gửi kết quả lệnh 'spark tps' về kênh Discord ID 1528646277901058098.
- Tham chiếu gián tiếp ở các plugin khác: plugins/AxVaults/config.yml nhắc quản trị viên tạo báo cáo spark khi cần hỗ trợ lỗi; ExcellentCrates và LibsDisguises chỉ có tên hiệu ứng hạt 'electric_spark', không phải tích hợp với plugin spark.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Dung lượng lưu trữ rất lớn và có nguy cơ phình bản sao lưu: 24 tệp trong plugins/spark chiếm tới 4,438,384,516 bytes (khoảng 4.13 GiB), phần lớn đến từ 19 tệp .sparkprofile tích lũy từ tháng 9 đến tháng 12 năm 2026 và 2 tệp .tmp. Nếu không loại trừ khỏi lịch backup hoặc không dọn định kỳ, thư mục này sẽ tốn nhiều dung lượng đĩa và kéo dài thời gian sao lưu.
- Tồn đọng tệp tạm trong plugins/spark/tmp/: theo plugins/spark/tmp/about.txt, spark tự động dọn thư mục này và chỉ còn sót .tmp khi tiến trình đang dùng hoặc server từng dừng đột ngột. Nên kiểm tra và xóa các tệp .tmp thừa khi server đã tắt hoàn toàn.
- Tải nền từ backgroundProfiler: plugins/spark/config.json đặt backgroundProfiler = true. Dù giúp ghi nhận dữ liệu ngay khi xảy ra spike (như mức MSPT đỉnh 9105.68 ms ngày 2026-12-05), việc lấy mẫu nền liên tục trên server đông người chơi và nhiều thực thể có thể tiêu tốn thêm một phần bộ nhớ RAM và thao tác ghi đĩa.
- Rủi ro lộ thông tin cấu trúc máy chủ qua liên kết công khai: 30 trên 49 phiên trong activity.json đã tải dữ liệu profiler lên https://spark.lucko.me/.... Các báo cáo này thường chứa danh sách plugin, thông số JVM, tên thế giới và dấu vết mã nguồn plugin tùy chỉnh. Cần kiểm soát chặt chẽ quyền chạy lệnh spark và quy trình chia sẻ link.
- Khuyến nghị: định kỳ dọn dẹp các tệp .sparkprofile cũ (chỉ giữ lại vài bản gần nhất phục vụ đối chiếu), loại trừ plugins/spark/*.sparkprofile và plugins/spark/tmp/ khỏi gói backup tự động, và đảm bảo chỉ tài khoản quản trị kỹ thuật được cấp quyền sử dụng spark.
