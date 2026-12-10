# Kênh Báo Cáo Plugin: FastAsyncWorldEdit (server1_7943d656)

- **Mã kênh (Unit ID)**: `fastasyncworldedit`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `FastAsyncWorldEdit-Paper-2.15.0.jar`
- **Nhóm chức năng**: Công cụ quản trị xây dựng và xử lý bản đồ bất đồng bộ (World Editing / Infrastructure)
- **Trạng thái**: Hoạt động ổn định ở mức cơ bản, cần tinh chỉnh cấu hình bảo mật và hiệu năng trước khi vận hành lâu dài.

## 1. Vai Trò & Tóm Tắt
FastAsyncWorldEdit (bản Paper 2.15.0) đóng vai trò là hạ tầng chỉnh sửa bản đồ và tài nguyên schematic bất đồng bộ cho đội ngũ quản trị/xây dựng trên server Purpur 1.21.11. Cấu hình hiện tại phần lớn giữ mặc định của FAWE nhưng đã kích hoạt lưu clipboard và lịch sử trên ổ đĩa (225 tệp .bd, 30 tệp schematic), bật giới hạn vùng và ngưỡng bảo vệ RAM, đồng thời chưa tinh chỉnh một số điểm an toàn và hiệu năng cho môi trường vận hành thực tế.

## 2. Dùng Cho Việc Gì Trong Gameplay
FastAsyncWorldEdit là công cụ hậu trường dành cho Admin và Builder xây dựng, sửa địa hình, sao chép và dán công trình (.schem / .schematic) mà không gây giật lag luồng xử lý chính của server. Trong gameplay server Tu Tiên / MMORPG, plugin này KHÔNG cung cấp vật phẩm cho người chơi, không tạo rương, không có tỷ lệ rơi đồ, không có cửa hàng, không có quái vật hay menu cho game thủ. Giá trị của nó nằm ở việc giúp đội ngũ vận hành thi công các khu vực như spawn, động phủ, phụ bản, boss arena, tháp leo và khôi phục bản đồ nhanh chóng; số lượng 225 tệp lịch sử .bd và 30 tệp schematic (.schem, .schematic) trong thư mục plugin cho thấy server đã sử dụng FAWE thường xuyên trong quá trình dựng map.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản và thư mục: FastAsyncWorldEdit-Paper-2.15.0.jar (15,036,793 bytes), thông tin build trong config.yml ghi nhận ngày Tue Feb 10 00:00:00 UTC 2026, commit fa6c8d3b, platform Bukkit. Thư mục dữ liệu có 258 tệp (20,980,607 bytes) gồm 225 tệp lịch sử .bd, 28 tệp .schem, 2 tệp .schematic, 2 tệp .yml và 1 tệp .json.
- Xử lý hàng đợi và đa luồng (queue): parallel-threads = 4, target-size = 32, thread-target-size-percent = 50, extra-time-ms = 0, preload-chunk-count = 512, pool = true, async-chunk-load-write = true, progress.display = false.
- Bảo vệ bộ nhớ RAM: max-memory-percent = 95 (hủy edit không phải admin khi RAM vượt 95%), slower-memory-percent = 80 (làm chậm đọc/ghi chunk bất đồng bộ khi RAM đạt 80%).
- Lịch sử và Clipboard lưu trên ổ đĩa: history.use-disk = true, history.use-database = true, combine-stages = true, send-before-history = true, compression-level = 3, buffer-size = 531441, xóa lịch sử sau 7 ngày (delete-after-days: 7), xóa lịch sử RAM khi thoát (delete-on-logout: true), giữ lịch sử trên ổ đĩa khi thoát (delete-disk-on-logout: false), store-redo = true. Clipboard lưu trên ổ đĩa với compression-level = 1, save-clipboard-nbt-to-disk = true, delete-after-days = 1, delete-on-logout = false, lock-clipboard-file = false.
- Ánh sáng và Entity: lighting.async = true, lighting.delay-packet-sending = true, lighting.mode = 1 (Optimal), lighting.remove-first = true. Trong mục experimental đang bật persistent-brushes = true, keep-entities-in-blocks = true, remove-entity-from-world-on-chunk-fail = true, improved-entity-edits = true, undo-batch-size = 128; tắt anvil-queue-mode, allow-tick-fluids và use-vector-api.
- Giới hạn nhóm mặc định (limits.default): max-actions = 1, max-changes = 50,000,000, max-checks = 50,000,000, max-fails = 50,000,000, max-iterations = 1000, max-entities = 1337, max-radius = -1, max-butcher-radius = -1, max-super-pickaxe-size = 5, max-brush-radius = 100, max-blockstates = 1337, max-expression-ms = 50, inventory-mode = 0 (chế độ creative, không trừ block trong túi đồ), fast-placement = true, confirm-large = true (> 16,384 chunk), restrict-to-safe-range = true (+/- 30 triệu block), restrict-history-to-regions = true.
- Block bị cấm trong edit (disallowed-blocks trong cả config.yml và worldedit-config.yml): minecraft:wheat, minecraft:fire, minecraft:redstone_wire (áp dụng toàn diện qua universal-disallowed-blocks: true).
- Giới hạn tick và kết nối web: tick-limiter.enabled = false (chưa bật bộ giới hạn falling: 64, physics-ms: 10, items: 256 mỗi 20 tick). Kết nối schematic web trỏ về schem.intellectualsites.com/fawe/ và api.schematic.cloud/, chỉ cho phép tải ảnh từ i.imgur.com tối đa 5 giây và 8,294,400 pixels (3840x2160).
- Ngôn ngữ và ghi log: lang/strings.json (672 dòng) hoàn toàn bằng tiếng Anh ASCII với prefix &8(&4&lFAWE&8)&7 {0}, không có tiếng Việt. worldedit-config.yml đang tắt log lệnh (logging.log-commands: false), bật server-side-cui: true, tắt command-block-support: false và allow-symbolic-links: false.

## 4. Lệnh & Quyền Chính
- Thành phần lệnh đang bật: enabled-components.commands = true trong config.yml, no-double-slash = false và no-op-permissions = false trong worldedit-config.yml.
- Các lệnh được nhắc tới trực tiếp trong cấu hình và file ngôn ngữ: /wea, //fast, //set, //count, //brush (như //brush smooth), //sphere, //calc, /confirm, /redo, //paste.
- Công cụ chọn vùng và di chuyển mặc định (worldedit-config.yml): wand-item là minecraft:wooden_axe, navigation-wand.item là minecraft:compass với khoảng cách tối đa 100 block.
- Quyền được đề cập trong config.yml: fawe.bypass (bỏ qua giới hạn RAM và vùng), fawe.<plugin> (cho phép chỉnh sửa trong vùng của plugin bảo vệ như WorldGuard), fawe.limit.<ten_nhom> (gán nhóm giới hạn riêng), worldedit.anyblock (lưu ý trong comment là bị bỏ qua bởi disallowed-blocks).
- Trong snapshot của plugin LuckPerms không thấy node quyền fawe.* hay worldedit.* nào được gán sẵn, và jar_descriptor bị lỗi unpack (unpack requires a buffer of 32 bytes) nên không đọc được bảng commands/permissions từ plugin.yml bên trong JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm sử dụng nội bộ cho Builder/Admin: minecraft:wooden_axe (dùng làm wand chọn tọa độ Pos1/Pos2) và minecraft:compass (navigation-wand di chuyển nhanh tối đa 100 block). Không có vật phẩm gameplay, trang bị hay đan dược Tu Tiên nào trong plugin này.
- Rương, tỷ lệ rơi đồ, quái vật, shop, menu GUI: Không có. FastAsyncWorldEdit là plugin chỉnh sửa thế giới qua lệnh và CUI, không có hệ thống crate, loot table, mob, shop hay chest GUI.
- Tài nguyên bản đồ trong thư mục plugin (theo dir_report): có 28 tệp .schem, 2 tệp .schematic và 225 tệp lịch sử .bd (không có danh sách tên cụ thể từng tệp vì các tệp nhị phân này đã được bỏ qua khi trích xuất snapshot).

## 6. Liên Kết Hệ Sinh Thái Plugin
- WorldGuard: config.yml bật region-restrictions = true, mode = MEMBER, allow-blacklists = false, worldguard-region-blacklist = false, restrict-history-to-regions = true. Snapshot ghi nhận WorldGuard đang quản lý 15 thư mục thế giới gồm Dungeon, MMORPG, SuperiorWorld, TienPhuWorld, WordBoss, rozen_tower, spawn, test, tutien_dongphu, tutien_simulator, tutien_zones, tutorial, world, world_nether, world_the_end.
- Nexo: trong Nexo/settings.yml, mục WorldEdit đang để fawe_hook = false, customblock_mechanic = false, furniture_mechanic = false, nghĩa là FAWE hiện chưa tích hợp xử lý custom block và furniture của Nexo.
- TuTienCore: trong TuTienCore/map-assets/kit/manifest.json (364 schematic Sponge v3) và TuTienCore/config.yml (mục mapgen.schematics) có sử dụng định dạng .schem và ghi chú quy chuẩn Sponge Offset tương thích lệnh //paste của WorldEdit/FAWE để dựng map hub, zone-01 và các công trình Tu Tiên.
- LeDatGarden: trong LeDatGarden/schematics.yml có khai báo các tệp .schem (như tree-lv1.schem đến tree-lv8.schem, oak-sprout.schem đến oak-ascended.schem, tree-t2-lv1.schem...) nhưng ghi chú rõ là plugin tự đọc thành fake blocks theo từng người xem, không phụ thuộc trực tiếp vào thao tác đặt block của FAWE.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Giới hạn nhóm default quá rộng nếu builder không phải Admin thuộc nhóm này: max-changes = 50,000,000, max-brush-radius = 100, max-radius = -1 (không giới hạn bán kính //sphere), allow-legacy = true. Cần tạo nhóm limits riêng (qua quyền fawe.limit.<nhom>) nếu cấp quyền WorldEdit cho Builder hoặc Staff cấp dưới.
- Không ghi log lệnh và chưa tắt notification: worldedit-config.yml đang đặt logging.log-commands = false và config.yml bật notify-update-ingame = true. Khi có nhiều staff dùng lệnh sửa map, việc tắt log lệnh gây khó truy vết sai sót hoặc lạm dụng quyền.
- Giá trị mẫu mặc định vẫn còn sót trong config.yml: region-restrictions-options.exclusive-managers vẫn để ["ExamplePlugin"] và extent.allowed-plugins vẫn để ["com.example.ExamplePlugin"] kèm extent.debug = true. Việc bật extent.debug = true có thể gây spam console nếu có plugin bên thứ ba can thiệp EditSession.
- Lưu trữ lịch sử và tính năng nhỏ: history.delete-after-days = 7 và history.use-disk = true đã tích lũy 225 tệp .bd (~20 MB tổng thư mục). Với chế độ save-clipboard-nbt-to-disk = true và strip-nbt = [], nếu admin copy/paste công trình chứa rương hoặc command block sẽ giữ nguyên NBT (không nguy hiểm nếu chỉ dùng nội bộ, nhưng cần lưu ý nếu mở cho Builder ngoài).
- Tích hợp Nexo và tick-limiter đang tắt: Nexo/settings.yml để fawe_hook = false nên nếu Builder dùng FAWE sao chép khu vực có custom block hoặc furniture của Nexo thì dữ liệu custom sẽ không được đồng bộ qua hook. Đồng thời tick-limiter.enabled = false nên FAWE không tham gia giới hạn cát rơi hay vật phẩm rơi theo chunk (phụ thuộc vào plugin tối ưu khác trên server).
- Tài nguyên cho phép từ web và thông số luồng: config.yml cho phép tải ảnh từ i.imgur.com và kết nối arkitektonika (api.schematic.cloud) nếu có lệnh sử dụng. Queue đang đặt parallel-threads = 4; nếu CPU thực tế của server ít hoặc nhiều hơn 4 luồng dành cho FAWE thì nên cân chỉnh lại cho phù hợp với spark/server config.
