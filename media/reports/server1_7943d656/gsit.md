# Kênh Báo Cáo Plugin: GSit (server1_7943d656)

- **Mã kênh (Unit ID)**: `gsit`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `GSit-3.5.0.jar`
- **Nhóm chức năng**: Tiện ích tư thế nhân vật và tương tác xã hội (Sitting, Posing, Crawling)
- **Trạng thái**: Đang hoạt động với cấu hình mặc định (chưa tùy chỉnh theo chủ đề Tu Tiên và chưa có bản dịch tiếng Việt)

## 1. Vai Trò & Tóm Tắt
Plugin GSit phiên bản 3.5.0 (GSit-3.5.0.jar, dung lượng 745069 bytes) đóng vai trò bổ sung hệ thống tư thế ngồi, nằm, tạo dáng, bò và ngồi chồng lên người chơi/NPC trên server Purpur 1.21.11. Toàn bộ cấu hình hiện tại đang giữ ở trạng thái mặc định ban đầu, sử dụng SQLite cục bộ và ngôn ngữ tiếng Anh.

## 2. Dùng Cho Việc Gì Trong Gameplay
GSit cung cấp các tư thế nhân vật gồm ngồi lên block (cầu thang, slab, thảm, tuyết), ngồi lên đầu người chơi hoặc NPC, tạo dáng (nằm nghỉ, úp mặt, xoay) và bò trườn. Trong server Tu Tiên / MMORPG, plugin này phục vụ nhu cầu nhập vai (tọa thiền tại tông môn, nghỉ ngơi ở khu an toàn, tương tác xã hội), đồng thời hỗ trợ qua đêm và reset bộ đếm Phantom khi nằm. Tuy nhiên, cấu hình hiện tại hầu như giữ nguyên mặc định của GSit, chưa được Việt hóa hoặc tùy chỉnh riêng cho cơ chế tu luyện hay chiến đấu.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Ngôn ngữ (Lang): đặt mặc định lang: en_us, bật client-lang: true để tự gửi thông báo theo ngôn ngữ client. Thư mục plugins/GSit/lang/ có 19 file ngôn ngữ (cs_cz.yml, de_de.yml, en_us.yml, es_es.yml, fi_fi.yml, fr_fr.yml, id_id.yml, it_it.yml, ja_jp.yml, pl_pl.yml, pt_br.yml, ru_ru.yml, sk_sk.yml, sv_se.yml, tr_tr.yml, tt_ru.yml, uk_ua.yml, zh_cn.yml, zh_tw.yml), chưa có file tiếng Việt (vi_vn.yml). Tiền tố hiển thị trong en_us.yml là &7[&6GSit&7], dòng gợi ý đứng dậy là &6<lang:key.sneak>&a to get up.
- Tùy chọn chung (Options): tắt kiểm tra cập nhật (check-for-update: false), không tự đứng dậy khi nhận sát thương (get-up-damage: false), cho phép nhấn sneak để đứng dậy (get-up-sneak: true), không trả về vị trí cũ khi đứng dậy (get-up-return: false), tự đứng dậy khi block bên dưới bị phá (get-up-break: true), cấm ngồi hoặc tạo dáng ở vị trí không an toàn (allow-unsafe: false), cho phép nhiều người cùng ngồi/tạo dáng trên 1 block (same-block-rest: false), tự căn giữa trên block (center-block: true), bật thông báo tùy chỉnh (custom-message: true).
- Ngồi lên block (Options.Sit): bật sẵn cho mọi người mà không cần toggle (default-sit-mode: true), yêu cầu tay chính trống (empty-hand-only: true), chỉ ngồi phần dưới của cầu thang và slab (bottom-part-only: true), không giới hạn khoảng cách click trong tầm với (max-distance: 0.0). Danh sách vật liệu cho phép ngồi (SitMaterials): #stairs, #slabs, #carpets, #wool_carpets, moss_carpet, pale_moss_carpet, snow.
- Ngồi lên người chơi và NPC (Options.PlayerSit): bật sẵn (allow-sit: true, default-sit-mode: true), cho phép ngồi lên NPC (allow-sit-npc: true), không giới hạn số người xếp chồng (max-stack: 0), người bên dưới nhấn sneak sẽ hất người ngồi trên xuống (sneak-ejects: true), không đưa xuống đáy chồng khi rời (bottom-return: false), yêu cầu tay chính trống (empty-hand-only: true), max-distance: 0.0.
- Tạo dáng (Options.Pose): không cho tương tác môi trường hoặc người chơi khác khi đang tạo dáng (interact: false), nằm giúp reset thời gian nghỉ tránh Phantom (lay-rest: true), tắt tiếng ngáy (lay-snoring-sounds: false, lay-snoring-night-only: true), tính người đang nằm vào điều kiện qua đêm nếu có ít nhất 1 người ngủ trên giường (lay-night-skip: true).
- Bò (Options.Crawl): bật sẵn chế độ mặc định (default-crawl-mode: true), đứng dậy bằng sneak (get-up-sneak: true), tắt kích hoạt bò bằng double-sneak khi nhìn xuống (double-sneak: false).
- Giới hạn vùng và thế giới: không giới hạn theo vùng trust (trusted-region-only: false), WorldBlacklist rỗng, WorldWhitelist rỗng, MaterialBlacklist rỗng, FeatureFlags rỗng. Lưu trữ dữ liệu (plugins/GSit/data/data.yml): dùng SQLite cục bộ (type: sqlite) với 1 file .db trên server.

## 4. Lệnh & Quyền Chính
- Do trích xuất descriptor từ GSit-3.5.0.jar gặp lỗi "unpack requires a buffer of 32 bytes", danh sách lệnh và permission trong jar_descriptor trả về rỗng (commands: {}, permissions_count: 0). Không tìm thấy node permission gsit.* nào được khai báo cứng trong các file cấu hình YAML kiểm tra trên server.
- Các cơ chế lệnh và nhánh cấu hình được ghi nhận trực tiếp trong plugins/GSit/config.yml và plugins/GSit/lang/en_us.yml gồm: sit toggle (command-gsit-toggle-on/off), sit playertoggle (command-gsit-playertoggle-on/off), crawl toggle (command-gcrawl-toggle-on/off), cùng các khóa thông báo hành động sit, playersit, pose và crawl.
- Danh sách lệnh bị chặn khi đang sử dụng tính năng GSit trong Options.CommandBlacklist (plugins/GSit/config.yml): skin, nick.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Plugin không tạo vật phẩm tùy chỉnh, rương thưởng (crates), tỷ lệ rơi, menu GUI, shop, quái vật hay thế giới riêng.
- Thế giới áp dụng: toàn bộ thế giới trên server do WorldBlacklist: [] và WorldWhitelist: [] đều đang để trống.
- Vật liệu/khối cho phép ngồi (SitMaterials): #stairs, #slabs, #carpets, #wool_carpets, moss_carpet, pale_moss_carpet, snow. MaterialBlacklist đang để trống.

## 6. Liên Kết Hệ Sinh Thái Plugin
- AxKoth (plugins/AxKoth/config.yml): đã bật hook-settings.GSit.register: true để phối hợp kiểm soát tính năng ngồi/tạo dáng trong sự kiện Tông Môn Đại Chiến (KOTH).
- FancyNpcs và nhóm anticheat (GrimAC, Matrix, SynapseAiAnticheat) cùng floodgate đang hiện diện trên server, nhưng chưa có cấu hình ràng buộc riêng với GSit trong snapshot ngoài việc Options.PlayerSit.allow-sit-npc đang bật true.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro PvP và boss (get-up-damage: false): người chơi đang ngồi hoặc tạo dáng không bị buộc đứng dậy khi nhận sát thương, có thể gây sai lệch hitbox hoặc hành vi bất thường trong giao tranh MMORPG, PvP hoặc khi né đòn quái. Nên cân nhắc đặt get-up-damage: true hoặc giới hạn theo thế giới/vùng chiến đấu.
- Rủi ro xếp chồng và ngồi lên NPC (allow-sit-npc: true, max-stack: 0): server có cài FancyNpcs, cho phép người chơi ngồi lên NPC nhiệm vụ/tương tác tại spawn hoặc xếp chồng không giới hạn người chơi lên nhau, dễ gây che khuất NPC, kẹt góc nhìn hoặc bị GrimAC/Matrix/SynapseAiAnticheat báo động nhầm về chuyển động. Nên đặt allow-sit-npc: false và giới hạn max-stack (ví dụ 1 hoặc 2) hoặc tắt allow-sit nếu không cần thiết.
- Thiếu bản địa hóa tiếng Việt và đồng bộ chủ đề: config.yml đang để lang: en_us và thư mục lang chưa có vi_vn.yml, thông báo gợi ý đứng dậy vẫn là tiếng Anh (<lang:key.sneak> to get up) với tiền tố [GSit], chưa đồng bộ với giao diện tiếng Việt của server Tu Tiên.
- Phạm vi hoạt động quá rộng (WorldBlacklist rỗng, trusted-region-only: false, same-block-rest: false): mọi thế giới gồm cả đấu trường, phó bản hoặc khu farm đều có thể ngồi/bò tự do, và nhiều người có thể ngồi chồng vào cùng một block. Cần rà soát chặn các thế giới PvP/phó bản vào WorldBlacklist nếu phát sinh lỗi lợi dụng địa hình (như dùng crawl chui khe 1 block).
- Lỗi trích xuất descriptor JAR khi audit: file GSit-3.5.0.jar trả về lỗi "unpack requires a buffer of 32 bytes" trong jar_descriptor nên không đọc được plugin.yml tự động. Tuy nhiên cấu hình thực tế tại plugins/GSit/config.yml, plugins/GSit/data/data.yml và 19 file lang đều nguyên vẹn và đọc đầy đủ.
