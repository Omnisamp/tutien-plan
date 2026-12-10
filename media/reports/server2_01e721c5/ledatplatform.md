# Kênh Báo Cáo Plugin: LeDatPlatform (server2_01e721c5)

- **Mã kênh (Unit ID)**: `ledatplatform`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatPlatform-2.0.0-core-rewrite-no-common-phase58j-hidename2.jar`
- **Nhóm chức năng**: Core / Hạ tầng nền tảng (Platform Library)
- **Trạng thái**: Đang hoạt động với vai trò thư viện nền tảng ở chế độ lưu trữ local (storage.mode: local), tắt MySQL dùng chung, tắt production-profile và audit/ledger, nhưng vẫn để sót cấu hình mẫu server-links (example.com) đang bật.

## 1. Vai Trò & Tóm Tắt
LeDatPlatform là plugin lõi hạ tầng (core platform) cho nhóm plugin hệ LeDat trên server Purpur 1.21.11, cung cấp bộ lập lịch FoliaLib, quản lý vòng đời plugin con, lưu trữ YAML/SQLite/MySQL, hệ thống đa ngôn ngữ, đăng ký lệnh Brigadier và tầng trình diễn giao diện hợp nhất (Chest GUI, Paper Native Dialog 1.21.7+, Bedrock Form qua Floodgate và Server Links).

## 2. Dùng Cho Việc Gì Trong Gameplay
LeDatPlatform là thư viện nền tảng dùng chung (core platform), KHÔNG trực tiếp tạo tính năng gameplay như vật phẩm, rương, quái, shop hay thế giới trong TuTien Skyblock. Trong gameplay, người chơi chỉ tiếp xúc gián tiếp với plugin này thông qua các giao diện menu rương (Chest GUI), hộp thoại Paper Dialog (client 1.21.7+), biểu mẫu Bedrock (Floodgate Form), các thông báo hệ thống tiếng Việt, thanh Server Links trong menu ESC và cơ chế đánh dấu block người chơi đặt (player-block-tracker) phục vụ cho các plugin con trong hệ LeDat.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Quản lý vòng đời plugin con (owner-lifecycle): bật cleanup-on-plugin-disable, refresh-hooks-on-plugin-enable, timeout flush cache người chơi 5 giây và tổng timeout 10000 ms cho mỗi owner khi reload hoặc tắt server.
- Bộ lập lịch FoliaLib (scheduler.backend: FOLIALIB): cảnh báo task chậm và async quá 250 ms, ghi log lỗi task nhưng không ném lại lỗi (task-rethrow-errors: false) để giữ timer hoạt động.
- Hệ thống đa ngôn ngữ (language): mặc định vi_VN, fallback vi_VN, hỗ trợ 3 bộ ngôn ngữ vi_VN, en_US, zh_CN (nằm trong languages/*.yml với language-version: 6; bản cũ v5 lưu trong languages-backup-v5/*.yml). Tự động nạp bundle ngôn ngữ cho các plugin con (plugin-bundles.autoload: true). File storage/language-preferences.yml đang trống (chỉ có _meta schema-version: 1).
- Lưu trữ và cơ sở dữ liệu (storage, database): đang chạy chế độ local (storage.mode: local, database.enabled: false). SQLite cục bộ cho từng plugin đặt tại plugins/<PluginName>/storage/data.yml hoặc data.db theo chế độ WAL, busy-timeout-ms 5000, pool tối đa 2 kết nối. YAML bật write-through: false (ghi đệm RAM, flush mỗi chu kỳ health 10 giây tối đa 16 store, tạo file .tmp và .bak trước khi thay thế). MySQL dùng chung trong config vẫn để thông số mặc định (host 127.0.0.1, database ledat_network) và chưa bật.
- Chính sách hàng đợi DB theo plugin (database.plugins): khai báo 34 module hệ LeDat theo 4 mức ưu tiên: critical (max-queued-tasks 4096: ledat_shard_transfer, mc_data_bridge, ledat_order, ledat_topup, ledat_chuyenxu, ledat_store), high (30000: ledat_shop, ledat_settings, ledat_afkshards, ledat_antidupe, ledat_auctions, ledat_bounty, ledat_crates, ledat_keyall, ledat_lottery, ledat_mythictools, ledat_selfdestruct, ledat_teams, ledat_worth, ledat_vote), normal (12000: ledat_betterrtp, ledat_billford, ledat_cosmetics, ledat_country, ledat_duels, ledat_elo_tier, ledat_hidename, ledat_nightvision, ledat_phantoms, ledat_rtpzone, ledat_tp, ledat_chillpets, ledat_quests), telemetry (3000, drop-when-full true: ledat_nodeagent, ledat_canvas, ledat_findplayers, ledat_ping).
- Giao diện đa nền tảng (gui, dialogs, forms, sounds): hỗ trợ Chest GUI (27 slot, session-ttl 300s, click-debounce 150 ms), Paper Native Dialog API (bật cho client từ 1.21.7 trở lên với fallback về menu rương 27 slot), Bedrock Forms qua Floodgate/Cumulus (prefer-for-bedrock: true, one-time-submit: true), và 4 hiệu ứng âm thanh mặc định (click: UI_BUTTON_CLICK, confirm: ENTITY_PLAYER_LEVELUP, cancel: BLOCK_NOTE_BLOCK_BASS, error: ENTITY_VILLAGER_NO).
- Server Links (menu ESC -> Server Links): đang bật (enabled: true) nhưng vẫn để dữ liệu mẫu mặc định (server-name: LeDat Network, 4 liên kết example.com).
- Cache hồ sơ và theo dõi block: profiles cache tối đa 5000 mục (TTL 21600s, negative TTL 60s); player-block-tracker.auto-track bật true để tự động ghi nhận block do người chơi đặt, phá hoặc nổ vào Chunk PDC. Audit và Ledger đều đang tắt (enabled: false).

## 4. Lệnh & Quyền Chính
- Không trích xuất được danh sách lệnh và quyền đầy đủ từ plugin.yml trong file JAR (LeDatPlatform-2.0.0-core-rewrite-no-common-phase58j-hidename2.jar, dung lượng 2,854,083 bytes) do lỗi giải nén metadata trong snapshot: unpack requires a buffer of 32 bytes.
- Lệnh quản trị được ghi nhận trong chú thích của config.yml: /ledatplatform storage verify [plugin|all] [--deep] và /ledatplatform storage health.
- Cơ chế đăng ký lệnh Paper Brigadier (command.paper-native): permission-requirements bật true (tự ẩn nhánh lệnh nếu người gửi không có quyền), infer-usage-arguments bật true, max-suggestions giới hạn 128 gợi ý.
- Các khóa thông báo lệnh chuẩn trong languages/vi_VN.yml gồm: command.no-permission, command.player-only, command.cooldown, command.rate-limited, command.usage, command.invalid-args, command.unknown, command.input-fallback, command.error, command.reload, command.help-header, command.help-entry, command.help-footer, command.help-empty. Không có permission node cụ thể nào được khai báo trong 8 file YML.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương, quái, shop, tỷ lệ, thế giới: Không có trong dữ liệu cấu hình vì đây là plugin hạ tầng lõi, không định nghĩa nội dung gameplay.
- Menu GUI mặc định: kích thước 27 slot (3 hàng), tiêu đề mặc định trong languages/vi_VN.yml là 'LeDat GUI - Trang {page}', chống spam click 150 ms.
- Bố cục Dialog và Fallback Chest GUI (dialogs.fallback): kích thước 27 slot, ô thông tin tại info-slot 13, các ô hiển thị nhập liệu tại input-slots [4, 13, 22], các ô hành động tại action-slots [10, 11, 12, 14, 15, 16, 20, 22, 24]. Hỗ trợ prefix hành động [player], [console], [message], [sound], [dialog], [close] và rich-tag <item:...>, <head:{player}> (sử dụng ký tự thay thế mặc định cho item và đầu người chơi nếu thiếu object component).
- Server Links hiển thị trong menu ESC (server-links.entries): đang bật 4 nút liên kết gồm modern-menu (Modern Menu -> https://example.com/menu), settings (Settings -> https://example.com/settings), discord (Discord -> https://discord.gg/your-server), store (Store -> https://store.example.com) dưới tên server 'LeDat Network'.

## 6. Liên Kết Hệ Sinh Thái Plugin
- PlaceholderAPI: placeholderapi.enabled được bật true trong config.yml, plugin PlaceholderAPI có mặt trên server.
- Geyser-Spigot và Floodgate: có mặt trong thư mục plugins/, phục vụ nhánh Bedrock Forms (forms.prefer-for-bedrock: true, forms.dialog-routing.bedrock-prefer-form: true).
- ViaVersion và ViaBackwards: có mặt trên server, giúp xác định phiên bản client để định tuyến Native Dialog (yêu cầu client tối thiểu 1.21.7) hoặc hạ về Chest GUI fallback.
- Các plugin cùng hệ LeDat đang cài trên server2_01e721c5: LeDatChuyenXuBackend, LeDatClone-Backend, LeDatFunnel, LeDatPingTracker, LeDatSignLink, LeDatVote-Backend. Trong đó LeDatClone-Backend (config/training.yml) sử dụng trực tiếp managed executor của LeDatPlatform; LeDatFunnel ghi chú sử dụng MySQL riêng để ghi đè storage của LeDatPlatform; còn LeDatChuyenXuBackend, LeDatSignLink, LeDatVote-Backend tự cấu hình pool MySQL riêng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi cấu hình lộ rõ trong game (server-links): mục server-links.enabled đang là true nhưng vẫn giữ nguyên server-name 'LeDat Network' và 4 đường dẫn giả (example.com, discord.gg/your-server). Cần tắt server-links.enabled hoặc thay bằng tên server và URL thật ngay.
- Chưa bật profile siết chặt sản xuất (production-profile.enabled: false) và vẫn cho phép mượn kết nối DB trên main thread (storage.safety.reject-main-thread-borrows: false). Điều này để các plugin con chạy truy vấn đồng bộ trên luồng chính mà chỉ ghi log cảnh báo mỗi 60 giây, tiềm ẩn nguy cơ tụt TPS khi tải cao.
- Rủi ro mất dữ liệu nhẹ khi crash với yaml.write-through: false: dữ liệu YAML được giữ trong RAM và chỉ flush tối đa 16 store mỗi 10 giây (chu kỳ health check). Nếu server sập đột ngột, dữ liệu mới thay đổi chưa kịp flush có thể bị mất.
- Lệch phiên bản khai báo ngôn ngữ: config.yml khai báo language.version.current: 5 trong khi các file trong languages/*.yml đã ở language-version: 6 (bỏ prefix gradient và dùng màu hex), còn bản v5 được sao lưu tại languages-backup-v5/. Cần kiểm tra lại xem plugin có cảnh báo hoặc tự ghi đè lại file ngôn ngữ khi khởi động hay không.
- Phân mảnh cấu hình database: database.plugins khai báo tới 34 module nhưng trên server2_01e721c5 chỉ cài 6 plugin con của LeDat và đa số (LeDatChuyenXuBackend, LeDatFunnel, LeDatSignLink, LeDatVote-Backend) đều tự cấu hình kết nối MySQL riêng thay vì dùng MySQL dùng chung của LeDatPlatform.
- Chi phí Chunk PDC từ player-block-tracker.auto-track: true: mỗi hành động đặt, phá hoặc nổ block đều cập nhật PDC của chunk. Trên server Skyblock có nhiều máy farm hoặc nổ liên tục, cần theo dõi tác động lên dung lượng chunk và hiệu năng lưu world.
- Không đọc được metadata JAR trong quá trình audit tự động (unpack requires a buffer of 32 bytes trên file 2.85 MB), khiến không thể xác minh danh sách lệnh và quyền thực tế bên trong JAR nếu không kiểm tra trực tiếp trên server hoặc giải nén thủ công.
