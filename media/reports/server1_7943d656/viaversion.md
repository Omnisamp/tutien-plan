# Kênh Báo Cáo Plugin: ViaVersion (server1_7943d656)

- **Mã kênh (Unit ID)**: `viaversion`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ViaVersion-5.12.3-SNAPSHOT.jar`
- **Nhóm chức năng**: Hạ tầng mạng và Tương thích phiên bản (Protocol)
- **Trạng thái**: Hoạt động bình thường nhưng cần chỉnh sửa danh sách chặn phiên bản cho khớp với thông báo yêu cầu 1.21.5 trở lên và đồng bộ ngôn ngữ thông báo kick.

## 1. Vai Trò & Tóm Tắt
Plugin dịch giao thức mạng (ViaVersion-5.12.3-SNAPSHOT.jar) giúp mở rộng và kiểm soát phạm vi phiên bản client Minecraft kết nối vào máy chủ Purpur 1.21.11, đồng thời giới hạn tốc độ gói tin đầu vào.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trên máy chủ Tu Tiên MMORPG chạy lõi Purpur 1.21.11, ViaVersion đóng vai trò tầng dịch giao thức mạng (protocol bridge) cho phép người chơi dùng các phiên bản client khác nhau kết nối ổn định vào cùng một thế giới Tu Tiên, đồng thời cung cấp dữ liệu phiên bản giao thức client (qua send-player-details và UserConnection khi đăng nhập) cho các hệ thống giao diện hiện đại (Native Dialog của LeDatPlatform, GameUI), hệ thống gói tài nguyên (custom model data, item hiển thị) và cơ chế chống spam gói tin (packet-limiter) bảo vệ server khỏi crash client hoặc packet flood khi giao tranh kỹ năng MMORPG.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kiểm tra phiên bản và thông tin máy chủ: check-for-updates: true, send-supported-versions: false, send-player-details: true, send-server-details: true, config-version: 1, init-config-version: 1, migrate-default-config-changes: true.
- Chặn phiên bản client (block-versions): chặn cụ thể 4 phiên bản ["1.20.5", "1.21", "1.21.2", "1.21.4"], block-protocols: [] (trống). Thông báo ngắt kết nối khi bị chặn (block-disconnect-msg): 'Phiên bản Minecraft này không được hỗ trợ. Hãy dùng 1.21.5 trở lên.'. Thông báo khi reload cùng ProtocolLib (reload-disconnect-msg): 'Server reload, please rejoin!'.
- Ghi log gỡ lỗi (logging): log-blocked-joins: false, log-entity-data-errors: true, log-text-component-conversion-errors: false, log-other-conversion-warnings: false, max-error-length: 1500.
- Giới hạn tốc độ gói tin (packet-limiter): đang bật (enabled: true) với ngưỡng max-per-second: 800, kick message 'You are sending too many packets!'; ngưỡng duy trì sustained-max-per-second: 200 trong khoảng sustained-period-seconds: 7 giây và sustained-threshold: 4 giây, kick message 'You are sending too many packets, :('.
- Giới hạn dung lượng gói tin (packet-size-limiter): đang tắt (enabled: false), max-per-second: -1, sustained-max-per-second: -1, sustained-period-seconds: 5, sustained-threshold: 3.
- Đồng bộ kết nối và tương thích đa phiên bản: register-userconnections-on-join: true, hologram-patch: false (hologram-y: -0.96), team-colour-fix: true, fix-infested-block-breaking: true, fix-non-full-blocklight: true, fix-1_14-health-nan: true, serverside-blockconnections: true (blockconnection-method: packet, reduce-blockstorage-memory: false), ignore-long-1_16-channel-names: true, forced-use-1_17-resource-pack: false (resource-pack-1_17-prompt: ''), cache-1_17-light: true, armor-toggle-fix: true, enforce-secure-chat: false, fix-1_21-placement-rotation: true, cancel-swing-in-inventory: true.
- Nhóm tùy chọn 1.9+ trên server 1.8 vẫn giữ nguyên mặc định: prevent-collision: true, auto-team: true, shield-blocking: true, simulate-pt: true, nms-player-ticking: true, bossbar-patch: true, bossbar-anti-flicker: false, use-new-effect-indicator: true, use-new-deathmessages: true, item-cache: true, left-handed-handling: true, cancel-block-sounds: true, use-1_8-hitbox-margin: true.

## 4. Lệnh & Quyền Chính
- Dữ liệu jar_descriptor của ViaVersion-5.12.3-SNAPSHOT.jar (dung lượng 6518457 bytes) gặp lỗi giải nén 'unpack requires a buffer of 32 bytes' nên trường commands là rỗng {} và permissions_count là 0.
- Tệp cấu hình plugins/ViaVersion/config.yml (233 dòng, 13562 bytes) không định nghĩa danh sách lệnh hoặc quyền tùy chỉnh của plugin.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương quay thưởng (crate), tỷ lệ rơi, menu rương GUI, quái vật hay cửa hàng (shop) được cấu hình trong ViaVersion do đây là plugin hạ tầng mạng.
- Ánh xạ tên thế giới trong cấu hình (map-1_16-world-names): overworld là 'minecraft:overworld', nether là 'minecraft:the_nether', end là 'minecraft:the_end'.

## 6. Liên Kết Hệ Sinh Thái Plugin
- ViaBackwards (plugins/ViaBackwards/config.yml): chạy kèm ViaVersion để dịch ngược dữ liệu cho client cũ hơn bản server Purpur 1.21.11, xử lý map-custom-model-data, pass-original-item-name-to-resource-packs, map-display-entities và dialogs-via-chests.
- LeDatPlatform (plugins/LeDatPlatform/config.yml): dựa vào khả năng nhận diện phiên bản client của ViaVersion để quyết định dùng Native Dialog cho client 1.21.7 trở lên hay chuyển sang menu fallback.
- GameUI (plugins/GameUI/config.yml): kiểm tra trường hợp client 1.21.9 hoặc 1.21.10 kết nối qua ViaVersion không vẽ được dialog để chuyển sang giao diện PLAIN hoặc fallbackMessage.
- LeDatClone-Backend (plugins/LeDatClone-Backend/config/integrations.yml): lấy mẫu placeholder '%viaversion_player_protocol_version%' (mode: SAMPLE, fallback: auto-protocol) để đồng bộ thông tin phiên bản giao thức người chơi.
- ProtocolLib (plugins/ProtocolLib): có ảnh hưởng chéo khi reload server vì ViaVersion cấu hình reload-disconnect-msg để đá người chơi nếu reload khi đang dùng chung với ProtocolLib.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Sai lệch logic chặn phiên bản nghiêm trọng: block-versions chỉ liệt kê 4 phiên bản rời rạc ["1.20.5", "1.21", "1.21.2", "1.21.4"], trong khi block-disconnect-msg thông báo 'Phiên bản Minecraft này không được hỗ trợ. Hãy dùng 1.21.5 trở lên.'. Điều này khiến các phiên bản như 1.20.6, 1.21.1, 1.21.3 hoặc nhỏ hơn 1.20.5 vẫn có thể kết nối nếu ViaBackwards hỗ trợ, dễ gây lỗi hiển thị giao diện Tu Tiên, Nexo hoặc Dialog. Cần đổi thành ["<1.21.5"] nếu muốn ép đúng ngưỡng 1.21.5 trở lên.
- Thông báo kick của packet-limiter chưa Việt hóa: trong khi block-disconnect-msg đã dịch sang tiếng Việt, hai thông báo đá người chơi khi vượt quá gói tin ('You are sending too many packets!' và 'You are sending too many packets, :(') vẫn để mặc định tiếng Anh.
- Chưa bật giới hạn kích thước gói tin (packet-size-limiter: enabled: false): dù đã bật packet-limiter theo số lượng (800 pps tức thời, 200 pps duy trì), việc tắt packet-size-limiter làm giảm lớp phòng vệ nếu có client gửi gói tin kích thước lớn bất thường (book/nbt payload lớn).
- Cảnh báo tương thích Anti-Cheat: trong config.yml đang bật fix-1_21-placement-rotation: true và cancel-swing-in-inventory: true, cả hai tùy chọn này đều có ghi chú chính thức có thể gây dương tính giả (false positive) với plugin anti-cheat (server hiện có GrimAC, Matrix, SynapseAiAnticheat), dù tác động chính xảy ra trên server nền cũ hơn 1.21.11.
- Lỗi đọc metadata JAR trong snapshot: tệp ViaVersion-5.12.3-SNAPSHOT.jar (6518457 bytes) bị lỗi 'unpack requires a buffer of 32 bytes' khi trích xuất jar_descriptor, cần kiểm tra lại tệp JAR gốc trên máy chủ nếu nghi ngờ lỗi nén hoặc công cụ đọc zip.
- Log lỗi entity data đang bật (log-entity-data-errors: true): với server Tu Tiên có nhiều thực thể tùy biến (MythicMobs, ModelEngine, FancyNpcs, LeDatCosmetics), nếu có client cũ kết nối qua ViaBackwards, tùy chọn này có thể sinh nhiều dòng log lỗi chuyển đổi entity trên console (giới hạn 1500 ký tự mỗi lỗi).
