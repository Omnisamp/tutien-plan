# Kênh Báo Cáo Plugin: LeDatLookUP (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatlookup`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatLookUP-1.9.0.jar`
- **Nhóm chức năng**: UI / Display / Tương tác NPC, Block và Hologram dạng Packet TextDisplay (Client-side Lookup)
- **Trạng thái**: Đang bật và hoạt động với FancyNpcs và Block Lookup (6 block rương), trong khi Hologram tĩnh, Rotating Display và Player Lookup đang trong trạng thái chờ hoặc tắt; còn tồn tại nhiều dữ liệu UUID cũ không còn khớp với hệ thống NPC và Crate hiện tại.

## 1. Vai Trò & Tóm Tắt
LeDatLookUP (phiên bản 1.9.0) là plugin nội bộ chuyên hiển thị bảng thông tin nổi (TextDisplay hologram) theo tầm nhìn người chơi (look-up) bằng packet client-side. Khi người chơi đưa tầm nhìn vào NPC (FancyNpcs) hoặc các block/rương quà chỉ định, plugin sẽ bật bảng thông tin kèm hiệu ứng phát sáng, phóng to, hạt và âm thanh trong phạm vi các thế giới được cho phép.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong server Tu Tiên / MMORPG, LeDatLookUP đóng vai trò lớp giao diện hướng dẫn ngữ cảnh (contextual UI). Khi người chơi di chuyển trong khu vực spawn hoặc Dungeon và đưa tầm nhìn vào NPC chức năng hay rương quà, plugin tự động bật bảng thông tin nổi (tên tính năng, lệnh truy cập nhanh như /nhiemvu, /dokiep, /tt linhthu, /ecraft, hoặc số lượng quà trong rương) kèm hiệu ứng phát sáng và âm thanh. Điều này giúp giảm rối mắt do nhiều hologram tĩnh chồng chéo lên nhau, đồng thời chỉ dẫn tân thủ thao tác dùng lệnh và chuột phải vào NPC/rương.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Quét tầm nhìn người chơi (Scanner): Chu kỳ quét mặc định 3 ticks, chế độ adaptive giảm xuống 12 ticks khi nhàn rỗi và dynamic-scaling (ngưỡng 35 người chơi, hệ số tối đa 2.0), viewport-cache (angle-threshold: 1.5, max-stale-scans: 8), tầm quét NPC 7.5 block, góc nhìn 7.0 độ, yêu cầu đường nhìn (require-line-of-sight: true), anti-flicker (focus-ticks: 1, lose-ticks: 4, occlusion: 3).
- Quản lý băng thông packet (Packet Budget): Giới hạn mỗi tick toàn server gồm teleport 160, metadata 100, spawn-destroy 80; mỗi người chơi gồm teleport 8, metadata 6, spawn-destroy 4.
- NPC Lookup (lookup/fancynpcs.yml): Hiển thị bảng TextDisplay bên phải người chơi (PLAYER_RIGHT, right 2.85, up 0.846, forward 0.35, scale 0.81, billboard FIXED, pitch -3.5, yaw-tilt 22.5, face-player true) kèm hiệu ứng entrance và phát sáng màu trắng (WHITE) khi người chơi nhìn vào NPC FancyNpcs. Hỗ trợ làm mượt client interpolation (2-12 ticks) và dự đoán vận tốc (prediction lead-factor 0.65).
- Block & Crate Focus Lookup (config.yml và lookup/blocks.yml): Quét block trong phạm vi 6.5 block ở chế độ VIEW_SIDE (side-offset 1.85, vertical-offset 0.22, forward-offset 0.42, scale 0.54, billboard VERTICAL). Khi nhìn vào rương, crate-focus phóng to 1.35 lần, nâng cao 0.1 block, phát sáng màu vàng (#FFD900), tạo hạt mỗi 8 ticks và phát âm thanh block.amethyst_block.chime (volume 0.45, pitch 1.35).
- Hologram Lookup (lookup/holograms.yml): Hệ thống bật (enabled: true) với viewer-tracking 48 block (tối đa 128 entity/người chơi), phóng to khi nhìn look-scale (tối đa 3.0x trong phạm vi 10 block, fov 30 độ) và tooltip bên phải. Tuy nhiên entries đang rỗng ({}), chưa tạo hologram tĩnh nào.
- Rotating Displays (lookup/rotating-displays.yml): Hệ thống bật (enabled: true) hỗ trợ hiển thị item/head/block xoay và nhấp nhô lơ lửng (amplitude 0.06, period 80 ticks, tracking 96 block, thu phóng từ 1.0 ở 3.3m đến 0.45 ở 48m, lookup bên trái/phải ở tầm 12 block). Tuy nhiên worlds và entries đang rỗng ({}), chưa tạo vật phẩm xoay nào.
- Player Lookup (config.yml): Đang tắt (player-lookup.enabled: false), mặc dù đã có thông số dự phòng (tầm nhìn 6.0 block, fov 8.0 độ, pvp-cooldown-ticks 40).
- Ngôn ngữ & Thế giới áp dụng: Mặc định tiếng Việt (default: vi, tắt client-locale-detect). Whitelist thế giới gồm spawn, Spawn, Dungeon, dungeon, world, lobby (case-insensitive: true).

## 4. Lệnh & Quyền Chính
- Lệnh chính trong messages.yml sử dụng các alias được nhắc đến gồm /nph và /npclookholo (không đọc được danh sách alias và permission đầy đủ từ plugin.yml do lỗi giải nén jar_descriptor):
- /{label} reload: Tải lại toàn bộ cấu hình (cooldown mặc định command rate-limit-ms: 500).
- /{label} toggle (hoặc /nph toggle): Bật hoặc tắt hiệu ứng NPC Lookup cho bản thân người chơi (lưu trạng thái tắt trong players.yml, hiện disabled: []).
- /{label} debug <on|off|toggle>: Bật/tắt actionbar debug hiện npc_id, trạng thái active, occluded và lý do tắt (world, disabled, bedrock, toggle-off).
- /{label} copy-config [npcId] [--force]: Ghi cấu hình NPC đang nhìn vào file cấu hình.
- /{label} stats: Xem thống kê hiệu suất scan, packet accepted/throttled, viewer tracking và cache NPC/Hologram.
- /{label} language <vi|en>: Chuyển ngôn ngữ thủ công khi client-locale-detect đang tắt.
- /{label} setblock <id> [glow-color] và /{label} removeblock <id> và danh sách block: Quản lý block target trong phạm vi nhìn 6 block.
- /{label} hologram <create|remove|list|setitem|settext|tp|setscale>: Quản lý Text/Item Hologram (tối đa 512 ký tự, 12 dòng, scale từ 0.01 đến 10.0).
- /{label} rotating <create|move|remove|list>: Quản lý vật phẩm hoặc block xoay lơ lửng (ITEM hoặc BLOCK).
- Permission: Không có dữ liệu permission cụ thể trong config; jar_descriptor báo lỗi unpack requires a buffer of 32 bytes nên không trích xuất được node quyền từ plugin.yml/paper-plugin.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- 6 Block Rương cấu hình trong lookup/blocks.yml (tất cả đều dùng glow-color GOLD và hiển thị {crate_rewards} món): crate_block (KHÍ ĐAN RƯƠNG - Linh đan & khoáng, tại spawn -29, 62, -56); crate_hoa_than (HÓA THẦN RƯƠNG - Pháp bảo Hóa Thần, tại spawn -32, 62, -51); crate_kiem_bay (KIẾM TIÊN RƯƠNG - Phi kiếm ngự không, tại spawn -31, 62, -48); crate_linh_nguyen (LINH NGUYÊN RƯƠNG - Linh thạch tu luyện, tại spawn -29, 62, -46); crate_linh_thu (LINH THÚ RƯƠNG - Trứng Thượng Cổ, tại spawn -31, 62, -54); crate_ruong_van_co_tri_an (RƯƠNG VẠN CỔ - Bảo vật Sự Kiện, tại Dungeon -1000, 64, -993).
- 27 NPC đang hoạt động khớp giữa fancynpcs.yml và FancyNpcs/npcs.yml tại 2 thế giới: Thế giới spawn (13 NPC) gồm chuyensinh (ĐỘ KIẾP, /dokiep), GiftCode (GIFTCODE, /code), tutien_tiep_dan (TIẾP DẪN SỨ, /tt), tutien_thu_mon (THỦ MÔN, /tt tienmon), tutien_linh_thu (LINH THÚ VIỆN, /tt linhthu), tutien_tang_kinh (TÀNG KINH CÁC, /tt codex), u1_truyen_phap (Truyền Pháp Sư, /tt ky-nang), u1_thien_kiep (Sứ Giả Thiên Kiếp, /tt do-kiep trangthai), u1_ho_ve (Hộ Vệ Thanh Vân, /huongdan), u1_truyen_cong (Truyền Công Sư, /huongdan), u1_tho_ren (Thợ Rèn, /tt menu trangbi), u1_huan_luyen (Huấn Luyện Sư, /huongdan), u1_dan_duong (Dẫn Đường, /tt khu-vuc).
- Thế giới Dungeon (14 NPC khớp FancyNpcs): 8 NPC Dungeon1_Quests đến Dungeon1_Quests7 (THIÊN MỆNH 1, /nhiemvu), Dungeon2_Quests (THIÊN MỆNH 2, /nhiemvu), Dungeon3_Quests (THIÊN MỆNH 3, /nhiemvu), Dungeon4_Quest (THIÊN MỆNH 4, /nhiemvu), Dungeon5_Quest (THIÊN MỆNH 5, /nhiemvu), Event_TradeArmor (GIÁP SỰ KIỆN, /ecraft), Event_TradeMaterials (ĐỔI VÉ BOSS, /ecraft), Event_TradeRing (NHẪN SỰ KIỆN, /ecraft).
- 18 UUID NPC trong fancynpcs.yml không còn tồn tại trong FancyNpcs/npcs.yml (dữ liệu cũ): gồm ĐẤU GIÁ và VẠN BẢO LÂU (/tt daugia), MENU TU TIÊN (/menu), TỔ ĐỘI và TÔNG MÔN (/tt tongmon), NHIỆM VỤ (/nhiemvu), 5 hệ phái /class (HỆ THỂ TU, HỆ NGŨ QUỶ, HỆ THÁNH NHO, HỆ KIẾM TU, HỆ TU PHÁP), CỔNG BÍ CẢNH (/bicanh), ĐỘT PHÁ (/dokiep), CHỈ DẪN (/huongdan), RÈN LINH CUỐC (/ecraft), THIÊN CƠ CÁC (/tt gacha), TIÊN NGỌC CÁC (/tienngoc), LUYỆN KHÍ SƯ (/tt trangbi).
- Hologram tĩnh (holograms.yml) và Vật phẩm xoay (rotating-displays.yml): Cả hai mục entries đều đang để trống ({}), chưa cấu hình item, quái hay shop nào trong LeDatLookUP. Không có bảng tỷ lệ gacha hoặc menu GUI riêng trong plugin này.

## 6. Liên Kết Hệ Sinh Thái Plugin
- FancyNpcs (tích hợp chính): LeDatLookUP đọc danh sách NPC và UUID từ FancyNpcs để hiển thị bảng hướng dẫn tương tác và bật viền phát sáng khi người chơi nhìn vào. Trong 45 UUID được khai báo ở fancynpcs.yml, có 27 NPC khớp với dữ liệu FancyNpcs/npcs.yml hiện tại.
- PlaceholderAPI: Bật (enabled: true) trong lookup/fancynpcs.yml với chu kỳ làm mới 40 ticks (2 giây) để render placeholder trong nội dung hologram.
- Hệ thống Rương / Crate (có dấu hiệu tích hợp qua placeholder): blocks.yml và config.yml dùng các biến {crate_name}, {crate_id}, {crate_rewards}. Tuy nhiên trên server hiện tại đang cài HexoCrates (9 file tt_*.yml) không khớp tên và tọa độ với 6 block trong blocks.yml.
- Lệnh Tu Tiên và các hệ thống gameplay liên kết qua nội dung hiển thị NPC: Kết nối trực tiếp người chơi tới các lệnh /menu, /tt, /tt ky-nang, /tt do-kiep trangthai, /tt khu-vuc, /tt menu trangbi, /tt tienmon, /tt linhthu, /tt codex, /dokiep, /nhiemvu, /huongdan, /code (TurtleGiftCode), /ecraft (EpicCraftCustom).
- Floodgate / Bedrock (suy luận từ messages.yml): Trong file thông báo có mã lý do debug.reason.bedrock cho thấy plugin có kiểm tra người chơi Bedrock để bỏ qua hiệu ứng packet TextDisplay không tương thích.
- Folia / Purpur: Có cấu hình cache.folia.periodic-refresh-enabled: false cho thấy plugin có nhánh hỗ trợ an toàn luồng cho Folia/Purpur.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- 18/45 UUID NPC trong lookup/fancynpcs.yml là dữ liệu rác (orphaned): Các UUID này không còn tồn tại trong FancyNpcs/npcs.yml, cần dọn dẹp để tránh rối file cấu hình và gây nhầm lẫn khi bảo trì.
- Lệch đồng bộ giữa lookup/blocks.yml và HexoCrates: 6 rương khai báo trong blocks.yml (crate_block, crate_hoa_than, crate_kiem_bay, crate_linh_nguyen, crate_linh_thu, crate_ruong_van_co_tri_an) không có trong thư mục HexoCrates/crates/ (hiện chỉ có 9 rương tt_*.yml). Nếu plugin không hook được HexoCrates, các biến {crate_rewards} có nguy cơ không điền được dữ liệu thực hoặc hiển thị sai rương.
- Chính tả và đồng bộ song ngữ trong fancynpcs.yml chưa hoàn thiện: Nhiều mục tiếng Anh (en) bị để nguyên chữ tiếng Việt không dịch (ví dụ: ĐẤU GIÁ, MENU TU TIÊN, TỔ ĐỘI, HỆ THỂ TU, GIÁP SỰ KIỆN, TIÊN NGỌC CÁC), và 7 NPC nhóm cuối dùng format khác hẳn 38 NPC trước đó (thiếu offsets và textdisplay override, chỉ dùng placeholder /tt ky-nang, /tt do-kiep trangthai).
- Trùng lặp whitelist thế giới không cần thiết: Cả config.yml và blocks.yml đều liệt kê cả spawn lẫn Spawn, Dungeon lẫn dungeon dù đã bật case-insensitive: true.
- File JAR và thư mục dữ liệu có dấu hiệu dở dang trong snapshot: jar_descriptor gặp lỗi unpack requires a buffer of 32 bytes nên không kiểm tra được plugin.yml/byte-code, và trong thư mục LeDatLookUP trên server còn tồn tại 1 file tạm .part-ea0ad0b99d7f41459402bc8b5a763c71 (có thể do quá trình tải/đồng bộ file chưa hoàn tất hoặc bị cắt ngang).
- Hai tính năng đã bật nhưng chưa sử dụng: holograms.yml và rotating-displays.yml đều bật enabled: true và chạy viewer-tracking/cache nhưng entries đang rỗng ({}), có thể tắt nếu không dùng để tối ưu tài nguyên scan.
