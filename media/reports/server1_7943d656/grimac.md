# Kênh Báo Cáo Plugin: GrimAC (server1_7943d656)

- **Mã kênh (Unit ID)**: `grimac`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `grimac-bukkit-2.3.75-1299a2a.jar`
- **Nhóm chức năng**: Anti-Cheat (Chống gian lận di chuyển, chiến đấu và gói tin)
- **Trạng thái**: Đang hoạt động ở chế độ mặc định (Silent Prevention và Logging), chưa tối ưu cho server Tu Tiên / đa anticheat, file database phình to khoảng 127.8 MB

## 1. Vai Trò & Tóm Tắt
GrimAC (grimac-bukkit-2.3.75-1299a2a.jar, dung lượng 13,193,483 bytes) là plugin chống gian lận dựa trên dự đoán vật lý (prediction-based anticheat) trên server Purpur 1.21.11. Toàn bộ 10 file cấu hình YAML trong thư mục plugins/GrimAC đang giữ nguyên mặc định của nhà phát hành (config-flavor V2, config-version 11), chưa Việt hóa và chưa cấu hình lệnh xử phạt tự động. Tuy nhiên, tổng dung lượng thư mục GrimAC đã đạt 127,853,475 bytes (khoảng 127.8 MB), cho thấy plugin đã chạy thời gian dài và ghi rất nhiều dữ liệu lịch sử vi phạm vào cơ sở dữ liệu SQLite.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong server Tu Tiên / MMORPG, GrimAC đóng vai trò lớp bảo vệ vật lý và gói tin giúp đảm bảo công bằng khi PvP, săn boss, leo tháp, di chuyển map và khai thác tài nguyên: ngăn người chơi sử dụng Speed, Fly, Phase (đi xuyên tường), NoFall, Timer (tăng tốc nhịp game), AntiKnockback, NoSlow (vừa ăn hoặc dùng vật phẩm vừa chạy nhanh), Reach (đánh xa bất thường) và đặt block phi vật lý. Với cấu hình hiện tại, GrimAC hoạt động theo cơ chế ngăn chặn âm thầm (kéo giật setback và chặn đòn đánh bất khả thi) kết hợp ghi lịch sử vi phạm, chưa tự động kick hay ban người chơi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kiểm tra vật lý di chuyển (Simulation trong config.yml): threshold 0.001 block, immediate-setback-threshold 0.1, max-advantage 1, max-ceiling 4, setback-decay-multiplier 0.999, setback-violation-threshold 1.
- Kiểm tra đi xuyên khối (Phase): setbackvl 1, decay 0.005.
- Kiểm tra đặt block sai quy tắc: AirLiquidPlace (cancelvl 0), FabricatedPlace (cancelvl 5), FarPlace (cancelvl 5), PositionPlace (cancelvl 5), RotationPlace (cancelvl 5).
- Kiểm tra NoSlow và sử dụng vật phẩm: threshold 0.001, setbackvl 5, decay 0.05; bật reset-item-usage-on-item-update, reset-item-usage-on-attack, reset-item-usage-on-slot-change và reset-item-usage-on-item-use (tất cả đều true).
- Kiểm tra Knockback và Explosion: Knockback đặt threshold 0.001, immediate-setback-threshold 0.1, max-advantage 1, max-ceiling 4; Explosion đặt threshold 0.001, setbackvl 3.
- Kiểm tra Timer (cân bằng thời gian gói tin): TimerA (setbackvl 10, drift 120 ms), TimerLimit (ping-abuse-limit-threshold 1000 ms), NegativeTimer (drift 1200 ms), VehicleTimer (setbackvl 10).
- Kiểm tra tầm đánh Reach: threshold 0.0005, bật block-impossible-hits: true để chặn đòn đánh bất khả thi, tắt enable-post-packet: false.
- Kiểm tra client và exploit: cấm các phiên bản Forge 1.18.2 đến 1.19.3 có sẵn Reach hack (disconnect-blacklisted-forge-versions: true), hủy gói tin di chuyển trùng lặp (cancel-duplicate-packet: true), kick nếu timeout giao dịch quá 60 giây (max-transaction-time: 60) hoặc spam gói tin quá 100 gói/giây (packet-spam-threshold: 100).
- Cấu hình Elytra và Ghostblock: allow-sprint-jumping-when-using-elytra: true, allow-building-on-ghostblocks: true, distance-to-check-if-ghostblocks: 2, max-ping-out-of-flying: 1000, max-ping-firework-boost: 1000.
- Bộ lọc client-brand (không spam thông báo cho operator): bỏ qua vanilla, fabric, quilt, lunarclient (fabric/forge), Feather Fabric, labymod; bật alerts.print-to-console: true.
- Hệ thống xử phạt (punishments.yml): 9 nhóm check (Simulation, Knockback, Post, BadPackets, Reach, Hitboxes, Misc, Combat, Autoclicker) đều đặt remove-violations-after: 300 giây. Tất cả chỉ chạy [log] từ ngưỡng 1:1, [alert], [webhook], [proxy]; không có bất kỳ lệnh kick hay ban nào.
- Hệ thống lưu trữ (database.yml và databases/sqlite.yml): dùng SQLite cục bộ tại data/history.v1.db cho violation, session, player-identity, setting (blob để none). Bật chế độ WAL, synchronous NORMAL, cache-pages 10000 (khoảng 40 MB), ring-buffer queue-capacity 16384, retention session 90 ngày và violation 365 ngày.

## 4. Lệnh & Quyền Chính
- /grim alerts - Bật hoặc tắt nhận thông báo vi phạm trong game.
- /grim brands - Bật hoặc tắt thông báo client brand khi người chơi tham gia.
- /grim profile <player> - Xem ping, phiên bản, client brand, độ nhạy chuột và trạng thái FastMath của người chơi.
- /grim help - Hiển thị danh sách lệnh trợ giúp.
- /grim debug <player> - Bật đầu ra dự đoán di chuyển cho nhà phát triển.
- /grim perf - Xem thời gian xử lý trung bình (ms/prediction).
- /grim reload - Tải lại cấu hình plugin.
- /grim spectate <player> và /grim stopspectating - Theo dõi người chơi nghi vấn và quay lại vị trí cũ.
- /grim verbose - Xem toàn bộ cờ vi phạm theo thời gian thực không qua bộ đệm.
- /grim log [0-255] - Tải lên log debug cho các cờ dự đoán.
- /grim history <player> [page <N>] - Xem danh sách các phiên chơi và số lần vi phạm (mặc định 15 mục mỗi trang).
- /grim history <player> session <N|latest> [page <N>] [-d] [-v] - Xem chi tiết vi phạm trong một phiên cụ thể.
- Quyền ghi nhận trong config.yml: grim.spectator (ẩn người theo dõi khi cấu hình spectators). Lưu ý: quá trình đọc descriptor từ file JAR bị lỗi 'unpack requires a buffer of 32 bytes' nên danh sách quyền đầy đủ trong plugin.yml chưa trích xuất được.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương, shop, quái, tỷ lệ: Không áp dụng (GrimAC là plugin anticheat, không quản lý vật phẩm, rương, quái hay tỷ lệ drop).
- Menu GUI: Không có Chest GUI. Các giao diện thông tin (/grim history, /grim profile, /grim spectate) sử dụng văn bản chat MiniMessage có hỗ trợ hover và click.
- Thế giới áp dụng (spectators.allowed-worlds): Cấu hình danh sách [""] (rỗng), tức là áp dụng trên toàn bộ các thế giới của server.
- Ngôn ngữ thông báo (messages.yml): 100% tiếng Anh mặc định, chưa được Việt hóa theo bối cảnh server Tu Tiên.

## 6. Liên Kết Hệ Sinh Thái Plugin
- LuckPerms: GrimAC sử dụng event hook của LuckPerms để cập nhật quyền khi người chơi vào server hoặc reload (update-permission-ticks đặt -1).
- Chạy song song với nhiều anticheat khác: server1_7943d656 đang cài đồng thời GrimAC, Matrix, SynapseAiAnticheat và IllegalStack. Cấu hình disable-pong-cancelling đang đặt false, có thể xung đột xử lý gói tin Pong với anticheat hoặc packet limiter khác.
- Proxy (BungeeGuard, LeDatNetwork-Backend): GrimAC có tính năng chia sẻ cảnh báo qua proxy (alerts.proxy.send và receive), nhưng cả hai đang tắt (false) dù punishments.yml vẫn có hành động [proxy].
- Discord Webhook: discord.yml đang đặt enabled: false và webhook rỗng, nên các hành động [webhook] trong punishments.yml không hoạt động.
- Tương tác với plugin gameplay và bridge trên server (TuTienCore, TuTienForge, MMOCore, MMOItems, MMOPower, MythicMobs, Nexo, ModelEngine, GSit, ViaVersion, ViaBackwards, floodgate): không có cấu hình hook hoặc ngoại lệ riêng trong GrimAC; disable-default-resync-handler đang đặt false có nguy cơ ghi đè fake block do plugin tạo bằng packet.
- Các backend dự phòng (mysql.yml, postgres.yml, mongo.yml, redis.yml): chỉ là file cấu hình mặc định chưa được định tuyến sử dụng trong database.yml.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chồng chéo 3 anticheat cùng lúc: server đang chạy đồng thời GrimAC, Matrix và SynapseAiAnticheat (kèm IllegalStack). Việc chạy nhiều anticheat xử lý chung luồng gói tin di chuyển và chiến đấu dễ gây xung đột setback kép (giật người chơi liên tục), tăng tải CPU và xung đột Pong packet khi disable-pong-cancelling đang đặt false.
- Nguy cơ false positive cao với cơ chế Tu Tiên / MMORPG và Bedrock: các kỹ năng dịch chuyển nhanh, lướt, bay, đẩy lùi của TuTienCore, MMOCore, MMOPower, MythicMobs hoặc thao tác từ người chơi Bedrock qua floodgate rất dễ bị GrimAC phạt nhầm vào các check Simulation, Knockback, NoSlow, Timer và Reach do ngưỡng mặc định rất chặt (threshold 0.001 và 0.0005) và chưa có cơ chế miễn trừ.
- Xung đột đồng bộ block ảo: disable-default-resync-handler đang đặt false. Các plugin như Nexo, ModelEngine hoặc plugin tạo khối ảo qua packet có thể bị GrimAC gửi block thật để resync và ghi đè lên hình ảnh ảo.
- Database SQLite phình to tới ~127.8 MB: tất cả 9 nhóm trong punishments.yml đều đặt '1:1 [log]' (mỗi cờ đơn lẻ đều ghi DB) kết hợp thời gian lưu trữ violation lên tới 365 ngày (retention.violation.max-age-days: 365). Điều này tạo áp lực I/O đĩa và tăng kích thước bản sao lưu. Ngoài ra database.server-name vẫn để mặc định là 'ChangeMe'.
- Thiếu hình phạt và gây nhiễu cảnh báo: punishments.yml không có bất kỳ lệnh kick hay ban nào, nên người chơi gian lận vẫn ở lại server dù bị kéo giật. Riêng nhóm Reach đặt '1:1 [alert]' sẽ gửi thông báo liên tục cho admin và console (alerts.print-to-console: true) ngay khi phát hiện vi phạm đầu tiên.
- Cảnh báo [webhook] và [proxy] trong punishments.yml bị vô hiệu: discord.yml đặt enabled: false và config.yml đặt alerts.proxy.send: false, nên các dòng cấu hình gửi webhook và proxy hiện không có tác dụng.
- Lỗi đọc JAR descriptor khi kiểm tra tự động: grimac-bukkit-2.3.75-1299a2a.jar gặp lỗi 'unpack requires a buffer of 32 bytes' khi quét metadata, cần kiểm tra lại tính toàn vẹn file JAR trên server.
- Ngôn ngữ chưa đồng bộ và tính năng tải log ngoài: messages.yml hoàn toàn là tiếng Anh mặc định, và lệnh /grim log cho phép upload log debug ra dịch vụ bên ngoài cần được kiểm soát quyền chặt chẽ.
