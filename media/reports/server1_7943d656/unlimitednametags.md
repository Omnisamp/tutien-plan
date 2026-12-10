# Kênh Báo Cáo Plugin: UnlimitedNameTags (server1_7943d656)

- **Mã kênh (Unit ID)**: `unlimitednametags`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `UnlimitedNametags.jar`
- **Nhóm chức năng**: Hiển thị bảng tên (Display Entity NameTag / HUD trên đầu người chơi)
- **Trạng thái**: Đang hoạt động với cấu hình đã được tùy biến cho server Tu Tiên (file settings.yml dùng schema configVersion 7), nhưng còn một số điểm cần kiểm tra thực tế về định dạng text, xung đột quyền kiểm soát nametag với TAB/LeDatHideName và hiệu năng.

## 1. Vai Trò & Tóm Tắt
UnlimitedNameTags là plugin quản lý bảng tên nhiều dòng trên đầu người chơi sử dụng Display Entity (Text Display). Trên server1_7943d656, plugin được cấu hình để thay thế nametag mặc định bằng bảng thông tin Tu Tiên gồm 3 dòng: danh hiệu + tên, thanh máu + chỉ số HP, và Lực chiến + Cảnh giới + Linh khí.

## 2. Dùng Cho Việc Gì Trong Gameplay
Hiển thị bảng thông tin nhân vật nhiều dòng (Text Display) lơ lửng ngay trên đầu người chơi trong server Tu Tiên / MMORPG, thay thế bảng tên vanilla. Trong gameplay, người chơi khác chỉ cần nhìn vào nhân vật để biết ngay danh hiệu LuckPerms, thanh máu thời gian thực, Cảnh giới tu tiên, Lực chiến và Linh khí mà không cần mở giao diện soi thông tin, phục vụ nhận diện thực lực khi giao tranh PvP, săn boss hoặc giao lưu trong thế giới tu tiên.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình duy nhất 1 file: plugins/UnlimitedNameTags/settings.yml (configVersion: 7, tác giả AlexDev_).
- Nhóm nametag mặc định (nameTags.default) sử dụng displayType: TEXT, scale: 1.0, yOffset: 0.0, background.enabled: false, shadowed: true, seeThrough: false, relationalConditions: false.
- Nội dung 3 dòng trên đầu người chơi: Dòng 1 hiển thị tiền tố nhóm quyền và tên (%luckperms_prefix%%player_name%); Dòng 2 hiển thị thanh máu 10 nấc bằng ký tự thanh tiến trình và số máu làm tròn kèm biểu tượng trái tim (%progress_bar_{player_health}_m:{player_max_health}_l:10...% %player_health_rounded%/%player_max_health_rounded%); Dòng 3 hiển thị Lực chiến (%tutien_power% kèm sprite item/diamond_sword), Cảnh giới tu tiên (%tutien_realm_name% màu vàng #F3ED1E) và Linh khí (%tutien_qi% kèm sprite item/water_bucket).
- Hiệu ứng phát sáng (glowAnimations): có 3 preset là rainbow (type rainbow), gradient (type gradient với 3 màu #FF5555, #55FF55, #5555FF, refreshInterval 10) và gold_pulse (type custom, id default_gold_pulse), nhưng tất cả đều đặt enabled: false và chưa được gán vào displayGroups.
- Hành vi hiển thị (behavior): taskInterval: 20 ticks (1 giây), displayAnimationInterval: 2 ticks, yOffset: 0.30000001192092896 blocks, viewDistance: 50.0 (khoảng 20 blocks theo công thức (50/160)*64), disableDefaultNameTag: true, forceDisableDefaultNameTag: false, defaultBillboard: CENTER, format: LEGACY, removeEmptyLines: true, compactDisplayGroupStack: false, displayGroupLineHeightBlocks: 0.25.
- Tầm nhìn và độ mờ (visibility): sneakOpacity: 70 (làm mờ khi ngồi), showWhileLooking: false, showCurrentNameTag: false, throughWallMode: SEE_THROUGH (hiển thị xuyên tường như vanilla, dù trong throughWallSettings có sẵn mục opacity: 55, maxDistance: 48.0, checkInterval: 5).
- Tối ưu hiệu năng (performance): componentCaching: true, placeholderCacheTime: 20, enableRelationalPlaceholders: false, distanceRefreshCulling: enabled true (nearDistance: 24.0, maxDistance: 96.0, maxInterval: 100, curve: 2.0).
- Thay thế placeholder (placeholdersReplacements): cấu hình %advancedvanish_is_vanished% thay 'Yes' thành ' &7[V]&r' và 'No' thành chuỗi rỗng.

## 4. Lệnh & Quyền Chính
- Quyền duy nhất được cấu hình trong plugins/UnlimitedNameTags/settings.yml: nametag.default (gán cho nhóm nametag mặc định nameTags.default).
- Lệnh được ghi chú trong cấu hình (visibility.allowPerPlayerShowOwnWhenGlobalDisabled): /unt preferences (hiện đang bị vô hiệu hóa toàn cục vì allowPerPlayerShowOwnWhenGlobalDisabled: false và showCurrentNameTag: false).
- File descriptor trong UnlimitedNametags.jar (892081 bytes) không trích xuất được do lỗi đọc buffer (unpack requires a buffer of 32 bytes), nên danh sách lệnh và quyền gốc bên trong JAR chưa được liệt kê từ plugin.yml/paper-plugin.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crate), menu GUI, shop, quái vật hay thế giới riêng do UnlimitedNameTags quản lý trong dữ liệu cấu hình.
- Trong nội dung dòng 3 của nametag có sử dụng 2 biểu tượng sprite item vanilla Minecraft qua cú pháp <sprite:"minecraft:items":item/diamond_sword> (đại diện cho Lực chiến) và <sprite:"minecraft:items":item/water_bucket> (đại diện cho Linh khí).

## 6. Liên Kết Hệ Sinh Thái Plugin
- LuckPerms: lấy tiền tố nhóm/cấp bậc của người chơi qua %luckperms_prefix%.
- PlaceholderAPI: dùng để phân giải toàn bộ placeholder (%player_name%, %player_health_rounded%, %player_max_health_rounded%, expansion %progress_bar_...%, %tutien_power%, %tutien_realm_name%, %tutien_qi%, %advancedvanish_is_vanished%).
- TuTienCore: lấy 3 chỉ số tu tiên cốt lõi của người chơi gồm %tutien_power% (Lực chiến), %tutien_realm_name% (Cảnh giới) và %tutien_qi% (Linh khí) để hiển thị trực tiếp trên đầu nhân vật.
- LeDatClone-Backend: trong plugins/LeDatClone-Backend/config/integrations.yml (dòng 140-141) có bật unlimited-nametags.enabled: true để đồng bộ nametag cho hệ thống clone/tài khoản ảo.
- LeDatHideName: trong plugins/LeDatHideName/config.yml (dòng 50 và 340-355) đặt presentation.ownership.nametag: AUTO và có khai báo hỗ trợ org.alexdev.unlimitednametags.api.UNTPaperAPI / UNTAPI, nhưng mục integrations.unlimited-nametags.enabled đang đặt là false (trong khi integrations.tab.enabled: true, required: true).
- TAB: trong plugins/TAB/config.yml (dòng 23-26) vẫn đang bật scoreboard-teams.enabled: true và invisible-nametags: false, cần lưu ý phối hợp team packet với chế độ disableDefaultNameTag: true của UnlimitedNameTags.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro định dạng <sprite:...> với format LEGACY: Dòng 3 trong settings.yml dùng thẻ <sprite:"minecraft:items":item/diamond_sword> và <sprite:"minecraft:items":item/water_bucket> (cú pháp MiniMessage/component 1.21.9+), nhưng behavior.format đang đặt là LEGACY. Nếu plugin không hỗ trợ chuyển đổi thẻ <sprite> trong chế độ LEGACY, chuỗi ký tự thô sẽ bị in thẳng lên đầu người chơi thay vì hiện icon kiếm và xô nước. Cần test in-game hoặc cân nhắc chuyển format sang UNIVERSAL hoặc MINIMESSAGE nếu cần thiết.
- Xung đột quyền kiểm soát team nametag với TAB và LeDatHideName: UnlimitedNameTags đặt disableDefaultNameTag: true để ẩn bảng tên vanilla, trong khi TAB/config.yml cũng bật scoreboard-teams.enabled: true và invisible-nametags: false, đồng thời LeDatHideName lại đặt integrations.unlimited-nametags.enabled: false và ưu tiên tab (required: true). Nếu TAB ghi đè scoreboard team packet, bảng tên vanilla có thể bị hiện chồng lên Display Entity hoặc tính năng ẩn danh của LeDatHideName không ẩn được Display Entity của UnlimitedNameTags.
- Vấn đề bảo mật PvP với throughWallMode SEE_THROUGH: Hiện tại visibility.throughWallMode đang để SEE_THROUGH, cho phép nhìn xuyên tường toàn bộ tên, thanh máu, Lực chiến, Cảnh giới và Linh khí của người chơi khác. Trong môi trường Tu Tiên có PvP hoặc tranh đoạt, điều này làm lộ vị trí khi nấp sau tường/hang động. Nên cân nhắc chuyển sang OBSCURED hoặc HIDE (thông số throughWallSettings đã có sẵn trong file).
- Placeholder dư thừa và phụ thuộc expansion: Mục placeholdersReplacements cấu hình %advancedvanish_is_vanished%, nhưng thư mục plugins/ không có plugin AdvancedVanish (chỉ có Essentials và LeDatHideName). Ngoài ra, nametag sử dụng %progress_bar_...% và %luckperms_prefix%, cần đảm bảo các expansion progress, player, luckperms đã được cài đặt trong PlaceholderAPI/expansions (không có trong snapshot) để tránh hiện chuỗi placeholder chưa phân giải.
- Chỉ có 1 nhóm nametag duy nhất và chưa dùng tính năng tối ưu/hiệu ứng bổ sung: Mới chỉ có nhóm nametag.default với quyền nametag.default (nếu người chơi thường không được cấp quyền nametag.default trong LuckPerms thì sẽ không thấy nametag). Mục glowAnimations cả 3 preset đều đang tắt, và placeholderUpdateRates đang để trống ({}) nên mọi placeholder đều cập nhật mỗi 20 ticks (1 giây) ở khoảng cách gần.
- Hạn chế dữ liệu snapshot: File descriptor trong UnlimitedNametags.jar bị lỗi đọc (unpack requires a buffer of 32 bytes) nên không xác minh được phiên bản plugin cụ thể và danh sách lệnh/quyền khai báo trong JAR.
