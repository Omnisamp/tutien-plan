# Kênh Báo Cáo Plugin: AxAPI (server1_7943d656)

- **Mã kênh (Unit ID)**: `axapi`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư viện lõi và Thu thập số liệu (Core Library / Metrics)
- **Trạng thái**: Chỉ có thư mục dữ liệu (plugin_dir_only), không có file JAR độc lập trong plugins/

## 1. Vai Trò & Tóm Tắt
AxAPI trên server1_7943d656 ở trạng thái plugin_dir_only (chỉ có thư mục plugins/AxAPI, không có file JAR riêng). Thư mục này do thư viện AxAPI của Artillex Studios (được nhúng bên trong các plugin như AxTrade và AxVaults) tự động sinh ra để lưu cấu hình telemetry (metrics.yml) và thư viện runtime (libraries).

## 2. Dùng Cho Việc Gì Trong Gameplay
AxAPI không cung cấp trực tiếp tính năng gameplay, nhiệm vụ Tu Tiên, chiến đấu, giao dịch hay giao diện nào cho người chơi. Plugin này hoạt động hoàn toàn ở tầng hạ tầng kỹ thuật phía sau để cung cấp API dùng chung, quản lý thư viện Java tải lúc chạy và ghi nhận số liệu vận hành cho các plugin Artillex Studios khác đang chạy trên server Purpur 1.21.11.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File cấu hình duy nhất trong thư mục dữ liệu là plugins/AxAPI/metrics.yml (dung lượng 436 bytes).
- Thu thập dữ liệu thống kê ẩn danh đang được bật (enabled: true), gửi các thông tin như phiên bản server, phiên bản Java và mức độ phổ biến plugin về máy chủ https://metrics.artillex-studios.com/.
- Định danh server trên hệ thống thống kê thông qua khóa server-uuid: f69188a7-eb33-4cfd-8cca-384f8e48efac.
- Thư mục plugins/AxAPI/libraries tồn tại trên server (được ghi nhận trong skipped_summary: 1 mục khi snapshot), đóng vai trò lưu trữ các thư viện phụ thuộc tải về lúc khởi chạy (runtime dependencies).

## 4. Lệnh & Quyền Chính
- Không có file JAR độc lập (jar_name: null) và không có descriptor (plugin.yml hoặc paper-plugin.yml), do đó AxAPI không đăng ký lệnh (command) hay quyền (permission) nào trên server.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có bất kỳ cấu hình vật phẩm, rương (crates), tỷ lệ (rates), menu, lệnh, thế giới (worlds), quái (mobs) hay cửa hàng (shop) nào được định nghĩa trong plugins/AxAPI.
- Toàn bộ dữ liệu trích xuất thực tế của AxAPI chỉ gồm 1 file cấu hình là plugins/AxAPI/metrics.yml và thư mục con bị bỏ qua là plugins/AxAPI/libraries.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Đóng vai trò thư viện nền nhúng sẵn (shaded) cho các plugin thuộc hệ sinh thái Artillex Studios đang có mặt trong snapshot server1_7943d656 gồm AxTrade-1.28.2.jar (hệ thống giao dịch) và AxVaults-2.15.3.jar (hệ thống rương kho đồ).
- Trên server còn có thư mục plugins/AxKoth và plugin LeDatAxKoth-0.14.0.jar nằm cùng nhóm plugin hệ sinh thái liên quan.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chức năng gửi thống kê ẩn danh (enabled: true trong plugins/AxAPI/metrics.yml) sẽ phát sinh kết nối ra ngoài tới https://metrics.artillex-studios.com/. Nếu server yêu cầu giới hạn kết nối mạng ra ngoài hoặc chạy môi trường cô lập, nên đặt enabled: false.
- Thư mục plugins/AxAPI/libraries chứa các thư viện được tải động lúc chạy (bị bỏ qua khi snapshot). Khi triển khai lại hoặc chuyển server sang môi trường không có internet, nếu thiếu thư mục libraries này, các plugin phụ thuộc như AxTrade-1.28.2.jar hoặc AxVaults-2.15.3.jar có thể gặp lỗi không nạp được thư viện khi khởi động.
- Không ghi nhận mật khẩu, API key hay token bí mật nào trong dữ liệu của AxAPI; trường server-uuid chỉ là UUID ẩn danh phục vụ thống kê phiên bản server và Java.
