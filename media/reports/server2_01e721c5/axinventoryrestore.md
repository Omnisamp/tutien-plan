# Kênh Báo Cáo Plugin: AxInventoryRestore (server2_01e721c5)

- **Mã kênh (Unit ID)**: `axinventoryrestore`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `AxInventoryRestore-3.17.3.jar`
- **Nhóm chức năng**: Admin, Backup & Anti-Loss Utility (Công cụ sao lưu và khôi phục túi đồ cho Staff)
- **Trạng thái**: Đang hoạt động với cấu hình mặc định tiếng Anh (chưa Việt hóa, chưa bật Discord webhook/bot), bật full tất cả trigger sao lưu trên nền tảng H2 cục bộ và đang tích lũy dung lượng dữ liệu rất lớn (~6.13 GiB).

## 1. Vai Trò & Tóm Tắt
Plugin quản trị sao lưu và khôi phục túi đồ (inventory, ender chest) tự động theo sự kiện và định kỳ cho đội ngũ Staff trên server TuTien Skyblock Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
AxInventoryRestore (bản 3.17.3) là plugin vận hành dành riêng cho đội ngũ Admin/Staff, không tạo tính năng chơi trực tiếp cho game thủ mà đóng vai trò hệ thống bảo hiểm dữ liệu túi đồ và Ender Chest. Trong môi trường TuTien Skyblock có nhiều cơ chế tùy biến và chuyển thế giới liên tục (đảo SuperiorSkyblock2, khu Tu Tiên, khu farm/boss), plugin tự động chụp lại trạng thái túi đồ khi người chơi chết, vào/thoát server, đổi thế giới, đóng rương hoặc định kỳ mỗi 3 phút. Khi xảy ra sự cố mất đồ do lag, lỗi plugin, chết oan hay cần điều tra gian lận/tuồn đồ, Staff có thể mở GUI kiểm tra đúng kho đồ tại thời điểm sự kiện, dịch chuyển tới tọa độ xảy ra sự kiện, thay thế trực tiếp túi đồ/Ender Chest cho người chơi hoặc xuất toàn bộ vật phẩm thành Shulker Box để trả lại.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cơ sở dữ liệu H2 cục bộ (database.type: h2), lưu trữ trong 2 tệp .db với tổng dung lượng thư mục lên tới 6,587,014,144 bytes (khoảng 6.13 GiB). Cấu hình MySQL (127.0.0.1:3306, db admin, pool 10 kết nối) chỉ để ở trạng thái dự phòng chưa kích hoạt.
- Tự động dọn dẹp và nén database: xóa bản sao lưu cũ sau 14 ngày (cleanup-after-days: 14) khi khởi động server hoặc chạy /axir cleanup; bật compact-database: true để thu gọn kích thước tệp H2 khi tắt server.
- Sao lưu định kỳ tự động (automatic-backup): bật enabled: true, chu kỳ 180 giây (3 phút) một lần cho người chơi đang online.
- Bật toàn bộ 7 loại sự kiện sao lưu (enabled-backups): ender-chest, death, join, quit, world-change, gamemode-change, container-close đều đang đặt là true; đồng thời bật enable-all-category: true để gom nhóm ALL.
- Không giới hạn số lượng bản sao lưu mỗi người chơi (save-limits): cả 10 danh mục (ender-chest, death, join, quit, world-change, gamemode-change, container-close, manual, automatic, total) đều đang đặt -1 (không giới hạn).
- Định dạng thời gian: date-format: yyyy/MM/dd HH:mm:ss.
- Tích hợp Discord đang tắt và chưa cấu hình: enable-discord-addon: false trong config.yml; trong discord.yml các trường url webhook, token bot và channel-id đều để trống. Tuy nhiên các mẫu embed webhook cho backup-restore và backup-export đang đặt enabled: true (còn backup-create: false), và phần Discord addon cấu hình required-permission: ADMINISTRATOR, create-thread: true, thread-name: Restore.
- Thông báo cập nhật và debug: update-notifier.enabled: true, on-join: true; debug: false; version config: 9 (config.yml, messages.yml) và version 3 (discord.yml).

## 4. Lệnh & Quyền Chính
- /axir view <player> - Mở giao diện GUI xem danh sách và khôi phục bản sao lưu túi đồ, ender chest của người chơi.
- /axir save <player> - Tạo thủ công một bản sao lưu tức thời cho người chơi chỉ định (hiện chú thích "by: %player%").
- /axir saveall - Tạo thủ công bản sao lưu cho tất cả người chơi đang online.
- /axir reload - Tải lại các tệp cấu hình YAML của plugin.
- /axir cleanup - Xóa các bản sao lưu cũ hơn ngưỡng cleanup-after-days (đang đặt là 14 ngày).
- /axir search - Lệnh tìm kiếm bản sao lưu bất đồng bộ được cấu hình trong config.yml (giới hạn 1000 kết quả, timeout 60 giây, tối đa 4 luồng tác vụ).
- Quyền được nhắc tới trong config.yml: <plugin-name>.update-notify (axinventoryrestore.update-notify) để nhận thông báo phiên bản mới khi vào server (on-join: true). Lưu ý: file jar_descriptor không trích xuất được danh sách commands và permissions từ plugin.yml do lỗi đọc bộ đệm JAR ("unpack requires a buffer of 32 bytes").

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Kích thước Chest GUI (config.yml): main-menu: 4 hàng (36 ô), backup-selector: 4 hàng (36 ô). Tiêu đề của maingui, categorygui và previewgui trong messages.yml đều dùng chung mẫu "&0&lRestore > &8%player%" (nguyên bản tiếng Anh).
- 10 danh mục trong menu chính (categories trong messages.yml): ALL (NETHER_STAR - "ALL (%amount% backups)"), ENDER_CHEST (ENDER_CHEST - "ENDER CHEST BACKUPS (%amount% backups)"), DEATH (TOTEM_OF_UNDYING - "DEATHS (%amount% backups)"), JOIN (LIME_WOOL - "JOINS (%amount% backups)"), QUIT (RED_WOOL - "QUITS (%amount% backups)"), WORLD_CHANGE (END_PORTAL_FRAME - "WORLD CHANGES (%amount% backups)"), GAMEMODE_CHANGE (GOLDEN_APPLE - "GAMEMODE CHANGES (%amount% backups)"), CONTAINER_CLOSE (CHEST - "CONTAINER CLOSE (%amount% backups)"), MANUAL (LEVER - "MANUAL BACKUPS (%amount% backups)"), AUTOMATIC (CLOCK - "AUTOMATIC BACKUPS (%amount% backups)").
- Menu chọn bản sao lưu (categorygui.item): biểu tượng BARREL, tên "Date: %date%", lore hiển thị Player (%player%), Category (%category%), Info (%cause%), Location (%location%).
- Menu xem trước và thao tác khôi phục (previewgui): quick-restore (PISTON - thay thế toàn bộ inventory hiện tại của người chơi, xóa đồ đang có, yêu cầu online), quick-restore-ender-chest (ENDER_CHEST - thay thế toàn bộ Ender Chest hiện tại, xóa đồ đang có, yêu cầu online), teleport (ENDER_PEARL - dịch chuyển tới tọa độ %location%), export-as-shulker (SHULKER_BOX - xuất item thành Shulker Box, báo số ô trống cần thiết qua %shulker-amount%).
- Vật phẩm xuất khôi phục (restored-shulker): SHULKER_BOX mang tên "Inventory backup", lore ghi %player-uuid%, Date (%date%), Location (%location%) và Given to (%staff%).
- Nút yêu cầu duyệt qua Discord (request-restore trong discord.yml, chỉ dùng khi bật Discord addon): BLUE_DYE, tên "Request restore with a discord bot", tạo embed gửi Staff duyệt với hai nút Restore và Decline.
- Các nút điều hướng GUI (gui-items): close (BARRIER - "Close"), back (BARRIER - "Back"), previous-page (ARROW - "Previous Page"), next-page (ARROW - "Next Page").

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không phát hiện tham chiếu trực tiếp từ các plugin khác trong thư mục plugins/ của snapshot server2_01e721c5 đến AxInventoryRestore hoặc /axir.
- Trong hệ sinh thái TuTien Skyblock (SuperiorSkyblock2 + TuTien + Turtle + Rozen), các sự kiện như world-change, container-close và ender-chest của AxInventoryRestore sẽ thường xuyên ghi nhận dữ liệu chứa ItemStack có nhiều dữ liệu tùy biến (NBT/PDC) từ vật phẩm Tu Tiên, pháp bảo, rương đảo và đồ của hệ thống TuTien/Turtle/Rozen, giúp bảo toàn nguyên vẹn thuộc tính item khi khôi phục.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro dung lượng ổ cứng và hiệu năng H2 Database nghiêm trọng: thư mục plugins/AxInventoryRestore hiện chiếm tới 6,587,014,144 bytes (~6.13 GiB) chủ yếu nằm ở 2 tệp .db. Nguyên nhân do server bật đồng thời tất cả các sự kiện nhạy cảm như container-close: true, world-change: true, ender-chest: true, kèm automatic-backup mỗi 180 giây, trong khi save-limits tất cả danh mục đều là -1 (không giới hạn) và thời hạn lưu là 14 ngày. Trên server Skyblock với nhiều vật phẩm TuTien có NBT/PDC dài và người chơi mở đóng rương, chuyển thế giới liên tục, lượng bản ghi tăng theo cấp số nhân.
- Nguy cơ treo hoặc tắt server chậm do compact-database: true: với kích thước H2 hơn 6 GiB (nhiều khả năng vượt xa mốc 100,000 bản sao lưu), chính chú thích trong config.yml đã cảnh báo tùy chọn compact-database có thể làm chậm quá trình tắt server hoặc gây đứng hình khi dọn dẹp DB. Nên cân nhắc tắt container-close hoặc giới hạn save-limits (ví dụ 10-30 bản/người/loại), giảm cleanup-after-days xuống 5-7 ngày hoặc chuyển sang MySQL/MariaDB nếu cần lưu lâu dài.
- Lỗi cấu hình nhỏ trong messages.yml (dòng 156): mục categories.GAMEMODE_CHANGE đang đặt giá trị raw: WORLD CHANGE thay vì GAMEMODE CHANGE, có thể khiến bộ lọc/hiển thị tên thô của danh mục đổi chế độ chơi bị nhầm lẫn.
- Thiếu giám sát chống lạm quyền Staff: url webhook và discord bot trong discord.yml đều để trống, enable-discord-addon: false. Khi Staff dùng quick-restore hoặc export-as-shulker trả đồ (đặc biệt là đồ TuTien giá trị cao), hệ thống không bắn log ra Discord để đối soát, dễ phát sinh rủi ro tuồn đồ hoặc khôi phục nhầm.
- Chưa Việt hóa và giao diện còn nguyên mẫu mặc định: toàn bộ messages.yml, discord.yml và prefix vẫn giữ nguyên tiếng Anh mặc định của Artillex Studios. Nếu giữ vai trò công cụ nội bộ cho Staff thì vẫn dùng được, nhưng nếu cho phép Staff Việt Nam thao tác nhanh hoặc mở rộng quyền xem log thì nên Việt hóa và bổ sung webhook Discord.
- Lỗi trích xuất metadata JAR: công cụ kiểm tra descriptor báo lỗi "unpack requires a buffer of 32 bytes" đối với tệp AxInventoryRestore-3.17.3.jar (dung lượng 4,174,774 bytes). Cần kiểm tra trực tiếp xem tệp JAR trên server có khởi động sạch sẽ không hay bị lỗi nén zip header khi đóng gói/tải về.
