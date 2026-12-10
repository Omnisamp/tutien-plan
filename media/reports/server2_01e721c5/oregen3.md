# Kênh Báo Cáo Plugin: Oregen3 (server2_01e721c5)

- **Mã kênh (Unit ID)**: `oregen3`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Hệ thống sinh khoáng sản và nâng cấp máy farm đảo (Skyblock Ore Generator)
- **Trạng thái**: Đã cấu hình và đang hoạt động (snapshot chỉ có 2 tệp config.yml và upgrades.yml, không kèm tệp JAR trong gói trích xuất).

## 1. Vai Trò & Tóm Tắt
Oregen3 trên server2_01e721c5 là phiên bản tùy biến mở rộng của plugin sinh quặng Skyblock, chịu trách nhiệm tạo đá, quặng vanilla và khối khoáng sản tự động tại đảo theo 7 cấp (Tier 0 đến Tier 6), tích hợp hiển thị đếm ngược tái sinh, khóa cảnh giới tu tiên, rơi nguyên liệu MMOItems và giao diện nâng cấp bằng Linh Thạch.

## 2. Dùng Cho Việc Gì Trong Gameplay
Là hệ thống tạo tài nguyên khởi đầu và farm nguyên liệu chính trên đảo Skyblock. Người chơi đặt nước chảy qua các hàng rào gỗ trên đảo để tạo đá cuội, quặng vanilla và các khối khoáng sản giá trị cao. Sau khi đào, vị trí quặng tự động tái sinh sau thời gian chờ (mặc định 5 giây với waterBlock) kèm hiệu ứng đếm ngược trực quan. Người chơi sử dụng Linh Thạch trong /oregen3 upgrade để nâng tốc độ tái sinh (Linh Mạch) và mở khóa cấp độ máy sinh quặng cao hơn (Tier 1 đến Tier 6), từ đó thu thập nguyên liệu MMOItems phục vụ rèn trang bị, chế tạo cuốc và nâng cấp Tiên Phủ.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chế độ kích hoạt (mode): chỉ bật waterBlock: true, tắt lavaBlock: false và waterLava: false. Sinh quặng khi nước chảy chạm các loại hàng rào gỗ trong danh sách blocks: OAK_FENCE, ACACIA_FENCE, BIRCH_FENCE, DARK_OAK_FENCE.
- Xử lý bất đồng bộ và giới hạn (global): bật asyncListener: true (useJavaAsyncScheduler: false), maxBlockPlacePerTick: 0 (không giới hạn số block đặt mỗi tick), world.enabled: false (áp dụng toàn bộ thế giới, danh sách mẫu world1 và world2 đang tắt), sound.enabled: false.
- Tự động tái sinh (check-regen): bật enabled: true với thời gian chờ waterBlock: 100 ticks (5 giây), lavaBlock: 200 ticks, waterLava: 200 ticks. preventOverrideBlocks: false.
- Hiệu ứng xem trước tái sinh (regeneration-preview): bật enabled: true, thu phóng từ min-scale 0.05 đến max-scale 1.0 theo chu kỳ tick-interval: 1, brightness: 6, kèm chữ đếm ngược &e{seconds}s (decimal-format: 0.0, height: 1.15, scale: 0.6, target-range: 6.0, see-through: true, rise-distance: 0.35, fade-duration: 15, interpolation-duration: 1, teleport-duration: 1).
- Tier 0 (default, tên Tier 0): không yêu cầu quyền, sinh COBBLESTONE với trọng số 100.0.
- Tier 1 (tier1, quyền oregen3.tier.1, priority 1, realm-required 2): COBBLESTONE 60.0, COAL_ORE 25.0, IRON_ORE 10.0, GOLD_ORE 5.0. Rơi thêm MMOItems (replace: false): PHAM_QUANG (1), HA_QUANG (0.5), TRUNG_QUANG (0.2).
- Tier 2 (tier2, quyền oregen3.tier.2, priority 2, realm-required 3): COBBLESTONE 35.0, COAL_ORE 20.0, COPPER_ORE 18.0, IRON_ORE 16.0, GOLD_ORE 10.0, REDSTONE_ORE 8.0, LAPIS_ORE 8.0, DIAMOND_ORE 5.0, EMERALD_ORE 5.0, DEEPSLATE_COAL_ORE 8.0, DEEPSLATE_COPPER_ORE 7.0, DEEPSLATE_IRON_ORE 7.0, DEEPSLATE_GOLD_ORE 5.0, DEEPSLATE_REDSTONE_ORE 4.0, DEEPSLATE_LAPIS_ORE 4.0, DEEPSLATE_DIAMOND_ORE 2.5, DEEPSLATE_EMERALD_ORE 2.5, NETHER_QUARTZ_ORE 5.0, NETHER_GOLD_ORE 4.0, ANCIENT_DEBRIS 1.0. Rơi thêm MMOItems (replace: false): PHAM_QUANG (1.0), HA_QUANG (1), TRUNG_QUANG (1), THUONG_QUANG (0.5), CUC_QUANG (0.5), LINH_THACH_QUANG (0.2).
- Tier 3 (tier3, quyền oregen3.tier.3, priority 3, realm-required 4): COAL_ORE 20.0, COPPER_ORE 18.0, IRON_ORE 20.0, GOLD_ORE 15.0, REDSTONE_ORE 12.0, LAPIS_ORE 12.0, DIAMOND_ORE 10.5, EMERALD_ORE 7.0, DEEPSLATE_COAL_ORE 12.0, DEEPSLATE_COPPER_ORE 11.0, DEEPSLATE_IRON_ORE 10.0, DEEPSLATE_GOLD_ORE 8.0, DEEPSLATE_REDSTONE_ORE 7.0, DEEPSLATE_LAPIS_ORE 7.0, DEEPSLATE_DIAMOND_ORE 5.0, DEEPSLATE_EMERALD_ORE 3.5, NETHER_QUARTZ_ORE 10.0, NETHER_GOLD_ORE 8.0, ANCIENT_DEBRIS 3.5, COAL_BLOCK 20.0, IRON_BLOCK 7.0, GOLD_BLOCK 7.0. Đặt drops.replace: true (tắt rơi block vanilla), chỉ rơi MMOItems: HA_QUANG (1), TRUNG_QUANG (1), THUONG_QUANG (1), CUC_QUANG (1), LINH_THACH_QUANG (0.5), HUYEN_THIET (0.5), TINH_KIM (0.2).
- Tier 4 (tier4, quyền oregen3.tier.4, priority 4, không có realm-required): COAL_ORE 10.0, COPPER_ORE 12.0, IRON_ORE 16.0, GOLD_ORE 14.0, REDSTONE_ORE 12.0, LAPIS_ORE 12.0, DIAMOND_ORE 10.5, EMERALD_ORE 7.0, DEEPSLATE_COAL_ORE 10.0, DEEPSLATE_COPPER_ORE 10.0, DEEPSLATE_IRON_ORE 12.0, DEEPSLATE_GOLD_ORE 10.0, DEEPSLATE_REDSTONE_ORE 9.0, DEEPSLATE_LAPIS_ORE 9.0, DEEPSLATE_DIAMOND_ORE 7.0, DEEPSLATE_EMERALD_ORE 5.0, NETHER_QUARTZ_ORE 12.0, NETHER_GOLD_ORE 10.0, ANCIENT_DEBRIS 7.0, GOLD_BLOCK 17.5, IRON_BLOCK 10.5, DIAMOND_BLOCK 10.5, EMERALD_BLOCK 7.0. Rơi thêm MMOItems (replace: false): THUONG_QUANG (1), CUC_QUANG (1), LINH_THACH_QUANG (1), HUYEN_THIET (1), TINH_KIM (1), LONG_TINH (0.5), NETHERITE (0.5), TIEN_QUANG (0.2).
- Tier 5 (tier5, quyền oregen3.tier.5, priority 5, không có realm-required): COAL_ORE 6.0, COPPER_ORE 8.0, IRON_ORE 12.0, GOLD_ORE 14.0, REDSTONE_ORE 12.0, LAPIS_ORE 12.0, DIAMOND_ORE 10.5, EMERALD_ORE 10.5, DEEPSLATE_COAL_ORE 8.0, DEEPSLATE_COPPER_ORE 8.0, DEEPSLATE_IRON_ORE 10.0, DEEPSLATE_GOLD_ORE 10.0, DEEPSLATE_REDSTONE_ORE 9.0, DEEPSLATE_LAPIS_ORE 9.0, DEEPSLATE_DIAMOND_ORE 8.0, DEEPSLATE_EMERALD_ORE 8.0, NETHER_QUARTZ_ORE 14.0, NETHER_GOLD_ORE 12.0, ANCIENT_DEBRIS 10.5, GOLD_BLOCK 21.0, IRON_BLOCK 14.0, DIAMOND_BLOCK 10.5, EMERALD_BLOCK 10.5. Rơi thêm MMOItems (replace: false): giống hệt Tier 4.
- Tier 6 (tier6, quyền oregen3.tier.6, priority 6, không có realm-required): COAL_ORE 4.0, COPPER_ORE 5.0, IRON_ORE 8.0, GOLD_ORE 10.0, REDSTONE_ORE 10.0, LAPIS_ORE 10.0, DIAMOND_ORE 14.0, EMERALD_ORE 14.0, DEEPSLATE_COAL_ORE 6.0, DEEPSLATE_COPPER_ORE 6.0, DEEPSLATE_IRON_ORE 8.0, DEEPSLATE_GOLD_ORE 9.0, DEEPSLATE_REDSTONE_ORE 8.0, DEEPSLATE_LAPIS_ORE 8.0, DEEPSLATE_DIAMOND_ORE 12.0, DEEPSLATE_EMERALD_ORE 12.0, NETHER_QUARTZ_ORE 14.0, NETHER_GOLD_ORE 12.0, ANCIENT_DEBRIS 14.0, DIAMOND_BLOCK 21.0, EMERALD_BLOCK 21.0, NETHERITE_BLOCK 24.5. Rơi thêm MMOItems (replace: false): CUC_QUANG (1), LINH_THACH_QUANG (1), HUYEN_THIET (1), TINH_KIM (1), LONG_TINH (1), NETHERITE (0.5), TIEN_QUANG (0.5), THAN_QUANG (0.2).

## 4. Lệnh & Quyền Chính
- /oregen3 help : Mở trang hướng dẫn sử dụng lệnh của plugin.
- /oregen3 reload : Tải lại tệp cấu hình config.yml.
- /oregen3 info [player] : Mở giao diện xem tỷ lệ sinh quặng tại đảo đang đứng hoặc của người chơi chỉ định.
- /oregen3 edit : Mở trình chỉnh sửa generator trực tiếp trong game.
- /oregen3 upgrade : Mở giao diện nâng cấp Linh Mạch và Generator Tier bằng Linh Thạch.
- Quyền oregen3.tier.1 đến oregen3.tier.6 : Mở khóa từng cấp máy sinh quặng tương ứng, được cấp tự động qua lệnh LuckPerms khi nâng cấp trong GUI.
- Quyền mặc định theo mô tả cấu hình: oregen3.generator.<ten_generator> nếu không khai báo khóa permission riêng.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu nâng cấp (upgrade-gui): tiêu đề &8Nâng cấp Gen | MineRua.com, kích thước 27 ô, viền trang trí GRAY_STAINED_GLASS_PANE tại các ô 0 đến 8 và 18 đến 26. Âm thanh thành công ENTITY_PLAYER_LEVELUP, thất bại ENTITY_VILLAGER_NO.
- Mục nâng cấp Linh Mạch (slot 10, vật phẩm DIAMOND_PICKAXE): tăng 20.0% tốc độ tái sinh mỗi cấp, tối đa 50 cấp, chi phí khởi điểm 500 Linh Thạch, tăng thêm 5500 mỗi cấp, áp dụng cho chủ đảo.
- Mục nâng cấp Generator Tier (slot 16, vật phẩm EMERALD): nâng cấp Tier của gen tối đa cấp 6, chi phí khởi điểm 50000 Linh Thạch, tăng thêm 100000 mỗi cấp, hiển thị danh sách quặng qua placeholder {ores} và cấp quyền LuckPerms.
- Menu xem tỷ lệ (/oregen3 info): tiêu đề &eChances, mỗi block hiển thị lore &6Chances: &e%chance%&6% kèm tên tiếng Việt từ mục material-display (gồm 26 loại từ Đá Cuội đến Khối Netherite).
- Danh sách 12 vật phẩm MMOItems rơi từ quặng: Phàm Quặng (PHAM_QUANG), Hạ Quặng (HA_QUANG), Trung Quặng (TRUNG_QUANG), Thượng Quặng (THUONG_QUANG), Cực Quặng (CUC_QUANG), Tiên Quặng (TIEN_QUANG), Thần Quặng (THAN_QUANG), Linh Thạch Quặng (LINH_THACH_QUANG), Huyền Thiết (HUYEN_THIET), Tinh Kim (TINH_KIM), Long Tinh (LONG_TINH), Netherite Tinh (NETHERITE).
- Dữ liệu lưu trữ upgrades.yml: đang ghi nhận 5 UUID người chơi có lịch sử nâng cấp, trong đó có tài khoản đã đạt mức tối đa tier 6.0 và linhmach 50.0.

## 6. Liên Kết Hệ Sinh Thái Plugin
- SuperiorSkyblock2: cấu hình hooks.skyblock.getGeneratorMode: owner (ignoreOfflinePlayers: false) để lấy cấp độ generator theo quyền của chủ đảo kể cả khi offline. Thông báo noIsland nhắc người chơi về tiên đảo (/is). Trong SuperiorSkyblock2/menus/upgrades.yml có định nghĩa mẫu mục Nâng cấp Gen (ký hiệu *) nhưng chưa được gắn vào bố cục pattern hiển thị.
- Vault và LuckPerms: hooks.Vault liệt kê LuckPerms trong pluginAsyncList để kiểm tra quyền bất đồng bộ, đồng thời xử lý trừ tiền tệ Linh Thạch khi nâng cấp và chạy lệnh lp user %player% permission set oregen3.tier.%level% khi lên Tier.
- MMOItems: liên kết trực tiếp 12 vật phẩm loại MATERIAL làm phần thưởng rơi thêm khi đào quặng (PHAM_QUANG, HA_QUANG, TRUNG_QUANG, THUONG_QUANG, CUC_QUANG, TIEN_QUANG, THAN_QUANG, LINH_THACH_QUANG, HUYEN_THIET, TINH_KIM, LONG_TINH, NETHERITE). Các nguyên liệu này được sử dụng tiếp trong TuTienForge, TurtleIsland và EpicCraftCustom.
- Hệ thống Tu Tiên (TuTien): sử dụng khóa tùy biến realm-required (mức 2, 3, 4 ở Tier 1, 2, 3) để ràng buộc điều kiện cảnh giới của người chơi.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu tệp JAR trong snapshot (plugin_dir_only): bản Oregen3 này đã được chỉnh sửa mã nguồn khá nhiều so với bản gốc (bổ sung regeneration-preview, realm-required, drops.items móc MMOItems, upgrade-gui và tệp upgrades.yml). Cần giữ đúng tệp JAR tùy biến khi bảo trì hoặc di chuyển máy chủ.
- Lỗi logic drops.replace ở Tier 3: tất cả các cấp Tier 1, Tier 2, Tier 4, Tier 5 và Tier 6 đều đặt drops.replace: false, riêng Tier 3 đặt drops.replace: true khiến người chơi khi lên Tier 3 bị mất toàn bộ vật phẩm và block quặng vanilla khi đào. Đây là điểm bất hợp lý rõ rệt trong lộ trình nâng cấp.
- Trùng lặp bảng drop MMOItems giữa Tier 4 và Tier 5: cả hai cấp đều sử dụng cùng danh sách 8 vật phẩm và cùng tỷ lệ (từ THUONG_QUANG 1 đến TIEN_QUANG 0.2), làm giảm giá trị khác biệt về nguyên liệu tu tiên khi nâng lên Tier 5.
- Thiếu đồng bộ ràng buộc realm-required: chỉ Tier 1, Tier 2 và Tier 3 có khóa realm-required (tương ứng 2, 3, 4), trong khi Tier 4, Tier 5 và Tier 6 không khai báo giới hạn cảnh giới.
- Rủi ro hiệu năng khi farm số lượng lớn: global.generators.world.enabled đang tắt (false), maxBlockPlacePerTick đặt 0 (không giới hạn), đồng thời bật check-regen (100 ticks) và regeneration-preview với tick-interval: 1 và interpolation-duration: 1. Nếu nhiều người chơi xây máy farm nhiều ô cùng lúc, việc cập nhật hiệu ứng hiển thị mỗi tick có thể gây tải CPU và băng thông gói tin.
- Chưa đồng bộ ngôn ngữ và còn tên thương hiệu cũ: tiêu đề upgrade-gui vẫn còn chữ MineRua.com; các thông báo lệnh help, reload, info, edit, noPermission và tiêu đề menu Chances vẫn để tiếng Anh mặc định trong khi phần upgrade đã Việt hóa.
- Liên kết menu đảo chưa hoàn chỉnh: trong SuperiorSkyblock2/menus/upgrades.yml có khai báo mục Nâng cấp Gen nhưng không đưa vào pattern hiển thị, và không thấy menu nào khác gọi trực tiếp /oregen3 upgrade trong các tệp cấu hình thu thập được.
- Lưu trữ tiến trình theo UUID cá nhân: upgrades.yml lưu cấp linhmach và tier theo UUID từng người chơi, trong khi chế độ gen đảo dùng getGeneratorMode: owner. Nếu đảo đổi chủ sở hữu, cấp nâng cấp cũ không tự động đi theo đảo.
