# Kênh Báo Cáo Plugin: LeDatTooltips (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledattooltips`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatTooltips-1.3-merge-enchant-excellent.jar`
- **Nhóm chức năng**: Giao diện vật phẩm (Tooltip), Giám định cổ vật và Quản lý ô phù phép (MMOItems)
- **Trạng thái**: Đang hoạt động với lõi Tooltip đa trang, Giám Định Cổ Vật (/unidentified) và Phù Chú Mở Ô (extra-slot-items: true); các module phù phép và GUI ô phù phép (enchant-lore, excellent-enchants, enchant-slots, enchant-gui, deenchanter, page-one.stats) đang tắt trong config.yml.

## 1. Vai Trò & Tóm Tắt
LeDatTooltips (JAR LeDatTooltips-1.3-merge-enchant-excellent.jar, 5.533.339 byte, tác giả zonecluck theo LEDAT_README.txt) là plugin phân trang tooltip cho 518 vật phẩm MMOItems bằng gói tin ảo SET_SLOT (PacketEvents), kết hợp hệ thống Giám Định Cổ Vật (/unidentified) dùng phí Vault và vật phẩm Phù Chú Mở Ô phù phép (extra-slot-items). Trên server1_7943d656, các module hiển thị và giới hạn phù phép nội bộ (enchant-lore, excellent-enchants, enchant-slots, enchant-gui, deenchanter, page-one.stats) đã được tắt để nhường cho MMOItems và LeDatPrettyEnchants.

## 2. Dùng Cho Việc Gì Trong Gameplay
Plugin đóng vai trò kép trong server Tu Tiên / MMORPG Cultivation: (1) Bổ trợ tra cứu và so sánh trang bị Tu Tiên ngay trong túi đồ thông qua thao tác nhấn phím F (Trang 1 giữ nguyên chỉ số MMOItems + LeDatPrettyEnchants, Trang 2 đối chiếu chỉ số với vật phẩm tham chiếu bậc dưới hoặc trang bị cùng loại, Trang 3 hiển thị phân loại, phẩm giai, yêu cầu cấp, hướng dẫn rèn/khảm ngọc và hướng dẫn giám định); (2) Cung cấp tính năng Giám Định Cổ Vật (/unidentified) để người chơi tiêu hao Linh Thạch và mở khóa nguyên liệu luyện khí (TT_FORGE_ORE_*), vũ khí, giáp trụ, pháp bảo, ngọc bội, nhẫn từ 6 loại Cổ Vật Chưa Giám Định; (3) Cung cấp vật phẩm Phù Chú Mở Ô (+1) để mở rộng giới hạn ô phù phép cho trang bị.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tooltip đa trang (config.yml): nhấn phím F (đổi tay phụ) khi trỏ chuột vào vật phẩm trong túi đồ cá nhân (only-player-inventory: true) để chuyển giữa 3 trang thông tin qua fake packet SET_SLOT mà không sửa lore gốc của vật phẩm.
- Chống spam và danh sách chặn (config.yml): debounce-ms: 75, reset-page-on-close: true, reset-page-on-item-change: true, chặn ANVIL và BEACON, fallback-to-vanilla-on-error: true.
- Bộ nhớ đệm và hiển thị (config.yml): cache bật với page-cache-size: 500 và expire-after-seconds: 300; bật show-page-indicator, show-switch-hint và hide-unchanged-compare-stats; tắt page-one.stats vì MMOItems và LeDatPrettyEnchants đã render Trang 1 đầy đủ.
- Quản lý module (config.yml): chỉ bật extra-slot-items (true); tắt toàn bộ enchant-lore, excellent-enchants, enchant-slots, enchant-gui và deenchanter (đều false).
- Giám định cổ vật (unidentified.yml): giao diện 6 hàng (54 ô) với hiệu ứng quay 35 khung hình (initial-speed: 1, max-speed: 12, speed-decay: 1.15), âm thanh BLOCK_NOTE_BLOCK_PLING và ENTITY_PLAYER_LEVELUP kèm pháo hoa khi hoàn tất, nhắc subtitle mỗi 60 ticks.
- Hệ thống ô phù phép trong cấu hình dự phòng (enchant-slots.yml, đang tắt): hỗ trợ đọc/ghi PDC cũ của EnchantmentSlots và key mới, giới hạn mặc định 3 ô và tối đa 10 ô, chia bậc MMOItems từ trash (3 ô) đến mythic/thanpham (10 ô, riêng SWORD thanpham ghi 11), tốn 1 đến 3 ô tùy phù phép (ví dụ mending: 2, rage: 2, vampire: 3, thrifty: 2).
- Đa ngôn ngữ (enchant-lore.yml và thư mục languages/): có sẵn 13 tệp ngôn ngữ (bao gồm vi_VN.yml, en_US.yml, zh_CN.yml, ja_JP.yml, ko_KR.yml, ru_RU.yml, fr_FR.yml, de_DE.yml, es_ES.yml, pt_BR.yml, id_ID.yml, th_TH.yml, tr_TR.yml) nhưng module enchant-lore đang tắt.

## 4. Lệnh & Quyền Chính
- /ledat reload (alias /ldt reload) - quyền ledat.command.reload: tải lại toàn bộ cấu hình, xóa cache và session.
- /ledat debug (alias /ldt debug) - quyền ledat.command.debug: kiểm tra vật phẩm trên tay (có phải MMOItem không, item key, fingerprint, trang khả dụng, tham chiếu so sánh).
- /ledat enchant info: xem số ô phù phép đã lưu, đã sử dụng và số lượng phù phép trên vật phẩm đang cầm.
- /ledat enchant open: mở GUI Ô Phù Phép (hiện đang báo tắt trong enchant-gui.yml).
- /ledat enchant setslots <số>: đặt giới hạn ô phù phép cho vật phẩm trên tay chính (phạm vi 0 đến max).
- /ledat enchant addslots <số>: cộng thêm ô phù phép cho vật phẩm trên tay chính (phạm vi 1 đến 100).
- /ledat enchant giveitem <player> <id> [amount]: cấp vật phẩm mở ô phù phép (ví dụ id basic, số lượng 1 đến 2304).
- /unidentified: mở giao diện Giám Định Cổ Vật 54 ô (quyền kiểm tra qua key messages.yml unidentified.no-permission, chỉ dành cho người chơi).
- Quyền gốc ghi nhận trong LEDAT_README.txt: ledat.command (mặc định op), ledat.command.reload, ledat.command.debug. Tệp descriptor trong JAR bị lỗi đọc metadata (unpack requires a buffer of 32 bytes) nên danh sách permission chi tiết của /ledat enchant và /unidentified không đọc được từ JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- items.yml (518 vật phẩm MMOItems thuộc 43 nhóm): ARMOR (180), MATERIAL (38), CONSUMABLE (33), SWORD (25), HONHOAN_II (24), HONHOAN_III (24), SKIN (24), BOW (20), STAFF (20), PHAPBAO (15), CATALYST (12), GEM_STONE (9), AXE (7), TOME (7), TOOL (6), SKILL_DUOCTU (6), SKILL_PHAPTU (6), DAGGER (5), GREATSWORD (5), SHIELD (5), HONHOAN (4), MISCELLANEOUS (4), SKILL_THETU (4), WAND (4), BLOCK (3), HAMMER (3), OFF_CATALYST (3), CROSSBOW (2), HALBERD (2), KATANA (2), MUSKET (2), RING (2), SPEAR (2), GAUNTLET (1), GREATAXE (1), GREATHAMMER (1), GREATSTAFF (1), LANCE (1), LONG_SWORD (1), ORNAMENT (1), TALISMAN (1), THRUSTING_SWORD (1), WHIP (1). Có 517 vật phẩm bật enabled: true, 1 vật phẩm tắt (SWORD:HAO_THIEN_TRUY), 391 vật phẩm bật page2/compare nhưng chỉ 115 vật phẩm có compare.reference hợp lệ (như chuỗi giáp TT_FORGE_THIET_TAM -> TT_FORGE_MOC_SINH -> TT_FORGE_THUY_NGAN -> TT_FORGE_HOA_TUY, cung KIM_PHONG_CUNG -> THANH_MOC_CUNG -> THUONG_LAN_CUNG -> XICH_VIEM_CUNG -> TRAN_NHAC_CUNG, chuỗi HONHOAN / HONHOAN_II / HONHOAN_III).
- Menu Giám Định Cổ Vật (/unidentified, unidentified.yml): kích thước 54 ô (6 hàng), tiêu đề dùng glyph tutien_gui_6, nút xác nhận ở ô 13 (POTION khi trống, LIME_DYE khi sẵn sàng, RED_DYE khi thiếu điều kiện), 14 ô đặt vật phẩm (28-34 và 37-43), viền PURPLE/LIME/RED_STAINED_GLASS_PANE.
- MATERIAL:IDENTIFIER1 (Giám Định Phàm Giai I, khoảng cấp 1-10, không yêu cầu level, phí 400 Linh Thạch): TT_FORGE_ORE_THIET_TAM (35%), TT_FORGE_ORE_MOC_SINH (35%), KIM_PHONG_KIEM (8%), KIM_PHONG_CUNG (6%), KIM_PHONG_TRUONG (6%), NHAP_MON_GIAP_1 (3%), NHAP_MON_GIAP_2 (3%), NHAP_MON_GIAP_3 (2%), NHAP_MON_GIAP_4 (2%).
- MATERIAL:IDENTIFIER2 (Giám Định Hạ Giai II, khoảng cấp 10-20, không yêu cầu level, phí 1000 Linh Thạch): TT_FORGE_ORE_THUY_NGAN (35%), TT_FORGE_ORE_HOA_TUY (35%), THANH_MOC_KIEM (8%), THANH_MOC_CUNG (6%), THANH_MOC_TRUONG (6%), LINH_MOC_GIAP_1 (3%), LINH_MOC_GIAP_2 (3%), LINH_MOC_GIAP_3 (2%), LINH_MOC_GIAP_4 (2%).
- MATERIAL:IDENTIFIER3 (Giám Định Trung Giai III, khoảng cấp 20-35, yêu cầu %player_level% >= 20, phí 2000 Linh Thạch): TT_FORGE_ORE_BANG_PHACH (35%), TT_FORGE_ORE_PHONG_VAN (35%), THUONG_LAN_KIEM (8%), THUONG_LAN_CUNG (6%), THUONG_LAN_TRUONG (6%), LUYEN_KHI_GIAP_1 (3%), LUYEN_KHI_GIAP_2 (3%), LUYEN_KHI_GIAP_3 (2%), LUYEN_KHI_GIAP_4 (2%).
- MATERIAL:IDENTIFIER4 (Giám Định Thượng Giai IV, khoảng cấp 35-45, yêu cầu %player_level% >= 35, phí 4000 Linh Thạch): TT_FORGE_ORE_LOI_MACH (35%), TT_FORGE_ORE_DIA_TAM (35%), XICH_VIEM_KIEM (8%), XICH_VIEM_CUNG (6%), XICH_VIEM_TRUONG (6%), LONG_GIAP_1 (3%), LONG_GIAP_2 (3%), LONG_GIAP_3 (2%), LONG_GIAP_4 (2%).
- MATERIAL:IDENTIFIER5 (Giám Định Cực Giai V, khoảng cấp ghi 45-50, yêu cầu %player_level% >= 50, phí 5000 Linh Thạch): TT_FORGE_ORE_QUANG_TINH (25%), TT_FORGE_ORE_NGUYET_ANH (25%), TT_FORGE_ORE_TINH_HA (12%), TT_FORGE_ORE_HU_KHONG (8%), TRAN_NHAC_KIEM (8%), TRAN_NHAC_CUNG (6%), TRAN_NHAC_TRUONG (6%), BA_VUONG_GIAP_1 (3%), BA_VUONG_GIAP_2 (3%), BA_VUONG_GIAP_3 (2%), BA_VUONG_GIAP_4 (2%).
- MATERIAL:IDENTIFIER_DUNGEON (Giám Định Bí Cảnh, nhãn Bí Cảnh - Bổ trợ / 15+, yêu cầu %player_level% >= 15, phí 600 Linh Thạch): TT_FORGE_ORE_QUANG_TINH (22%), TT_FORGE_ORE_NGUYET_ANH (22%), TT_FORGE_ORE_TINH_HA (20%), TT_FORGE_ORE_HU_KHONG (16%), THANH_VAN_AN (PHAPBAO, 8%), THANH_VAN_NGOC_BOI (ORNAMENT, 6%), TU_LINH_NGOC_GIOI (RING, 6%).
- Vật phẩm mở ô phù phép (extra-slot-items.yml): id basic, loại PAPER, tên [Tu Tiên] [Phù Chú Mở Ô (+{add-slots})], cộng thêm 1 ô phù phép với tỷ lệ thành công 100% khi kéo thả vào trang bị.
- Menu Ô Phù Phép (enchant-gui.yml, đang tắt): 27 ô với glyph tutien_gui_3, nền BLACK_STAINED_GLASS_PANE, ô 11 (BOOK - Thông Tin), ô 13 (DIAMOND_SWORD - Trang Bị Đang Xem), ô 15 (ENDER_EYE - Làm Mới), ô 22 (BARRIER - Đóng).

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems và MythicLib: nguồn dữ liệu cho 518 vật phẩm trong items.yml, nguồn vật phẩm trả thưởng trong unidentified.yml và nguồn cấp/loại trang bị cho enchant-slots.yml.
- LeDatPrettyEnchants: được ghi chú trong config.yml là plugin đang đảm nhận render Trang 1 cùng MMOItems, là lý do các module enchant-lore, enchant-slots, enchant-gui và page-one.stats của LeDatTooltips được tắt.
- Vault: dùng để kiểm tra số dư và trừ phí Linh Thạch khi người chơi bấm xác nhận giám định trong /unidentified.
- PlaceholderAPI: đánh giá điều kiện cấp tu luyện (%player_level% >= 15, 20, 35, 50) cho các cổ vật trong unidentified.yml.
- Resource Pack / TuTien GUI glyphs: giao diện sử dụng glyph <glyph:tutien_gui_3> (enchant-gui.yml), <glyph:tutien_gui_6> (unidentified.yml) và ký tự tiền tệ Linh Thạch tùy chỉnh.
- PacketEvents: được shade trực tiếp vào JAR để bắt phím F và gửi fake packet SET_SLOT.
- ExcellentEnchants: có cấu hình hook bằng reflection trong enchant-lore.yml và enchant-slots.yml với namespace excellentenchants, excellent_enchants và ledat, nhưng module này đang tắt và không thấy plugin ExcellentEnchants trong thư mục plugins của server.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lệch điều kiện cấp giữa tooltip và yêu cầu thực tế ở IDENTIFIER5: cả items.yml và unidentified.yml đều ghi khoảng cấp 45-50, nhưng requirements.IDENTIFIER5 lại đặt %player_level% >= 50. Người chơi cấp 45 đến 49 sẽ không giám định được dù mô tả ghi 45-50. Tương tự, IDENTIFIER2 ghi 10-20 nhưng không có ràng buộc level trong requirements.
- Cấu hình Trang 2 bị rỗng tham chiếu trên 276 vật phẩm: trong số 391 vật phẩm bật page2: true và compare.enabled: true trong items.yml, có 276 vật phẩm để compare.reference là chuỗi rỗng (chỉ có 115 vật phẩm có reference hợp lệ). Nếu người chơi nhấn F trên nhóm 276 vật phẩm này, trang so sánh có thể trống hoặc không có giá trị đối chiếu.
- Nguy cơ xung đột trạng thái bật/tắt module phù phép: config.yml tắt enchant-slots và enchant-lore (để dùng LeDatPrettyEnchants), nhưng lại bật extra-slot-items: true. Nếu Phù Chú Mở Ô ghi dữ liệu vào PDC của LeDatTooltips trong khi enchant-lore/enchant-slots tắt, người chơi sẽ không nhìn thấy số ô đã mở rộng hoặc không đồng bộ với LeDatPrettyEnchants.
- Cấu hình dự phòng enchant-slots.yml có giới hạn không nhất quán: limits.max-slots đặt là 10, nhưng tier-slots.providers.MMOItems.type-values.SWORD.thanpham đặt là 11 (vượt trần max-slots nếu module này được bật lại).
- Thiếu thông tin từ JAR descriptor: trình quét gặp lỗi 'unpack requires a buffer of 32 bytes' khi đọc LeDatTooltips-1.3-merge-enchant-excellent.jar, không xác minh được tự động danh sách command, permission, depend/softdepend khai báo trong plugin.yml/paper-plugin.yml.
- Vật phẩm SWORD:HAO_THIEN_TRUY trong items.yml đang đặt enabled: false trong khi vẫn giữ đầy đủ thông tin trang 3, cần đối chiếu xem là tắt có chủ đích hay sót cấu hình.
- Giới hạn only-player-inventory: true giúp tránh xung đột với các GUI bên ngoài như zMenu, AxVaults, AxTrade và chặn sẵn ANVIL/BEACON, nhưng người chơi sẽ không nhấn F xem trang tooltip được khi đang mở rương hoặc shop.
