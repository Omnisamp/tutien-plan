# Kênh Báo Cáo Plugin: RPEngine (server2_01e721c5)

- **Mã kênh (Unit ID)**: `rpengine`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `RPEngine-0.2.88.jar`
- **Nhóm chức năng**: Resource Pack - Model - VFX - Emote - Custom Content Engine
- **Trạng thái**: Dư thừa - Chưa cấu hình (Installed nhưng chưa kích hoạt trong gameplay, dữ liệu nội dung rỗng)

## 1. Vai Trò & Tóm Tắt
RPEngine (RPEngine-0.2.88.jar, kích thước 3.85 MB, config-version 9) đang ở trạng thái mặc định và chưa được sử dụng trong gameplay thực tế trên server2_01e721c5. Tất cả file dữ liệu (emotes, liquids, rigs, text effects) đều rỗng và chức năng host/gửi resource pack đều đang tắt.

## 2. Dùng Cho Việc Gì Trong Gameplay
RPEngine là một engine quản lý resource pack và nội dung mở rộng tổng hợp (model 3D, phương tiện, emote, hiệu ứng VFX, chat icon, text effect, chất lỏng tùy biến, dialog, shader và gộp pack). Tuy nhiên, trên server2_01e721c5, plugin này hiện không phục vụ bất kỳ tính năng gameplay nào cho người chơi vì toàn bộ dữ liệu nội dung đều rỗng và các cơ chế host, gửi pack, emote, chat icon đều đang tắt. Nexo và ModelEngine mới là các plugin đang gánh vai trò resource pack và model thực tế cho hệ thống Tu Tiên Skyblock.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chế độ host và phân phối resource pack đang tắt hoàn toàn: host.mode là none, host.port là 8181, public-address là http://127.0.0.1:8181, fallback-on-download-failure là false, distribution.mode là content.
- Tự động gửi pack cho người chơi đang tắt: send.before-join là false, send.on-join là false, send.on-reload là false, delay là 0, prompt.message rỗng và prompt.force là false, default-bundle là main.
- Đồng bộ và chỉnh sửa trực tuyến qua resourcepack.ai đang tắt: sync.url là wss://sync.resourcepack.ai/connect với server-token rỗng, edit.enabled là false, edit.url và distribution.api-url trỏ tới https://studio.resourcepack.ai.
- Nén và gộp resource pack đang tắt: pack.description là RP Engine, pack.packsquash.enabled là false, pack.merge rỗng, shaders.merge là false, shaders.notify-players là false, proxy.enabled là false.
- Vật phẩm và block: items.vanilla-recipes là false, blocks.tripwire-frozen là auto. Không có file định nghĩa vật phẩm hay công thức nào trong thư mục plugin.
- Phương tiện và ghế ngồi (vehicles và models): models.seat-offset là 0.0, vehicles.seat-offset là 0.0, vehicles.seat-forward là 0.0, debug-seats là false, push-players là false, collide là true, speedometer là true, mount-hint là true, seat-rig là true.
- Emotes và player rigs: bake-on-join là false, player-commands là false, rigs là false, rig-days là 30, rig-players là 64, nametag-see-through là false, góc cầm vật phẩm held-item-pitch là 90.0, yaw là 0.0, roll là 0.0.
- Giao diện, overlay, VFX và chat: overlays.refresh-ticks là 30, overlays.trigger-ticks là 2, vfx.max-sprites là 4000, skills.debug là false, dialogs click-sound là ui.button.click (click-volume 0.25, click-pitch 1.0), chat.icons là false, chat.text-effects là false, chat.prefix là RPEngine với mã màu hex (#3670f8, #555555, #aaaaaa, #ff5555, #55ff55).
- Telemetry và kiểm tra cập nhật: telemetry.enabled là false, update-check là false.

## 4. Lệnh & Quyền Chính
- Lệnh và quyền trong file JAR không đọc được từ snapshot do lỗi phân tích jar_descriptor: unpack requires a buffer of 32 bytes (commands: {}, permissions_count: 0). Không có quyền nào của RPEngine được ghi nhận trong LuckPerms hay CommandHider.
- Quyền duy nhất được khai báo trong plugins/RPEngine/config.yml: rpengine.emote.cast (tại mục emotes.cast-permission), dùng cho tính năng kích hoạt emote, tuy nhiên emotes.player-commands hiện đang tắt (false).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương, shop, menu, thế giới, quái, tỷ lệ: Không có dữ liệu nào được khai báo trong thư mục plugins/RPEngine.
- plugins/RPEngine/emotes.json: rỗng hoàn toàn (bones, jointedBones, emotes, groups, players, packs, groupPacks đều rỗng).
- plugins/RPEngine/liquids.json: rỗng hoàn toàn (pools là mảng rỗng).
- plugins/RPEngine/rigs.json: rỗng hoàn toàn (models và packs đều rỗng).
- plugins/RPEngine/text-effect-ids.properties: chưa có ánh xạ text effect nào, chỉ có 2 dòng chú thích mặc định (thời điểm ghi nhận 21:28:28 GMT+07:00 ngày 08/12/2026).
- Hai thư mục khác trong snapshot là plugins/RPEngine/output (1 mục) và plugins/RPEngine/skins (1 mục) đã bị bỏ qua khi trích xuất nên không xác minh được nội dung chi tiết bên trong.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không tìm thấy tham chiếu trực tiếp nào đến RPEngine hay rpengine trong cấu hình của các plugin khác trên server2_01e721c5.
- Cùng hệ sinh thái resourcepack.ai với DialogEngine: DialogEngine/config.yml cũng trỏ edit.url tới https://studio.resourcepack.ai, nhưng DialogEngine đã cấu hình ghi chú rằng Nexo đang đảm nhận việc phục vụ pack đã gộp (pack.send: false).
- Chồng chéo chức năng lớn với hệ thống plugin đang hoạt động: Nexo đang đảm nhận đóng gói và phân phối resource pack (generate_pack: true, server.type: POLYMATH, packsquash enabled), ModelEngine và MythicMobs đảm nhận model và kỹ năng, SkyboxEngine và MCGUI và RozenUI và DialogEngine đảm nhận giao diện và hiệu ứng, còn GSit đảm nhận tính năng ngồi.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Dư thừa tài nguyên và nguy cơ xung đột ngầm: Giữ RPEngine-0.2.88.jar (3.85 MB) chạy thường trực trên Purpur 1.21.11 khi không sử dụng gây tốn RAM, thời gian khởi động và có nguy cơ xung đột listener (như tripwire-frozen: auto, quản lý gói tin, chat formatting, dialog hoặc resource pack) với Nexo, ModelEngine, DialogEngine và ViaVersion.
- Địa chỉ public-address mặc định là http://127.0.0.1:8181 và host.mode là none: nếu vô tình bật host hoặc send pack mà quên sửa public-address thành IP/domain công khai, người chơi sẽ không thể tải resource pack. Thư mục output và skins bị bỏ qua trong snapshot cần được kiểm tra trực tiếp trên server trước khi gỡ bỏ để chắc chắn không có asset còn sót lại.
- Lỗi phân tích JAR trong quá trình audit: file RPEngine-0.2.88.jar gặp lỗi unpack requires a buffer of 32 bytes khi đọc descriptor, khiến không trích xuất được plugin.yml hay paper-plugin.yml tự động. Cần kiểm tra thủ công trong file JAR nếu muốn xác minh danh sách lệnh, quyền và phiên bản Minecraft hỗ trợ chính xác trước khi quyết định xóa hay giữ.
- Nếu server đã chọn Nexo làm trình quản lý resource pack chính (như đã ghi nhận trong Nexo/settings.yml và DialogEngine/config.yml), nên xác minh xem có plugin nào (ví dụ Nexo hoặc các plugin TuTien/Turtle) cần thư mục plugins/RPEngine/output hoặc skins không, nếu không có thì nên gỡ bỏ RPEngine để giảm tải và đơn giản hóa kiến trúc pack.
