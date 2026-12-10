# Kênh Báo Cáo Plugin: packetevents-spigot (server2_01e721c5)

- **Mã kênh (Unit ID)**: `packetevents-spigot`
- **Loại**: `jar_only` | **JAR**: `packetevents-spigot-2.12.0.jar`
- **Nhóm chức năng**: Thư viện hạ tầng mạng (Packet API / Protocol Library)
- **Trạng thái**: Đã cài file JAR (plugins/packetevents-spigot-2.12.0.jar, 5.723.413 bytes), dạng jar_only, không có thư mục cấu hình trong snapshot và lỗi đọc jar_descriptor.

## 1. Vai Trò & Tóm Tắt
Trên server2_01e721c5 (MC 1.21.11, version_history.json ghi nhận 1.21.11-170-4ca6916), packetevents-spigot được cài đặt dưới dạng file JAR độc lập plugins/packetevents-spigot-2.12.0.jar với dung lượng 5.723.413 bytes (khoảng 5,46 MB). Theo dữ liệu snapshot, plugin thuộc loại jar_only và không có thư mục cấu hình trong /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/ (cả packetevents-spigot lẫn PacketEvents đều không xuất hiện trong plugin_dirs_all của snapshot_index.json). Do quá trình trích xuất jar_descriptor bị lỗi unpack requires a buffer of 32 bytes trên toàn bộ 132 file JAR của snapshot, hệ thống chưa đọc được descriptor nội bộ của file JAR này. Về mặt kỹ thuật, PacketEvents là thư viện API xử lý gói tin (packet) tầng Netty cho Spigot/Paper/Purpur, giúp các plugin khác đọc, chặn, chỉnh sửa hoặc gửi gói tin client-server đa phiên bản mà không cần phụ thuộc trực tiếp vào NMS.

## 2. Dùng Cho Việc Gì Trong Gameplay
Bản thân packetevents-spigot không tạo ra vật phẩm, rương quay, menu, NPC, quái vật, thế giới hay cửa hàng riêng trong gameplay, mà đóng vai trò hạ tầng truyền tải gói tin ngầm cho các hệ thống hiển thị và chống exploit trên server TuTien Skyblock. Cụ thể trên server2_01e721c5, hạ tầng PacketEvents phục vụ gián tiếp cho trải nghiệm người chơi ở các mảng: hiển thị hologram trên rương quay (ExcellentCrates yêu cầu PacketEvents hoặc ProtocolLib cho tính năng Holograms đang bật), hệ thống trồng linh thảo 3D (TurtleGarden và TuTienAncient/linh-thao kiểm tra PacketEvents cùng ModelEngine), bảo mật chống gói tin crash/exploit tầng Netty (LPX tham chiếu chuẩn gói tin của PacketEvents), và bù trừ tương thích hiển thị danh sách người chơi trên TAB (compensate-for-packetevents-bug: true). Các plugin khác như TurtleQuest (đang dùng mode: internal) hay LeDatClone-Backend (đang dùng mode: REAL_PLAYER) mới chỉ có cấu hình dự phòng cho PacketEvents chứ chưa bật dùng trực tiếp.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không có thư mục cấu hình hoặc file YAML riêng của packetevents-spigot trong snapshot (/root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/packetevents-spigot không tồn tại; plugin_dirs_all trong snapshot_index.json không ghi nhận thư mục PacketEvents).
- Trạng thái trích xuất là jar_only với file duy nhất plugins/packetevents-spigot-2.12.0.jar (kích thước 5.723.413 bytes).
- Các trường descriptor_type, name, version, main, description, authors, depend, softdepend đều trả về null hoặc rỗng do lỗi đọc header file nén: unpack requires a buffer of 32 bytes.
- Mục config_excerpts và special_summary đều rỗng, nên không ghi nhận tham số cấu hình tùy chỉnh nào cho riêng plugin này từ dữ liệu snapshot.

## 4. Lệnh & Quyền Chính
- Dữ liệu jar_descriptor trả về commands: {} và permissions_count: 0 do quá trình đọc descriptor từ JAR gặp lỗi (unpack requires a buffer of 32 bytes).
- Không có file cấu hình hoặc plugin.yml được giải nén trong snapshot để xác nhận danh sách lệnh hay permission nội bộ của packetevents-spigot.
- Ghi nhận gián tiếp từ plugin khác: file plugins/LibsDisguises/Translations/messages.yml có liệt kê lệnh /libsdisguises updatepacketevents dùng để cập nhật PacketEvents khi cần.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crate), tỷ lệ rơi, menu GUI, quái vật (mob), thế giới (world) hay cửa hàng (shop) nào được cấu hình trong packetevents-spigot, vì đây là thư viện API xử lý gói tin mạng (packet library), không phải plugin tạo nội dung gameplay.
- Dữ liệu sample_files và config_excerpts đều rỗng nên không có danh sách item hoặc cấu hình giao diện riêng nào để liệt kê.

## 6. Liên Kết Hệ Sinh Thái Plugin
- ExcellentCrates (plugins/ExcellentCrates/config.yml): mục Holograms.Enabled đang đặt true; chú thích cấu hình nêu rõ tính năng hologram yêu cầu packetevents hoặc ProtocolLib để hoạt động.
- TurtleGarden (plugins/TurtleGarden/config.yml): thông báo lỗi messages.unavailable nhắc kiểm tra ModelEngine, PacketEvents, FAWE và TurtleCore khi hệ thống linh thảo chưa sẵn sàng.
- TuTienAncient (plugins/TuTienAncient/linh-thao/config.yml): thông báo lỗi messages.unavailable nhắc kiểm tra ModelEngine, PacketEvents và SuperiorSkyblock2 cho hệ thống linh thảo trên đảo.
- TAB (plugins/TAB/config.yml): đang bật tùy chọn compensate-for-packetevents-bug: true để tự bù trừ lỗi tương thích gói tin với PacketEvents (trong file config copy.yml giá trị này từng đặt false).
- LPX (plugins/LPX/config.yml): sử dụng ánh xạ tên thành phần item và loại gói tin theo chuẩn PacketEvents (tham chiếu ComponentTypes.java và PacketType.java của retrooper/packetevents) cho bộ lọc anti-exploit item và danh sách heavy-ignored-packets.
- LibsDisguises (plugins/LibsDisguises/configs/libsdisguises.yml): cấu hình NeverUpdatePacketEvents: false, cho phép cơ chế kiểm soát/cập nhật PacketEvents đi kèm khi cần.
- TurtleQuest (plugins/TurtleQuest/general.yml): mục packet-magic.enabled là true nhưng đang đặt mode: internal thay vì mode: packetevents (chỉ ở trạng thái tùy chọn dự phòng).
- LeDatClone-Backend (plugins/LeDatClone-Backend/config/modes/display-only.yml và messages.yml): có chế độ DISPLAY_ONLY yêu cầu PacketEvents để gom gói tin ADD/REMOVE player-list theo batch (add-remove-batch-size: 128), nhưng config.yml hiện tại đang chạy mode: REAL_PLAYER nên chưa kích hoạt nhánh PacketEvents này.
- ProtocolLib (plugins/ProtocolLib.jar và plugins/ProtocolLib/config.yml): cùng tồn tại song song với packetevents-spigot-2.12.0.jar trên server; hai thư viện cùng can thiệp gói tin mạng cần lưu ý thứ tự hook Netty pipeline.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu thư mục cấu hình PacketEvents trong snapshot: server có plugins/packetevents-spigot-2.12.0.jar nhưng không có thư mục plugins/PacketEvents hay plugins/packetevents-spigot trong plugin_dirs_all. Cần kiểm tra trực tiếp trên server xem plugin có khởi động thành công để sinh file cấu hình hay bị lỗi nạp/bị bỏ qua khi lấy snapshot.
- Lỗi đọc descriptor trên toàn bộ snapshot JAR: jar_descriptor báo lỗi unpack requires a buffer of 32 bytes (xảy ra trên cả 132 file JAR trong snapshot_index.json), khiến quá trình audit tự động không đọc được plugin.yml/paper-plugin.yml, danh sách depend/softdepend, lệnh và quyền thực tế.
- Rủi ro xung đột khi chạy song song hai thư viện packet (packetevents-spigot-2.12.0.jar và ProtocolLib.jar): việc nạp đồng thời hai plugin cùng hook vào Netty channel pipeline trên nền tảng 1.21.11 làm tăng chi phí xử lý mỗi gói tin, dễ phát sinh xung đột thứ tự handler hoặc lỗi với các plugin lọc gói tin như LPX, ExploitFixer và TurtleAC.
- Rủi ro lệ thuộc chuỗi khi khởi động: cả TurtleGarden và TuTienAncient (linh-thao) đều gắn trạng thái sẵn sàng với PacketEvents cùng ModelEngine; nếu PacketEvents 2.12.0 gặp lỗi tương thích trên MC 1.21.11 (1.21.11-170-4ca6916), tính năng linh thảo và hologram của ExcellentCrates có thể ngừng hoạt động.
- Dấu hiệu cần theo dõi tương thích: TAB đang phải bật compensate-for-packetevents-bug: true để vá lỗi tương thích; ngoài ra trên server còn có TurtlePacketDisplays.jar (cũng không có thư mục cấu hình trong snapshot) nên cần đối chiếu log khởi động thực tế để kiểm tra tải và lỗi Netty injection.
- Khuyến nghị kiểm tra thực địa: kiểm tra logs/latest.log lúc server khởi động để xác nhận PacketEvents 2.12.0 hỗ trợ đầy đủ giao thức MC 1.21.11 không báo cảnh báo hay injection failure, đồng thời rà soát lại xem có cần duy trì cả ProtocolLib lẫn PacketEvents hay không.
