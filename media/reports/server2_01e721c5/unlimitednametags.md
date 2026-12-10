# Kênh Báo Cáo Plugin: UnlimitedNameTags (server2_01e721c5)

- **Mã kênh (Unit ID)**: `unlimitednametags`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `UnlimitedNametags.jar`
- **Nhóm chức năng**: Hiển thị nhân vật và Nametag (TextDisplay)
- **Trạng thái**: Đang hoạt động với cấu hình cơ bản, tồn tại nguy cơ xung đột hiển thị nametag với plugin TAB và có cấu hình thừa cho AdvancedVanish.

## 1. Vai Trò & Tóm Tắt
UnlimitedNameTags là plugin hiển thị nametag trên đầu nhân vật bằng Display Entity cho server TuTien Skyblock Purpur 1.21.11. Hiện tại plugin mới được cấu hình ở mức tối giản với 1 tệp settings.yml duy nhất, giữ nguyên gần như toàn bộ thông số mặc định và chỉ tùy biến dòng chữ '%luckperms_prefix% %player_name% %tutien_gender%' cho 2 nhóm staffer và default.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay TuTien Skyblock (Purpur 1.21.11), UnlimitedNameTags thay thế nametag mặc định của Minecraft bằng TextDisplay entity trên đầu nhân vật để hiển thị đồng bộ danh hiệu LuckPerms, tên người chơi và giới tính Tu Tiên (%tutien_gender%). Nhờ tách biệt nhóm staffer (không khung nền) và nhóm default (khung nền đen), đồng thời làm mờ chữ khi người chơi ngồi xuống (sneakOpacity: 70) và giữ chế độ nhìn xuyên tường SEE_THROUGH trong phạm vi khoảng 24 block, người chơi dễ dàng nhận diện vai trò quản trị, cấp bậc và giới tính nhân vật trong khu vực đảo Skyblock hoặc điểm tập trung đông người. Plugin này không quản lý vật phẩm, rương thưởng, tỷ lệ rơi đồ, menu giao dịch, thế giới, quái vật hay shop.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản schema cấu hình: configVersion: 6 trong plugins/UnlimitedNameTags/settings.yml (tác giả ghi chú trong file: AlexDev_).
- Định dạng hiển thị nametag: Chỉ có 1 dòng duy nhất cho cả hai nhóm staffer và default là '%luckperms_prefix% %player_name% %tutien_gender%', sử dụng bộ phân tích văn bản LEGACY (behavior.format: LEGACY) và tự động xóa dòng trống (removeEmptyLines: true).
- Hai nhóm nametag (nameTags): Nhóm staffer (quyền nametag.staffer) tắt nền (background.enabled: false, khai báo màu dự phòng 255,0,0); nhóm default (quyền nametag.default) bật nền đen mờ mặc định (background.enabled: true, color: 0,0,0, opacity: 255). Cả hai đều bật chữ có bóng (shadowed: true), không xuyên tường theo nền (seeThrough: false), scale: 1.0, yOffset nhóm: 0.20000000298023224, tắt relationalConditions: false.
- Hiệu ứng phát sáng (glowAnimations): Có 3 mẫu dựng sẵn là rainbow (type: rainbow), gradient (type: gradient với 3 mã màu '#FF5555', '#55FF55', '#5555FF', refreshInterval: 10), và gold_pulse (type: custom, id: default_gold_pulse). Cả 3 đều đang đặt enabled: false, speed: 1.0 và chưa được gắn vào displayGroups nào.
- Hành vi hiển thị (behavior): taskInterval: 20 ticks (1 giây làm mới placeholder), displayAnimationInterval: 1 tick, yOffset tổng: 0.30000001192092896 block, viewDistance: 60.0 (tương đương khoảng 24 block tầm nhìn theo ghi chú cấu hình), defaultBillboard: CENTER, compactDisplayGroupStack: false, displayGroupLineHeightBlocks: 0.25, disableDefaultNameTag: true, forceDisableDefaultNameTag: false.
- Tầm nhìn và độ mờ (visibility): sneakOpacity: 70 khi người chơi ngồi xuống (sneak), showWhileLooking: false (luôn hiện thay vì chỉ hiện khi nhìn vào), showCurrentNameTag: false và allowPerPlayerShowOwnWhenGlobalDisabled: false (không cho người chơi thấy nametag của bản thân), throughWallMode: SEE_THROUGH (hiện xuyên tường như vanilla; cấu hình dự phòng throughWallSettings đặt opacity: 55, maxDistance: 48.0, checkInterval: 5).
- Hiệu năng và bộ nhớ đệm (performance): componentCaching: false, placeholderCacheTime: 1 tick, enableRelationalPlaceholders: false, placeholderUpdateRates: {} (chưa giới hạn riêng tốc độ làm mới cho các placeholder nặng).
- Thay thế chuỗi placeholder (placeholdersReplacements): Khai báo chuyển đổi '%advancedvanish_is_vanished%' từ 'Yes' thành ' &7[V]&r' và 'No' thành chuỗi rỗng '', nhưng không có trong dòng hiển thị chính.

## 4. Lệnh & Quyền Chính
- Lệnh ghi nhận trong settings.yml: /unt preferences (dùng cho người chơi tự bật hiển thị nametag của chính mình khi allowPerPlayerShowOwnWhenGlobalDisabled được bật; hiện tại đang tắt: false).
- Quyền cấu hình trong settings.yml: nametag.staffer (áp dụng nhóm nametag staffer) và nametag.default (áp dụng nhóm nametag default).
- Lưu ý trích xuất JAR: Tệp UnlimitedNametags.jar (882286 bytes) gặp lỗi giải nén descriptor ("unpack requires a buffer of 32 bytes") nên không đọc được danh sách lệnh và quyền đầy đủ từ plugin.yml hoặc paper-plugin.yml bên trong JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có cấu hình vật phẩm, rương, tỷ lệ, menu GUI, thế giới, quái vật hay shop vì đây là plugin thuần hiển thị nametag (chỉ có 1 file cấu hình là plugins/UnlimitedNameTags/settings.yml).
- Chi tiết nhóm nametag staffer: quyền nametag.staffer, dòng '%luckperms_prefix% %player_name% %tutien_gender%', nền tắt (enabled: false, màu cấu hình 255,0,0, opacity: 255), scale 1.0, yOffset 0.20000000298023224.
- Chi tiết nhóm nametag default: quyền nametag.default, dòng '%luckperms_prefix% %player_name% %tutien_gender%', nền bật (enabled: true, màu đen 0,0,0, opacity: 255), scale 1.0, yOffset 0.20000000298023224.
- Chi tiết preset glowAnimations (đều đang tắt): rainbow (type: rainbow), gradient (màu '#FF5555', '#55FF55', '#5555FF', refreshInterval: 10), gold_pulse (type: custom, id: default_gold_pulse).

## 6. Liên Kết Hệ Sinh Thái Plugin
- LuckPerms (LuckPerms-Bukkit-5.5.17.jar): Cung cấp tiền tố danh hiệu qua %luckperms_prefix% trên dòng nametag của cả nhóm staffer và default.
- TuTienCore (TuTienCore.jar): Cung cấp %tutien_gender% để hiển thị giới tính tu tiên ngay bên cạnh tên người chơi trên đầu, đồng bộ với TAB và DeluxeMenus (info_menu.yml).
- PlaceholderAPI (PlaceholderAPI-2.12.2.jar): Xử lý các placeholder bên ngoài trong dòng nametag và bảng placeholdersReplacements.
- PacketEvents (packetevents-spigot-2.12.0.jar) và ProtocolLib (ProtocolLib.jar): Đều có mặt trong thư mục plugins để hỗ trợ xử lý gói tin Display Entity và ẩn nametag gốc.
- TAB (TAB.v6.1.3.jar): Phát hiện xung đột tiềm ẩn vì TAB/config.yml đang bật scoreboard-teams.enabled: true với invisible-nametags: false, và TAB/groups.yml có cấu hình tagprefix/tagsuffix (như Player.tagprefix: "&2&lPlayer &3", _DEFAULT_.tagsuffix: "%luckperms-suffix%"). Trong khi đó UnlimitedNameTags bật disableDefaultNameTag: true nhưng để forceDisableDefaultNameTag: false.
- AdvancedVanish: Không được cài đặt trên server (server chỉ có EssentialsX-2.21.2.jar và EssentialsXSpawn-2.21.2.jar), nên quy tắc placeholdersReplacements cho '%advancedvanish_is_vanished%' hiện bị thừa.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro trùng lặp nametag với TAB: TAB/config.yml đang bật scoreboard-teams.enabled: true và invisible-nametags: false, còn TAB/groups.yml vẫn gán tagprefix/tagsuffix. Vì UnlimitedNameTags đặt forceDisableDefaultNameTag: false, scoreboard team của TAB có thể ghi đè khiến người chơi thấy cùng lúc cả nametag gốc của TAB và TextDisplay của UnlimitedNameTags, hoặc bị nhấp nháy khi đổi thế giới/cập nhật team. Nên đặt invisible-nametags: true trong TAB hoặc bật forceDisableDefaultNameTag: true nếu muốn UnlimitedNameTags toàn quyền kiểm soát.
- Cấu hình phân quyền và đồng bộ chưa kiểm chứng đủ: Nhóm staffer dùng quyền nametag.staffer và default dùng nametag.default, nhưng không tìm thấy các node quyền này trong các tệp cấu hình YAML quét được trên server (LuckPerms có thể lưu trong cơ sở dữ liệu). Cần kiểm tra trên database LuckPerms xem nhóm mặc định và staff đã được cấp đúng quyền chưa, nếu thiếu quyền thì người chơi sẽ không nhận được nametag tương ứng.
- Cấu hình thừa và chưa tận dụng tính năng: Mục placeholdersReplacements khai báo '%advancedvanish_is_vanished%' dù server không cài AdvancedVanish (đang dùng EssentialsX) và cũng không đưa placeholder này vào lines của staffer hay default. Ngoài ra, toàn bộ hiệu ứng glowAnimations và hiển thị nhiều dòng (như cảnh giới %tutien_canhgioi% hoặc tu vi) đều chưa được bật.
- Rủi ro lộ vị trí khi nhìn xuyên tường và hiệu năng PAPI: throughWallMode đang để SEE_THROUGH cho phép nhìn thấy nametag xuyên tường trong khoảng 24 block (nếu server có khu vực PvP hoặc trốn tìm có thể cân nhắc OBSCURED hoặc HIDE). Đồng thời placeholderCacheTime đang là 1 tick và placeholderUpdateRates để trống; nếu sau này thêm nhiều placeholder nặng từ TuTien hoặc database thì cần tăng placeholderUpdateRates để tránh tốn CPU trên luồng cập nhật.
- Lỗi đọc JAR descriptor khi kiểm tra tĩnh: UnlimitedNametags.jar báo lỗi "unpack requires a buffer of 32 bytes" khiến quá trình quét tự động không đọc được phiên bản, tác giả, depend/softdepend và bảng lệnh gốc trong JAR; cần kiểm tra trực tiếp tệp JAR trên máy chủ hoặc log khởi động để xác minh phiên bản plugin đang chạy.
