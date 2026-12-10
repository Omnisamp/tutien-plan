# Kênh Báo Cáo Plugin: GSit (server2_01e721c5)

- **Mã kênh (Unit ID)**: `gsit`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `GSit-3.5.0.jar`
- **Nhóm chức năng**: Utility / Player Pose & Social Interaction (Roleplay & Emote)
- **Trạng thái**: Hoạt động độc lập với cấu hình mặc định trong plugins/GSit/config.yml; được plugin AxKoth hook để chống lợi dụng trong sự kiện KOTH; chưa Việt hóa và chưa siết giới hạn khu vực/số lượng chồng người.

## 1. Vai Trò & Tóm Tắt
Plugin tiện ích tương tác và tư thế nhân vật (ngồi lên block, ngồi lên người chơi/NPC, nằm nghỉ, tạo dáng, bò), chạy gần như mặc định nguyên bản trên server Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
GSit (phiên bản 3.5.0) là plugin bổ sung các hành động tư thế và tương tác xã hội cho người chơi trong gameplay TuTien Skyblock, bao gồm: ngồi trực tiếp lên các block nội thất (cầu thang, slab, thảm, rêu, tuyết), ngồi lên đầu người chơi khác hoặc NPC, nằm nghỉ ngơi (có tác dụng reset thời gian sinh Phantom và hỗ trợ bỏ qua đêm), tạo các tư thế roleplay/chụp ảnh và bò sát mặt đất (crawl). Plugin không quản lý vật phẩm, rương, shop, quái vật hay hệ thống tu luyện TuTien, mà đóng vai trò tiện ích thư giãn, trang trí đảo Skyblock và tương tác cộng đồng tại khu vực spawn hoặc đảo người chơi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Ngôn ngữ và thông báo: lang: en_us, client-lang: true (có 19 file ngôn ngữ trong plugins/GSit/lang/ gồm cs_cz, de_de, en_us, es_es, fi_fi, fr_fr, id_id, it_it, ja_jp, pl_pl, pt_br, ru_ru, sk_sk, sv_se, tr_tr, tt_ru, uk_ua, zh_cn, zh_tw; chưa có vi_vn.yml). Prefix trong en_us.yml là '&7[&6GSit&7]', tùy chọn custom-message: true hiển thị hướng dẫn '&6<lang:key.sneak>&a to get up'.
- Cơ chế chung (Options): check-for-update: true, get-up-damage: false (không tự đứng dậy khi bị đánh), get-up-sneak: true, get-up-return: false (không quay về vị trí cũ khi đứng dậy), get-up-break: true (tự đứng dậy khi block dưới chân bị phá), allow-unsafe: false, same-block-rest: false (cho phép nhiều người ngồi chung 1 block), center-block: true.
- Ngồi lên block (Options.Sit): bật mặc định (default-sit-mode: true), cần tay chính trống (empty-hand-only: true), chỉ ngồi phần dưới cầu thang/slab (bottom-part-only: true), max-distance: 0.0 (không giới hạn khoảng cách trong config). Danh sách vật liệu được phép click để ngồi (SitMaterials): #stairs, #slabs, #carpets, #wool_carpets, moss_carpet, pale_moss_carpet, snow.
- Ngồi lên người chơi và NPC (Options.PlayerSit): allow-sit: true, allow-sit-npc: true, max-stack: 0 (không giới hạn số người chồng lên nhau), sneak-ejects: true (người ở dưới nhấn sneak để hất người trên xuống), bottom-return: false, empty-hand-only: true, max-distance: 0.0, default-sit-mode: true.
- Tư thế nằm và tạo dáng (Options.Pose): interact: false (cấm tương tác môi trường/người khác khi đang tạo tư thế), lay-rest: true (nằm xuống giúp reset bộ đếm nghỉ ngơi tránh Phantom), lay-snoring-sounds: false, lay-snoring-night-only: true, lay-night-skip: true (người đang nằm được tính khi bỏ qua đêm nếu có ít nhất 1 người ngủ giường).
- Bò sát mặt đất (Options.Crawl): get-up-sneak: true, double-sneak: false (tắt kích hoạt bò bằng cách nhấn sneak 2 lần khi nhìn xuống), default-crawl-mode: true.
- Giới hạn vùng, thế giới và lưu trữ: trusted-region-only: false, WorldBlacklist: [], WorldWhitelist: [], MaterialBlacklist: [], FeatureFlags: []. Dữ liệu trạng thái toggle được cấu hình lưu bằng SQLite trong plugins/GSit/data/data.yml (type: sqlite).

## 4. Lệnh & Quyền Chính
- Lưu ý dữ liệu trích xuất: File metadata JAR (GSit-3.5.0.jar) bị lỗi giải nén header (unpack requires a buffer of 32 bytes) nên không đọc được danh sách commands và permissions khai báo trong plugin.yml/paper-plugin.yml.
- Các lệnh được nhắc tới trực tiếp trong plugins/GSit/config.yml và plugins/GSit/lang/en_us.yml gồm: các thao tác bật/tắt tính năng qua lệnh như sit toggle, sit playertoggle, crawl toggle (tương ứng với các khóa thông báo command-gsit-toggle-on/off, command-gsit-playertoggle-on/off, command-gcrawl-toggle-on/off).
- Trong plugins/GSit/config.yml (mục CommandBlacklist) đang chặn người chơi sử dụng 2 lệnh sau khi đang ở trạng thái ngồi/tư thế của GSit: skin, nick.
- Không tìm thấy node quyền gsit.* được khai báo dạng văn bản trong thư mục plugins/LuckPerms/, DeluxeMenus, CommandHider, Skript hay các plugin khác trong snapshot.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có menu GUI, rương (crate), shop, quái vật hay vật phẩm tùy chỉnh nào trong dữ liệu cấu hình của GSit.
- Danh sách vật liệu block cho phép click để ngồi (SitMaterials trong plugins/GSit/config.yml): #stairs, #slabs, #carpets, #wool_carpets, moss_carpet, pale_moss_carpet, snow.
- Không giới hạn thế giới cụ thể nào (WorldBlacklist và WorldWhitelist đều để trống).

## 6. Liên Kết Hệ Sinh Thái Plugin
- AxKoth (plugins/AxKoth/config.yml dòng 29-30): Có bật hook GSit (hook-settings.GSit.register: true) nhằm tương thích và ngăn lợi dụng trạng thái ngồi/nằm của GSit khi chiếm điểm KOTH trong sự kiện Tông Môn Đại Chiến.
- Geyser-Spigot và Floodgate: Server có hỗ trợ người chơi Bedrock, nhưng GSit không có cấu hình riêng cho Bedrock trong config.yml.
- FancyNpcs: Cấu hình allow-sit-npc: true cho phép người chơi click ngồi lên đầu các NPC nếu không bị plugin NPC hoặc WorldGuard chặn tương tác.
- SkinsRestorer / plugin đổi nick: CommandBlacklist đang chặn lệnh skin và nick khi người chơi đang sử dụng tính năng GSit để tránh lỗi hiển thị/đồng bộ model.
- Không thấy tham chiếu trực tiếp đến GSit trong SuperiorSkyblock2, DeluxeMenus, RozenMenu, KaMenu, TreoMay hay nhóm plugin TuTien*.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không ép đứng dậy khi nhận sát thương (get-up-damage: false): Trong môi trường có PvP, RozenDungeon hoặc sự kiện Tông Môn Đại Chiến (AxKoth), việc người chơi không bị hất khỏi trạng thái ngồi/nằm/bò khi bị tấn công có thể gây lệch hitbox hoặc gây khó chịu trong giao tranh, dù AxKoth đã bật hook GSit.
- Không giới hạn chồng người và cho ngồi lên NPC (max-stack: 0, allow-sit-npc: true, same-block-rest: false): Người chơi có thể chồng thành tháp người không giới hạn tại spawn hoặc ngồi lên NPC nhiệm vụ/NPC dịch vụ, gây che tầm nhìn và cản trở thao tác của người chơi khác.
- Chưa giới hạn thế giới hay vùng bảo vệ (WorldBlacklist: [], trusted-region-only: false): Lưu ý theo ghi chú trong config.yml, tùy chọn trusted-region-only của GSit chỉ hỗ trợ PlotSquared và GriefPrevention, không hỗ trợ trực tiếp SuperiorSkyblock2. Người chơi có thể ngồi/bò/chồng người ở bất kỳ thế giới nào kể cả trong dungeon hoặc trên đảo của người khác nếu không chặn thêm bằng plugin bảo vệ vùng.
- Nguy cơ xung đột với AntiCheat (Matrix, TurtleAC) và Bedrock (Geyser-Spigot): Các trạng thái như bò 1 block (crawl) hoặc ngồi trên đầu người chơi khác (PlayerSit) dễ gây cảnh báo nhầm (false-positive) với hệ thống chống hack di chuyển/hitbox hoặc hiển thị sai lệch trên client Bedrock.
- Chưa Việt hóa thông báo: Server dùng ngữ cảnh TuTien tiếng Việt nhưng plugins/GSit/config.yml đặt lang: en_us và không có file vi_vn.yml trong plugins/GSit/lang/, dẫn đến thông báo hệ thống và dòng nhắc '<lang:key.sneak> to get up' vẫn hiển thị tiếng Anh với prefix '[GSit]'.
- Thiếu metadata JAR khi quét tĩnh và bật check-for-update: File GSit-3.5.0.jar gặp lỗi đọc header (unpack requires a buffer of 32 bytes) nên cần kiểm tra thủ công quyền mặc định của plugin trong LuckPerms DB thực tế; đồng thời check-for-update: true đang bật kết nối kiểm tra phiên bản mới khi khởi động server.
