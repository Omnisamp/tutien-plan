# Kênh Báo Cáo Plugin: item-nbt-api-plugin (server1_7943d656)

- **Mã kênh (Unit ID)**: `item-nbt-api-plugin`
- **Loại**: `jar_only` | **JAR**: `item-nbt-api-plugin-2.16.1.jar`
- **Nhóm chức năng**: Thư viện nền tảng và API đọc ghi dữ liệu NBT (Library / Core Dependency Plugin)
- **Trạng thái**: Đã cài đặt (item-nbt-api-plugin-2.16.1.jar kèm thư mục plugins/NBTAPI/config.yml), chỉ cấu hình mặc định tối giản và không thể xác minh plugin.yml từ xa do lỗi giải nén buffer 32 bytes.

## 1. Vai Trò & Tóm Tắt
Plugin thư viện API cung cấp khả năng đọc ghi NBT (item-nbt-api-plugin-2.16.1.jar, kích thước 268496 bytes, thư mục cấu hình thực tế plugins/NBTAPI/). Trong snapshot server1_7943d656, plugin này được xếp nhầm thành jar_only do lỗi trích xuất metadata JAR và thực tế không chứa cấu hình gameplay riêng.

## 2. Dùng Cho Việc Gì Trong Gameplay
item-nbt-api-plugin (thư mục dữ liệu thực tế là plugins/NBTAPI/) là plugin thư viện cung cấp API để đọc, ghi và thao tác dữ liệu NBT/Data Component trên vật phẩm, thực thể và khối cho các plugin khác trên server. Trong gameplay Tu Tiên MMORPG, plugin này không trực tiếp tạo ra tính năng cho người chơi mà đóng vai trò hạ tầng hỗ trợ các plugin chống khai thác lỗi vật phẩm như IllegalStack (kiểm tra shulker hợp lệ, ngăn xếp chồng shulker lỗi) hoặc các plugin cần truy cập NBT an toàn theo phiên bản Minecraft.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File plugins/NBTAPI/config.yml (78 bytes) chỉ có 3 thiết lập vận hành cơ bản.
- bStats.enabled: true - bật tính năng gửi dữ liệu thống kê ẩn danh về hệ thống bStats.
- updateCheck.enabled: false - tắt kiểm tra phiên bản mới khi khởi động server, giúp tránh lỗi mạng hoặc thông báo thừa trên console.
- silentquickstart: false - giữ nguyên thông báo trạng thái khởi động nhanh của NBTAPI trên console khi server bắt đầu chạy.

## 4. Lệnh & Quyền Chính
- Không trích xuất được danh sách lệnh và quyền từ item-nbt-api-plugin-2.16.1.jar do lỗi đọc header/descriptor của file JAR (unpack requires a buffer of 32 bytes, commands rỗng, permissions_count bằng 0).
- Trong thư mục plugins/NBTAPI/ chỉ có file config.yml, không có file cấu hình lệnh hay phân quyền nào được khai báo.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương (crates), tỷ lệ (rates), menu GUI, lệnh người chơi, quái vật, shop hay thế giới nào được cấu hình trong plugins/NBTAPI/. Dữ liệu chỉ gồm duy nhất file plugins/NBTAPI/config.yml.

## 6. Liên Kết Hệ Sinh Thái Plugin
- IllegalStack (IllegalStack-2.9.12a.jar): trong plugins/IllegalStack/messages.yml có thông báo StaffNoNBTAPI cảnh báo thiếu NBT-Api cho một số cơ chế bảo vệ, trong khi plugins/IllegalStack/config.yml đang bật PreventNestedShulkers, BlockCMIShulkerStacking, CheckGroundForBadShulkerAtLogin và DestroyInvalidShulkers.
- SkBee (SkBee-3.19.0.jar): trong plugins/SkBee/config.yml có mục cấu hình cho NBT-API gồm allow-nbt-force-load-unknown-version: false, allow-unsafe-nbt-operations: false, elements.nbt: true và nbt-events, tuy nhiên trong plugins/Skript/scripts/ không phát hiện script .sk nào sử dụng cú pháp nbt hay compound.
- Các plugin gameplay Tu Tiên khác có thao tác NBT như TuTienForge (đọc MMOITEMS_TIER), EpicCraftCustom (CheckNBTTag), MMOItems (CUSTOM_NBT), LeDatRecombobulator (unsafe-nbt-tags) nhưng không có dữ liệu cấu hình nào chỉ ra chúng bắt buộc gọi qua plugin NBTAPI độc lập thay vì API nội bộ hoặc thư viện tích hợp sẵn.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất metadata JAR: trong dữ liệu đầu vào và snapshot_index.json, item-nbt-api-plugin-2.16.1.jar bị lỗi unpack requires a buffer of 32 bytes (toàn bộ 86 file JAR trong snapshot đều gặp lỗi này), khiến descriptor_type, name, version, main, depend, softdepend, commands đều rỗng. Vì vậy pipeline audit đã gán nhầm trạng thái jar_only dù thực tế server vẫn có thư mục plugins/NBTAPI/ với file config.yml.
- Rủi ro tương thích phiên bản Minecraft 1.21.11: server đang chạy Purpur 1.21.11 (1.21.11-2568-f57bd86). Từ 1.20.5 trở lên, Minecraft đã chuyển từ item NBT truyền thống sang Item Data Components. Nếu phiên bản item-nbt-api-plugin 2.16.1 không hỗ trợ đầy đủ mapping của 1.21.11, các plugin phụ thuộc vào nó có thể báo lỗi không nhận diện được phiên bản MC hoặc không kiểm tra được NBT khi khởi động. Cần kiểm tra log khởi động thực tế xem NBTAPI có nhận diện đúng 1.21.11 hay không.
- Khả năng dư thừa plugin (cần xác minh): do không đọc được depend/softdepend từ 86 file JAR, chưa có bằng chứng chắc chắn ngoài tham chiếu cảnh báo trong IllegalStack/messages.yml. Trong khi đó SkBee 3.19.0 thường đã tích hợp sẵn NBT-API và các script trong Skript/scripts/ cũng không dùng cú pháp NBT. Cần kiểm tra log server khi bật để xác định có plugin nào thực sự hook vào NBTAPI hay không.
- Tình trạng bật updateCheck: false là hợp lý cho môi trường production để tránh request mạng không cần thiết, tuy nhiên nên tắt bStats.enabled về false nếu muốn giảm thiểu kết nối ra ngoài hoặc tối ưu nhẹ khi khởi động.
