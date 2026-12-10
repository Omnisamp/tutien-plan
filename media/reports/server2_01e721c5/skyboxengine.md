# Kênh Báo Cáo Plugin: SkyboxEngine (server2_01e721c5)

- **Mã kênh (Unit ID)**: `skyboxengine`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Hiệu ứng hình ảnh và Bầu trời tùy chỉnh (Custom Skybox / Core Shader)
- **Trạng thái**: chưa cấu hình gameplay thực tế - chỉ còn thư mục dữ liệu (plugin_dir_only, thiếu file JAR) và giữ nguyên cấu hình mẫu mặc định.

## 1. Vai Trò & Tóm Tắt
Plugin tạo bầu trời tùy chỉnh dựa trên Resource Pack và Shader (hiện chỉ còn thư mục cấu hình, không thấy file JAR trong snapshot).

## 2. Dùng Cho Việc Gì Trong Gameplay
SkyboxEngine là plugin thay đổi bầu trời (custom skybox) phía client bằng mô hình và core shader trong Resource Pack (namespace skyboxengine:model_shader_*). Trong gameplay Tu Tiên Skyblock, plugin này thường dùng để tạo bầu trời đặc trưng cho từng khu vực như đảo Skyblock (SuperiorWorld), khu vực Spawn, Phó bản (Dungeon), tháp leo (rozen_tower), đấu Boss thế giới (WordBoss) hoặc các sự kiện theo mùa (noel_2026), giúp tăng không khí nhập vai mà không cần cài mod phía client. Tuy nhiên trên snapshot hiện tại của server2_01e721c5, cấu hình vẫn đang ở trạng thái mặc định ban đầu, chưa được tùy biến cho các bản đồ Tu Tiên hay Skyblock.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Đăng ký sẵn 7 mẫu skybox trong mục skyboxRegistry (đều bật updateAsynchronous: true và tắt useMountMovementSync: false): vortex (skyboxengine:model_shader_6), ocean (skyboxengine:model_shader_5, dùng tintProvider: daytime), raymarching (skyboxengine:model_shader_4), texture (skyboxengine:model_shader_9_texture), gradient (skyboxengine:model_shader_1), noise (skyboxengine:model_shader_2), animation (skyboxengine:model_shader_3).
- Cấu hình skybox theo chiều không gian (dimensionSkyboxes): chỉ ánh xạ minecraft:the_end sang vortex (skyboxengine:model_shader_6).
- Cấu hình skybox theo quần xã sinh vật (biomeSkyboxes): ánh xạ minecraft:forest sang gradient, minecraft:ocean sang ocean, và minecraft:plains sang texture, với chu kỳ kiểm tra biomeCheckInterval: 20 tick (1 giây ở 20 TPS).
- Cấu hình skybox mặc định (defaultSkybox: ''): đang để trống (tắt).
- Hệ thống độ ưu tiên giải quyết xung đột khi kích hoạt skybox: dimensionSkyboxPriority: 150, biomeSkyboxPriority: 100, commandSkyboxPriority: 50.
- Giao diện thông báo và gỡ lỗi: dùng prefix MiniMessage <base>[<gradient:aqua:light_purple>SkyboxEngine</gradient><base>], baseColor '#aaa8aa', accentColor aqua, debugLogLevel: 0 (0 là tắt log, 1 là log đổi skybox của người chơi, 2 là log Skybox Time Color Data).
- Danh sách skybox bị tắt trong data.yml: disabledSkyboxes: [] (rỗng, chưa có skybox nào bị vô hiệu hóa).

## 4. Lệnh & Quyền Chính
- Không có dữ liệu plugin.yml vì jar_name và jar_descriptor đều là null (trong snapshot chỉ tồn tại thư mục plugins/SkyboxEngine, không có file JAR đi kèm).
- Không có khai báo lệnh hay quyền cụ thể trong config.yml và data.yml. Tuy nhiên khóa commandSkyboxPriority: 50 trong config.yml cho thấy plugin có cơ chế bật hoặc đổi skybox qua lệnh người chơi hoặc lệnh quản trị, bên cạnh API cho plugin khác.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (item), rương (crate), tỷ lệ rơi, menu GUI, quái vật (mob), hay cửa hàng (shop) nào được định nghĩa trong config.yml và data.yml.
- Danh sách 7 skybox ID có trong skyboxRegistry: vortex (skyboxengine:model_shader_6), ocean (skyboxengine:model_shader_5), raymarching (skyboxengine:model_shader_4), texture (skyboxengine:model_shader_9_texture), gradient (skyboxengine:model_shader_1), noise (skyboxengine:model_shader_2), animation (skyboxengine:model_shader_3).
- Danh sách dimension và biome được gán trong config.yml: minecraft:the_end (vortex), minecraft:forest (gradient), minecraft:ocean (ocean), minecraft:plains (texture). Không có tên world tùy chỉnh của server trong cấu hình plugin.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không tìm thấy cấu hình tích hợp trực tiếp từ plugin khác: kết quả tìm kiếm toàn bộ thư mục plugins/ trên server2_01e721c5 không có tệp nào ngoài SkyboxEngine/config.yml và SkyboxEngine/data.yml nhắc tới skybox, skyboxengine hay model_shader.
- Phụ thuộc Resource Pack (liên quan Nexo và server.properties): các skyboxId đều dùng namespace skyboxengine:model_shader_* đòi hỏi client phải nhận đúng gói tài nguyên chứa core shader và model tương ứng. Trong Nexo/settings.yml, mục Pack.import.from_location chỉ nạp 6 file zip riêng của Tu Tiên/Hồn Phiên/Vote và chưa liệt kê gói tài nguyên nào của skyboxengine, đồng thời Pack.dispatch đang đặt send_pre_join: false, send_on_join: false, send_on_reload: false và server.properties để trống resource-pack.
- Tương quan với thế giới gameplay Tu Tiên / Skyblock: các thư mục thế giới thực tế trong snapshot gồm Spawn, SpawnNew, SuperiorWorld, Dungeon, WordBoss, eventmap, noel_2026, rozen_tower, rozen_tower_isolated_v5 chưa được cấu hình gán skybox riêng; mới chỉ có cấu hình mẫu theo dimension/biome chuẩn vanilla.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu file JAR cài đặt (kind: plugin_dir_only, jar_name: null): SkyboxEngine hiện không có tệp thực thi .jar trong bản chụp plugins/, nghĩa là plugin nhiều khả năng đã bị gỡ bỏ hoặc chưa được cài đặt, chỉ còn sót lại 2 file config.yml và data.yml. Nếu server không có nhu cầu dùng custom skybox, nên dọn dẹp thư mục thừa này.
- Cấu hình mặc định chưa khớp môi trường Skyblock/Tu Tiên: toàn bộ 7 skybox đều đang giữ cấu hình gốc và chỉ áp dụng cho minecraft:the_end, minecraft:forest, minecraft:ocean, minecraft:plains. Nếu cài lại plugin mà giữ nguyên file này, người chơi ở Spawn, SuperiorWorld hay Dungeon sẽ vô tình bị đổi bầu trời đột ngột khi đi qua các biome plains hoặc forest.
- Rủi ro hiển thị sai hoặc không hiển thị nếu thiếu Resource Pack: các định danh skyboxengine:model_shader_* bắt buộc phải đi kèm shader và model trong gói tài nguyên server. Hiện tại Nexo/settings.yml chưa khai báo nạp gói skyboxengine trong from_location và server.properties để trống resource-pack, nên nếu bật lại plugin mà không ghép tài nguyên skyboxengine vào pack tổng thì hiệu ứng sẽ không hoạt động hoặc gây lỗi hiển thị model lạ trên bầu trời.
- Tác động hiệu năng và tương thích client: dù toàn bộ 7 skybox đã bật updateAsynchronous: true và biomeCheckInterval là 20 tick (khá nhẹ cho server), bầu trời dùng core shader (raymarching, vortex, noise) có thể làm giảm FPS ở máy client yếu hoặc xung đột hình ảnh với người chơi dùng shader mod (Iris/OptiFine) hoặc client Bedrock qua Geyser nếu không có cơ chế cho phép người chơi tắt bằng lệnh hoặc quản lý qua data.yml.
- Thứ tự ưu tiên có thể gây nhầm lẫn khi vận hành: dimensionSkyboxPriority (150) và biomeSkyboxPriority (100) đang cao hơn commandSkyboxPriority (50), nghĩa là nếu người chơi ở biome plains/forest/ocean hoặc The End mà dùng lệnh chọn skybox khác (hoặc qua API), quy tắc biome/dimension vẫn có thể ghi đè tùy cơ chế áp dụng của plugin.
