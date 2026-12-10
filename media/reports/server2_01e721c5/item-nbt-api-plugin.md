# Kênh Báo Cáo Plugin: item-nbt-api-plugin (server2_01e721c5)

- **Mã kênh (Unit ID)**: `item-nbt-api-plugin`
- **Loại**: `jar_only` | **JAR**: `item-nbt-api-plugin-2.16.0.jar`
- **Nhóm chức năng**: Thư viện nền tảng (Dependency / Library Plugin) - Xử lý NBT vật phẩm và thực thể
- **Trạng thái**: Đang hoạt động với cấu hình mặc định tại plugins/NBTAPI/config.yml; dữ liệu jar_descriptor trong snapshot bị lỗi đọc nên chưa trích xuất được metadata plugin.yml.

## 1. Vai Trò & Tóm Tắt
item-nbt-api-plugin-2.16.0.jar (lưu dữ liệu tại plugins/NBTAPI/, dung lượng 268285 bytes) là plugin thư viện tiện ích NBTAPI chạy trên Purpur 1.21.11. Plugin không có giao diện cho người chơi hay vật phẩm riêng mà hoạt động ở tầng nền để hỗ trợ các plugin khác thao tác dữ liệu NBT/Data Component.

## 2. Dùng Cho Việc Gì Trong Gameplay
Đây là plugin thư viện kỹ thuật (NBT-API phiên bản 2.16.0), không trực tiếp tạo ra tính năng gameplay cho người chơi cuối. Vai trò của nó là cung cấp giao diện lập trình (API) an toàn phiên bản cho các plugin khác đọc, ghi và chỉnh sửa thẻ dữ liệu NBT/Component trên vật phẩm (ItemStack), thực thể (Entity), khối dữ liệu (TileEntity) và tệp NBT trên máy chủ Purpur 1.21.11. Nhờ đó, các plugin gameplay như vật phẩm tùy chỉnh, hòm quay thưởng, shop, nhiệm vụ hay hệ thống TuTien/Turtle/Rozen có thể lưu trữ và kiểm tra thuộc tính ẩn trên vật phẩm mà không phụ thuộc trực tiếp vào mã nguồn NMS thô của từng phiên bản Minecraft.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thư mục dữ liệu thực tế trên server là plugins/NBTAPI/ (không có thư mục plugins/item-nbt-api-plugin/), chỉ chứa duy nhất 1 file plugins/NBTAPI/config.yml dung lượng 77 bytes với 3 tùy chọn mặc định.
- bStats.enabled: true - Bật gửi dữ liệu thống kê sử dụng ẩn danh về hệ thống bStats.
- updateCheck.enabled: true - Bật kiểm tra phiên bản mới khi server khởi động.
- silentquickstart: false - Giữ chế độ in thông báo khởi động và kiểm tra tương thích phiên bản đầy đủ ra console khi bật server.

## 4. Lệnh & Quyền Chính
- Theo dữ liệu trích xuất từ file jar (jar_descriptor), trường commands đang rỗng ({}) và permissions_count là 0 do quá trình đọc descriptor gặp lỗi unpack requires a buffer of 32 bytes.
- Trong thư mục dữ liệu thực tế plugins/NBTAPI/ không có file cấu hình lệnh hay phân quyền nào được tạo ra. Plugin thư viện này thường cung cấp lệnh quản trị nội bộ (như /nbt) nhưng không xác minh được danh sách cụ thể trong snapshot vì plugin.yml trong jar chưa được giải nén.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm tùy chỉnh, rương/hòm quay (crates), tỷ lệ rơi/mở rương, menu giao diện, thế giới, quái vật hay cửa hàng (shop) nào được khai báo trong plugin này. Toàn bộ thư mục plugins/NBTAPI/ chỉ có file config.yml cấu hình hệ thống nền tảng (bStats, updateCheck, silentquickstart).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Trong snapshot_index.json, server2_01e721c5 có các plugin hệ sinh thái TuTien, Turtle, Rozen, SuperiorSkyblock2-2026.1-b844.jar, ExcellentCrates-6.6.1.jar, CrateReloaded.jar, ItemEdit-3.7.8.jar, ShopGUIPlus-1.113.0.jar, MMOItems-6.10.1-SNAPSHOT.jar, MythicMobsPremium-5.13.0-SNAPSHOT.jar, Skript-2.12.2.jar, SkBee-3.19.0.jar. Thư viện NBTAPI đóng vai trò cầu nối API đọc ghi NBT cho bất kỳ plugin nào khai báo phụ thuộc ngoài thay vì đóng gói (shade) sẵn thư viện.
- Lưu ý kiểm chứng: Do cả 132 file jar trong snapshot (bao gồm item-nbt-api-plugin-2.16.0.jar) đều gặp lỗi unpack requires a buffer of 32 bytes khi trích xuất descriptor, danh sách depend và softdepend cụ thể của từng plugin trỏ tới NBTAPI chưa thể xác minh trực tiếp từ snapshot_index.json. Quét toàn bộ file cấu hình trong plugins/ cũng không thấy cấu hình nào nhắc tên NBTAPI hay item-nbt-api.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất metadata jar: jar_descriptor của item-nbt-api-plugin-2.16.0.jar (và 131 jar khác trong snapshot) báo lỗi unpack requires a buffer of 32 bytes, khiến tên plugin, phiên bản nội bộ, main class, authors, depend, commands và permissions đều rỗng. Cần đọc trực tiếp plugin.yml/paper-plugin.yml từ file jar trên server thật nếu muốn lập bản đồ phụ thuộc chính xác giữa NBTAPI và các plugin TuTien/Turtle/Rozen.
- Lệch tên thư mục dữ liệu vs tên file jar: File jar tên là item-nbt-api-plugin-2.16.0.jar nhưng thư mục dữ liệu sinh ra là plugins/NBTAPI/. Khi audit bằng script tự động theo tên jar (plugins/item-nbt-api-plugin) sẽ bị báo thiếu thư mục (jar_only), cần ánh xạ đúng về plugins/NBTAPI/ để không bỏ sót config.yml.
- Kiểm tra cập nhật và gửi dữ liệu mạng: updateCheck.enabled: true và bStats.enabled: true đang bật, tạo kết nối mạng ra ngoài khi khởi động server. Trong môi trường production hoặc mạng hạn chế, có thể tắt updateCheck để giảm độ trễ khởi động và tránh cảnh báo mạng trên console.
- Thông báo console khi khởi động: silentquickstart: false làm plugin in log khởi tạo và kiểm tra tương thích phiên bản NMS/Data Component (1.21.11). Nếu console đã quá nhiều log và NBTAPI hoạt động ổn định trên Purpur 1.21.11, có thể cân nhắc chuyển silentquickstart thành true sau khi đã xác minh không có cảnh báo tương thích phiên bản.
- Rủi ro tương thích Purpur 1.21.11: Phiên bản 2.16.0 cần được xác nhận hỗ trợ đầy đủ cấu trúc Data Component của Minecraft 1.21.11 trong log khởi động thực tế, vì từ 1.20.5 trở lên Mojang thay đổi mạnh cơ chế NBT vật phẩm sang Data Components; nếu sai lệch ánh xạ, các plugin phụ thuộc có thể mất thuộc tính tùy chỉnh hoặc phát sinh lỗi runtime.
