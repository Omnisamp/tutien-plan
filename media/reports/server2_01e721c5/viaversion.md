# Kênh Báo Cáo Plugin: ViaVersion (server2_01e721c5)

- **Mã kênh (Unit ID)**: `viaversion`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ViaVersion-5.12.3-SNAPSHOT.jar`
- **Nhóm chức năng**: Hạ tầng Mạng, Giao thức và Tương thích Phiên bản
- **Trạng thái**: Đang hoạt động với cấu hình mặc định nguyên bản, chưa tinh chỉnh cho hệ sinh thái Purpur 1.21.11, TuTien và chuỗi bảo mật ExploitFixer, LPX, Matrix.

## 1. Vai Trò & Tóm Tắt
ViaVersion (phiên bản 5.12.3-SNAPSHOT) là plugin dịch giao thức mạng đa phiên bản trên server Purpur 1.21.11, phối hợp với ViaBackwards để mở rộng khả năng kết nối cho nhiều phiên bản client Java, cung cấp dữ liệu phiên bản client cho các plugin khác và lọc spam gói tin ở tầng mạng.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong hệ thống TuTien Skyblock chạy trên Purpur 1.21.11, ViaVersion đóng vai trò lớp dịch giao thức mạng giúp người chơi dùng các phiên bản Minecraft Java khác nhau (kết hợp với ViaBackwards cho client cũ hơn 1.21.11) vẫn có thể kết nối, di chuyển, mở menu rương, xem vật phẩm custom và tham gia gameplay đảo Skyblock mà không bị từ chối ở bước đăng nhập. Đồng thời, plugin cung cấp thông tin phiên bản client qua plugin message và placeholder cho các hệ thống UI và tính năng khác trên server (như LeDatPlatform chọn chế độ Native Dialog hay menu rương dự phòng) và đóng vai trò lớp giới hạn tần suất gói tin sơ cấp chống spam packet từ client.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thông tin phiên bản và tệp cấu hình: chạy ViaVersion-5.12.3-SNAPSHOT.jar (6.519.553 bytes) cùng 1 tệp cấu hình duy nhất tại plugins/ViaVersion/config.yml (13.489 bytes, config-version: 1, migrate-default-config-changes: true, check-for-updates: true).
- Chính sách phiên bản và kết nối: block-versions: [] và block-protocols: [] (không chặn bất kỳ phiên bản Minecraft nào), send-supported-versions: false, send-player-details: true, send-server-details: true, register-userconnections-on-join: true.
- Thông báo ngắt kết nối hệ thống: block-disconnect-msg đặt là "You are using an unsupported Minecraft version!", reload-disconnect-msg đặt là "Server reload, please rejoin!".
- Giới hạn gói tin chống spam (packet-limiter): đang bật (enabled: true), giới hạn tức thời max-per-second: 2000 (thông báo "You are sending too many packets!"), giới hạn duy trì sustained-max-per-second: 500 trong sustained-period-seconds: 7 giây với ngưỡng sustained-threshold: 4 giây (thông báo "You are sending too many packets, :(").
- Giới hạn kích thước gói tin (packet-size-limiter): đang tắt (enabled: false, max-per-second: -1, sustained-max-per-second: -1).
- Ghi log lỗi (logging): log-entity-data-errors: true, max-error-length: 1500, trong khi log-blocked-joins, log-text-component-conversion-errors và log-other-conversion-warnings đều đặt false.
- Tương thích đa phiên bản: bật serverside-blockconnections: true (blockconnection-method: packet, reduce-blockstorage-memory: false), team-colour-fix: true, fix-infested-block-breaking: true, fix-non-full-blocklight: true, fix-1_14-health-nan: true, ignore-long-1_16-channel-names: true, cache-1_17-light: true, armor-toggle-fix: true, fix-1_21-placement-rotation: true, cancel-swing-in-inventory: true. Tắt enforce-secure-chat: false, hologram-patch: false (hologram-y: -0.96), forced-use-1_17-resource-pack: false, backup-nested-items: false, handle-invalid-item-count: false, hide-scoreboard-numbers: false.
- Các tùy chọn dành cho client 1.9+ trên server 1.8: prevent-collision: true, auto-team: true, shield-blocking: true, simulate-pt: true, nms-player-ticking: true, bossbar-patch: true, use-new-effect-indicator: true, use-new-deathmessages: true, item-cache: true, left-handed-handling: true, cancel-block-sounds: true, use-1_8-hitbox-margin: true.

## 4. Lệnh & Quyền Chính
- Không trích xuất được danh sách lệnh và quyền từ ViaVersion-5.12.3-SNAPSHOT.jar do công cụ quét gặp lỗi "unpack requires a buffer of 32 bytes" khi đọc mô tả bên trong JAR.
- Trong tệp plugins/ViaVersion/config.yml không khai báo cấu hình lệnh hay node quyền cụ thể nào.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- ViaVersion là plugin hạ tầng giao thức mạng nên không định nghĩa vật phẩm, rương, menu GUI, quái vật hay shop riêng.
- Trong plugins/ViaVersion/config.yml chỉ có bảng ánh xạ 3 chiều không gian vanilla mặc định tại mục map-1_16-world-names: overworld (minecraft:overworld), nether (minecraft:the_nether), end (minecraft:the_end), không khai báo tên thế giới Skyblock hay phó bản tùy chỉnh nào.
- Các chuỗi giao diện duy nhất nằm trong config.yml là thông báo ngắt kết nối: "You are using an unsupported Minecraft version!", "Server reload, please rejoin!", "You are sending too many packets!", "You are sending too many packets, :(", "You are sending too large packets!", "You are sending too large packets, :(".

## 6. Liên Kết Hệ Sinh Thái Plugin
- ViaBackwards (plugins/ViaBackwards/config.yml): hoạt động cùng ViaVersion để hỗ trợ ngược cho client cũ hơn vào server Purpur 1.21.11, bật sẵn pass-original-item-name-to-resource-packs: true, add-custom-enchants-into-lore: true, fix-formatted-inventory-titles: true và handle-pings-as-inv-acknowledgements: true.
- LeDatPlatform (plugins/LeDatPlatform/config.yml): sử dụng cơ chế nhận diện phiên bản client khi có ViaVersion để phân luồng người chơi từ 1.21.7 trở lên dùng Native Dialog và chuyển client cũ hơn về menu rương dự phòng 27 ô.
- LeDatClone-Backend (plugins/LeDatClone-Backend/config/integrations.yml): tham chiếu placeholder %viaversion_player_protocol_version% để lấy mã giao thức phiên bản của người chơi.
- ExploitFixer (plugins/ExploitFixer/modules/item-analysis.yml): mô-đun meta đang bật (enabled: true, kick: true, vls: 25) có ghi chú cảnh báo xung đột trực tiếp với ViaVersion và LPX do kiểm tra metadata vật phẩm rất nhạy cảm.
- LibsDisguises (plugins/LibsDisguises/configs/protocol.yml): điều chỉnh cơ chế gửi gói tin tablist để hiển thị skin người chơi tùy thuộc vào việc có cài ViaBackwards đi kèm ViaVersion hay không.
- PlugManX (plugins/PlugManX/config.yml): đã đưa cả ViaVersion và ViaBackwards vào danh sách ignored-plugins để ngăn lệnh reload nóng gây treo hoặc kick người chơi.
- ProtocolLib, Geyser-Spigot và floodgate: chạy song song trên cùng server. ViaVersion có cấu hình reload-disconnect-msg riêng cho trường hợp dùng chung với ProtocolLib, còn Geyser-Spigot và Floodgate xử lý phía client Bedrock.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro cao - Xung đột ExploitFixer item-analysis.meta: ExploitFixer đang bật meta.enabled: true và kick: true (25 VLs) dù chính tệp cấu hình của nó cảnh báo xung đột mạnh với ViaVersion và LPX. Khi client khác phiên bản 1.21.11 tương tác vật phẩm nhiều component hoặc lore của MMOItems, Nexo hoặc các plugin TuTien và Turtle, quá trình chuyển đổi dữ liệu item của ViaVersion và ViaBackwards dễ bị bắt nhầm và kick oan người chơi.
- Rủi ro trung bình - Chưa giới hạn phiên bản tối thiểu và đang tắt packet-size-limiter: block-versions: [] cho phép mọi phiên bản mà ViaVersion và ViaBackwards hỗ trợ vào server, trong khi LeDatPlatform yêu cầu tối thiểu 1.21.7 cho Native Dialog và server dùng nhiều tính năng resource pack Nexo, DialogEngine. Ngoài ra packet-size-limiter đang tắt (enabled: false) và max-per-second: 2000 của packet-limiter khá rộng so với mức trung bình 20-90 gói mỗi giây của client.
- Rủi ro trung bình - Tính tương thích với anti-cheat: Các tùy chọn fix-1_21-placement-rotation: true và cancel-swing-in-inventory: true được chính config ViaVersion cảnh báo có thể gây báo lỗi giả cho anti-cheat (server đang chạy đồng thời Matrix, TurtleAC, LPX). Cần rà soát vì đây là các bản vá dành cho phiên bản server cũ hơn 1.21.11.
- Hiệu năng và rác cấu hình - Bản sao dư thừa và các cờ 1.8 không cần thiết: Tồn tại tệp trùng lặp tại plugins/VoidGen/ViaVersion/config.yml cần xóa bỏ để tránh nhầm lẫn. Mục serverside-blockconnections: true (reduce-blockstorage-memory: false) và nhiều cờ dành cho server 1.8 đang bật mặc định dù server gốc đã là Purpur 1.21.11.
- Thiếu bản địa hóa và khoảng trống dữ liệu JAR: Các thông báo kick của ViaVersion đều để tiếng Anh mặc định (bao gồm ":(" ở sustained-kick-message). Ngoài ra bộ quét JAR không đọc được metadata của ViaVersion-5.12.3-SNAPSHOT.jar và vì server bật bungeecord: true (spigot.yml) cùng velocity.online-mode: true (paper-global.yml), cần kiểm tra thêm xem proxy phía trước có đang cài ViaVersion trùng lặp hay không.
