# Kênh Báo Cáo Plugin: NBTAPI (server1_7943d656)

- **Mã kênh (Unit ID)**: `nbtapi`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư viện kỹ thuật (Library / API Plugin)
- **Trạng thái**: Hoạt động cơ bản với cấu hình mặc định (cần lưu ý lỗi đọc descriptor trong snapshot và kiểm tra tương thích Phiên bản Purpur 1.21.11)

## 1. Vai Trò & Tóm Tắt
NBTAPI (tương ứng với file JAR item-nbt-api-plugin-2.16.1.jar) là plugin thư viện kỹ thuật (API) cung cấp lớp giao tiếp đọc, ghi và chỉnh sửa dữ liệu NBT / Item Data Components của Minecraft cho các plugin khác trên server Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
NBTAPI không trực tiếp tạo ra tính năng gameplay hiển thị cho người chơi (không có UI, nhiệm vụ, hay vật phẩm riêng). Trong server Tu Tiên / MMORPG, vai trò gián tiếp của nó là đảm bảo các plugin bảo vệ chống gian lận vật phẩm (như IllegalStack) hoặc plugin tùy biến dữ liệu vật phẩm vẫn đọc và ghi được dữ liệu NBT/Component an toàn trên nền tảng Purpur 1.21.11.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thư mục cấu hình plugins/NBTAPI chỉ có duy nhất 1 tệp là config.yml (78 bytes).
- bStats.enabled: true - Bật gửi dữ liệu thống kê ẩn danh về bStats khi server khởi động.
- updateCheck.enabled: false - Tắt tự động kiểm tra bản cập nhật mới từ mạng ngoài, giúp tránh treo luồng hoặc spam log khi khởi động server.
- silentquickstart: false - Giữ nguyên log khởi tạo nhanh của NBTAPI trên console để quản trị viên theo dõi trạng thái nạp NMS/DataComponents.
- Dù file trích xuất báo plugin_dir_only và jar_name là null, kiểm tra thực tế trong snapshot_index.json cho thấy file JAR tương ứng là plugins/item-nbt-api-plugin-2.16.1.jar (kích thước 268,496 bytes) vẫn tồn tại trong thư mục plugins của server1_7943d656.

## 4. Lệnh & Quyền Chính
- Trong plugins/NBTAPI/config.yml không khai báo lệnh hay quyền hạn nào.
- Trong snapshot_index.json, quá trình đọc descriptor của file plugins/item-nbt-api-plugin-2.16.1.jar bị lỗi (unpack requires a buffer of 32 bytes) nên không trích xuất được danh sách lệnh hay permissions từ plugin.yml/paper-plugin.yml.
- Về bản chất, NBTAPI là thư viện nền cho nhà phát triển plugin, không cung cấp lệnh gameplay cho người chơi thông thường.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương (crates), tỷ lệ rơi/mở rương, menu GUI, thế giới (worlds), quái vật (mobs), hay cửa hàng (shops) nào được cấu hình trong plugins/NBTAPI.
- Toàn bộ dữ liệu thực tế trong plugins/NBTAPI chỉ gồm 5 dòng cấu hình vận hành của file config.yml.

## 6. Liên Kết Hệ Sinh Thái Plugin
- IllegalStack (IllegalStack-2.9.12a.jar): Tệp plugins/IllegalStack/messages.yml (dòng 157, khóa StaffNoNBTAPI) ghi nhận rõ IllegalStack cần NBT-Api cho tính năng bảo vệ khi được bật, nếu thiếu sẽ cảnh báo quản trị viên cài đặt plugin này.
- Quét toàn bộ jar_descriptors trong snapshot_index.json không thấy plugin nào khai báo depend hay softdepend trùng tên chính xác là NBTAPI (tuy nhiên một số JAR trong snapshot gặp lỗi giải nén descriptor nên chưa xác minh được hết khai báo trong plugin.yml của chúng).
- Các hệ thống khác trên server (như ItemEdit, Skript/SkBee, MMOItems, hoặc các plugin custom TuTien/LeDat) có thể dùng NBT-API dạng shade sẵn bên trong JAR riêng hoặc dùng API PersistentDataContainer/DataComponents của Paper, không bắt buộc phải thông qua thư mục plugins/NBTAPI.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Sai lệch dữ liệu kiểm kê tự động: Báo cáo trích xuất đánh dấu NBTAPI là plugin_dir_only (jar_name: null) do tên file JAR là item-nbt-api-plugin-2.16.1.jar khác với tên thư mục NBTAPI, đồng thời trình đọc JAR của snapshot bị lỗi 'unpack requires a buffer of 32 bytes'. Cần ghép nối thủ công 2 đối tượng này khi tổng hợp danh sách plugin.
- Rủi ro tương thích phiên bản Purpur 1.21.11: Từ Minecraft 1.20.5 trở lên, hệ thống NBT vật phẩm đã chuyển sang Data Components. Cần xác minh trong log khởi động thực tế (nhờ silentquickstart: false) xem item-nbt-api-plugin-2.16.1.jar có hỗ trợ đầy đủ NMS/Mojmap của 1.21.11 mà không phát sinh lỗi reflection hay fallback hay không.
- Ảnh hưởng dây chuyền nếu lỗi: Nếu item-nbt-api-plugin-2.16.1.jar không load được hoặc lỗi trên 1.21.11, các tính năng kiểm tra vật phẩm hack/bất hợp lệ của IllegalStack phụ thuộc vào NBT-API sẽ ngừng hoạt động và phát cảnh báo StaffNoNBTAPI.
- Theo dõi cập nhật thủ công: Do updateCheck.enabled đang để false, quản trị viên cần tự kiểm tra phiên bản mới của Item-NBT-API mỗi khi nâng cấp phiên bản Purpur/Minecraft.
- bStats.enabled: true là an toàn về bảo mật và không chứa thông tin nhạy cảm, nhưng nếu muốn tối giản kết nối mạng ngoài của server production thì có thể cân nhắc tắt đi.
