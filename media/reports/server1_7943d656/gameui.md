# Kênh Báo Cáo Plugin: GameUI (server1_7943d656)

- **Mã kênh (Unit ID)**: `gameui`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `GameUI-0.0.34.jar`
- **Nhóm chức năng**: UI Framework / Custom Dialog & HUD Renderer / Resource Pack Composer
- **Trạng thái**: Đã cài đặt (GameUI-0.0.34.jar, 15,584,280 bytes) và cấu hình tiếng Việt (vi_vn), nhưng chế độ tự phát resource pack đang tắt (hosting.mode: NONE, sendOnJoin: false, merge.target: NONE) và có dấu hiệu thiếu gộp shader ở compose-export/hashes.txt.

## 1. Vai Trò & Tóm Tắt
Plugin hạ tầng giao diện (UI rendering engine) thuộc bộ Hexo, dùng lệnh /hexo-ui, đảm nhiệm việc vẽ màn hình dialog tùy biến, HUD, BossBar UI, con trỏ chuột và mô hình 3D từ resource pack/core shader cho hệ thống menu Tu Tiên (thông qua VietHUD) trên server Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
GameUI là plugin nền tảng dựng giao diện đồ họa (Custom Dialog Screen, HUD, BossBar UI, và mô hình 3D Blockbench) bằng Resource Pack và Core Shader cho server Tu Tiên Purpur 1.21.11. Trong gameplay, plugin thay thế các menu rương truyền thống bằng màn hình đồ họa tương tác bằng chuột ảo (cursorMode FROZEN/LOOK), hiển thị thông tin mục tiêu đang giao tranh (tên, máu, cấp độ, phe phái, boss MythicMobs), đồng bộ kích thước menu theo độ phân giải client, hỗ trợ lưới vật phẩm tương tác (lấy/cất đồ theo chồng, nửa chồng, từng cái), và tự động chuyển sang Form cho người chơi Bedrock.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Ngôn ngữ (lang): Mặc định fallback là vi_vn, bật verifyCatalogs: true, drawnLanguages rỗng. Thư mục plugins/GameUI/lang/ có 14 file ngôn ngữ (vi_vn, en_us, cs_cz, de_de, es_es, fr_fr, it_it, nl_nl, pl_pl, pt_br, ru_ru, sv_se, tr_tr, uk_ua).
- Font chữ (fonts): bundled: false (không kèm ibmplex, ibmplex_bold để giảm dung lượng pack). Đang sử dụng font tiếng Việt Be Vietnam Pro (có giấy phép OFL-BeVietnamPro.txt trong contents/fonts/ và 3 file .ttf). Danh sách alphabets bật 5 bộ ký tự: latin-west, latin-central, cyrillic, greek, punctuation; extraLetters rỗng; valueFallback: true.
- Vật phẩm và icon (items): baseMaterial: PAPER; fixedAngleIcons.flatCopy: true với kích thước 256 px để giảm tải GPU client; clientJar: '' (để trống); packs: [].
- Theo dõi mục tiêu và placeholder (target & placeholders): Nhớ mục tiêu chiến đấu trong 10 giây (forgetAfterSeconds: 10), phạm vi tối đa 48 block (maxDistanceBlocks: 48). Cập nhật placeholder mỗi 10 tick (0.5 giây). Hook MythicMobs đang bật (enabled: true, bosses: [] tức mọi MythicMob đều tính là boss).
- BossBar và Mô hình 3D (bossBar & models): Dùng BossBar màu YELLOW cho BOSSBAR_IMAGE và BOSSBAR_TEXT. Render mô hình .bbmodel ở kích thước 128 px, compile: USED, maxAnimations: 64, góc nhìn yawDegrees: 25, tiltDegrees: 0, debugBounds: false.
- Con trỏ chuột (cursor): sizePx: 28, clickPoint: AUTO, tốc độ mặc định 1.0x (cho phép chỉnh từ 0.5x đến 2.0x), gợi ý góc nhìn thứ ba: Switch back to first person (F5).
- Resource Pack và Gộp Shader (resourcePack & compose): sendOnJoin: false, required: false, imageLimit: STANDARD (8192 px), hosting.mode: NONE (selfHost bindIp 127.0.0.1, port 8164), merge.target: NONE, assumeLoaded: true. Chế độ gộp shader compose.mode: AUTO, warnOnFailure: false, thứ tự ưu tiên: BetterHud, MythicHUD, ModelEngine, ItemsAdder, Oraxen, Nexo, CraftEngine.
- Fallback, GUI Scale, Shader Pack & Bedrock: guiScale.askOnJoin: false, fineSizes: false; dialog.fallback: PLAIN, waitTicks: 100, showWarningIcon: true; actions.consoleCommands: false; shaderPacks.enabled: false; bedrock.enabled: true, fontCheckOnJoin: false, menuSize: FOLLOW_GUI_SCALE, fadeHud: false.

## 4. Lệnh & Quyền Chính
- Lệnh chính: /hexo-ui (suy ra từ lang/en_us.yml và lang/vi_vn.yml vì file JAR GameUI-0.0.34.jar không đọc được descriptor plugin.yml/paper-plugin.yml do lỗi unpack requires a buffer of 32 bytes).
- Các nhánh lệnh được ghi nhận trong lang/en_us.yml và config.yml: /hexo-ui reload, /hexo-ui screen <open|close|list|reload> [type] [player] [key=value ...], /hexo-ui item <list|give <id>|show <id> [seconds]|pose <id> [x y z [dx dy]]>, /hexo-ui data [path|export], /hexo-ui var <get|set|add|reset> <player> <name> [value], /hexo-ui cursor <speed>, /hexo-ui guiscale [auto|1-9], /hexo-ui fontcheck [player], /hexo-ui model [model], /hexo-ui clicktest, /hexo-ui menusize, /hexo-ui pack [player], /hexo-ui lang [player], /hexo-ui version, /hexo-ui shaders [on|off], /hexo-ui compose export.
- Lệnh rút gọn người chơi: /sens <0.5-2.0> để chỉnh tốc độ con trỏ chuột theo bước 0.1.
- Quyền hạn (Permissions): Không trích xuất được danh sách node permission từ file JAR do lỗi đọc JAR descriptor; trong lang/vi_vn.yml chỉ ghi nhận thông báo thiếu quyền tại khóa gameui.cmd.no_permission.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, Rương, Tỷ lệ, Quái, Shop, Thế giới: Plugin GameUI không trực tiếp định nghĩa vật phẩm gameplay, hòm quay thưởng, tỷ lệ rơi, quái vật, cửa hàng hay thế giới nào. Vật phẩm nền mặc định cho custom model nếu đặt trong contents/items/ là PAPER (items.baseMaterial: PAPER).
- Màn hình (Screen): Trong snapshot plugins/GameUI/ không có thư mục screen/ hay file cấu hình màn hình .yml nào lưu cục bộ; giao diện Tu Tiên được kích hoạt qua adapter VietHUD (renderer: gameui).
- Thành phần UI mặc định trong lang/vi_vn.yml: Thẻ CỠ MENU (MENU SIZE), thẻ BỀ RỘNG MÀN HÌNH (SCREEN WIDTH), nút CHỈNH CỠ MENU (RESIZE MENU), hộp thoại Xác nhận (Đồng ý / Không), thanh Tìm kiếm..., nút < Trước / Sau > / Thao tác / Đóng / Hủy, và thao tác túi đồ (Lấy {0}, Cất {0}, chế độ Cả chồng, Một nửa, Một cái, Nhanh).
- Tài nguyên kỹ thuật trong plugins/GameUI/: Ghi nhận 68 file (tổng 9,013,141 bytes), gồm 19 file .fsh, 23 file .vsh, 2 file .mcpack, 3 file .ttf (kèm OFL-BeVietnamPro.txt), 1 file .zip, 1 file .db, 1 file .inputs, 1 file .sha1, 15 file .yml và 2 file .txt.

## 6. Liên Kết Hệ Sinh Thái Plugin
- VietHUD: Trong plugins/VietHUD/config.yml, mục integrations.tutien-menus.renderer được đặt là gameui. VietHUD đóng vai trò điều phối menu và HUD Tu Tiên, đẩy phần hiển thị đồ họa sang GameUI.
- TuTienCore: Trong plugins/TuTienCore/menus/main.yml có ghi chú enabled: false và chú thích rằng GameUI giữ giao diện riêng, nghĩa là giao diện rương mặc định của TuTienCore đã tắt để nhường cho luồng UI của GameUI/VietHUD.
- HexoCrates: Cùng hệ sinh thái lệnh /hexo-* (/hexo-ui và /hexo-crates). Trong plugins/HexoCrates/lang/en.yml dòng 160 ghi nhận dự định lấy model vật phẩm 3D từ thư mục contents/items của HexoGameUI (NO 3D MODELS YET - DROP THEM IN HEXOGAMEUI CONTENTS/ITEMS).
- MythicMobs: Hook trực tiếp qua hooks.mythicMobs.enabled: true để cấp dữ liệu cho %target.mythic.type%, %target.mythic.name%, %target.mythic.level%, %target.mythic.faction%, %target.mythic.stance%, %target.mythic.var.<name>% và %target.mythic.boss%.
- Nexo và ModelEngine: GameUI thực hiện đối chiếu và gộp core shader với Nexo (Nexo/pack.zip, Nexo/1_21_5, Nexo/1_21_6, Nexo/viethud_tutien_1_21_11, Nexo/viethud_tutien_26_1, Nexo/viethud_tutien_26_2, Nexo/compat_v97) và ModelEngine (ModelEngine/1_21_5, ModelEngine/1_21_6), được ghi lại trong compose-export/hashes.txt.
- Geyser/Floodgate và ViaVersion: Hỗ trợ chuyển màn hình sang dạng Form cho người chơi Bedrock (bedrock.enabled: true) và xử lý fallback PLAIN cho client 1.21.9 hoặc 1.21.10 đi qua ViaVersion.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro cao - Toàn bộ shader trong compose-export/hashes.txt bị trạng thái (miss): Cả 42 mục đối chiếu shader của Nexo (bao gồm Nexo/viethud_tutien_1_21_11/-/rendertype_text.vsh, Nexo/compat_v97/26_3_plus/entity.fsh, Nexo/pack.zip/-/rendertype_item_entity_translucent_cull.fsh) và ModelEngine (1_21_5, 1_21_6) đều ghi nhận (miss). Do compose.warnOnFailure đang là false và logging.level là WARN, hệ thống không báo cảnh báo ra console; khi compose.mode AUTO thất bại sẽ rơi về OFF và shader của GameUI đè lên shader của Nexo/VietHUD/ModelEngine, dễ gây lỗi hiển thị HUD hoặc model 3D.
- Rủi ro phân phối Resource Pack và assumeLoaded: true: Cấu hình đặt sendOnJoin: false, hosting.mode: NONE, merge.target: NONE nhưng assumeLoaded: true. Điều này giả định rằng mọi client đã tải xong pack (được giao cho Nexo/HERMES hoặc LeDatPackMenu gửi). Nếu pack cuối cùng không chứa phần xuất ra từ GameUI (hoặc người chơi chọn gói đồ họa Tối Giản trong Nexo multipack), GameUI vẫn coi là đã tải pack và vẽ ra ký tự ô vuông hồng thay vì bật fallback PLAIN. Cần đảm bảo quy trình đóng gói pack đồng bộ đúng file xuất từ GameUI.
- Thiếu client.jar cho lưới vật phẩm vanilla: items.clientJar đang để trống (''). Theo cấu hình, các màn hình dùng lưới kho đồ (grid: true) sẽ không vẽ được texture vật phẩm vanilla cho đến khi sao chép jar client 1.21.11 vào thư mục plugins/GameUI/ và khai báo đúng tên file.
- Tối ưu dung lượng pack và hỗ trợ shader client: fonts.alphabets đang bật cả cyrillic và greek trong khi server chỉ phục vụ người chơi Việt/Anh; có thể bỏ 2 bảng chữ cái này để giảm dung lượng texture. Đồng thời shaderPacks.enabled: false khiến người chơi Java cài Iris hoặc OptiFine không nhìn thấy màn hình GameUI. Cần cân nhắc bật nếu cộng đồng người chơi dùng shader nhiều.
- Lỗi đọc JAR descriptor trong hệ thống audit và file rác cục bộ: GameUI-0.0.34.jar gặp lỗi unpack requires a buffer of 32 bytes khi extract metadata JAR, khiến không đọc được authors, depend, softdepend, permissions từ plugin.yml/paper-plugin.yml. Thư mục plugins/GameUI/ cũng còn thư mục tạm .unused-images-20261104 và cache/, nên dọn dẹp trước khi đóng gói phát hành.
- Điểm tốt về bảo mật: actions.consoleCommands: false ngăn việc thực thi lệnh console từ các nút bấm trên giao diện, giảm thiểu rủi ro leo thang quyền nếu file cấu hình màn hình bị chỉnh sửa ngoài ý muốn; hosting.selfHost.bindIp để 127.0.0.1 và lobfile.apiKey để trống, không lộ port hay khóa API.
