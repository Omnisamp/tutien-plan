# Kênh Báo Cáo Plugin: AxVaults (server2_01e721c5)

- **Mã kênh (Unit ID)**: `axvaults`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `AxVaults-2.15.3.jar`
- **Nhóm chức năng**: Lưu trữ cá nhân (Player Vaults)
- **Trạng thái**: Đang hoạt động thực tế (H2 DB ~36.8 MB) - Đã Việt hóa hoàn chỉnh, phần lọc vật phẩm và blacklist vẫn để mặc định chưa kích hoạt

## 1. Vai Trò & Tóm Tắt
AxVaults (AxVaults-2.15.3.jar, dung lượng 4,164,352 bytes) là plugin kho đồ cá nhân ảo đang vận hành thực tế trên server2_01e721c5 với database H2 khoảng 36.8 MB và toàn bộ giao diện, thông báo trong messages.yml đã được Việt hóa hoàn chỉnh.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trên server TuTien Skyblock (Purpur 1.21.11 kết hợp SuperiorSkyblock2, TuTienCore/TuTienForge, MMOItems), AxVaults đóng vai trò hệ thống kho đồ cá nhân ảo (Player Vaults) cho phép người chơi cất giữ trang bị, nguyên liệu tu tiên và vật phẩm giá trị ở bất cứ đâu qua lệnh (/pv, /vault, /axvaults) hoặc block được admin gán sẵn, tách biệt với rương vật lý trên đảo SuperiorSkyblock2 và Ender Chest mặc định.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cơ sở dữ liệu và lưu trữ (config.yml): dùng database.type: h2 (không dùng MySQL, không chứa mật khẩu hay token), file .db thực tế đạt khoảng 36.8 MB (tổng thư mục AxVaults là 36,841,994 bytes). Tự động lưu từ RAM xuống database mỗi auto-save-minutes: 5 phút, tự xóa kho rỗng với delete-empty-vaults: true, giữ async-item-serializer: false để tránh nguy cơ mất vật phẩm khi tuần tự hóa bất đồng bộ.
- Quy tắc mở khóa và sức chứa kho: vault-selector-rows: 6, item-picker-rows: 6 và vault-storage-rows: 6 (mỗi kho mặc định 54 ô). Đặt permission-mode: 0 (cấp từng kho lẻ), show-locked-vaults: true (vẫn hiện ô kho bị khóa trong menu chọn), max-vault-amount: -1 (không giới hạn số kho khi ẩn kho khóa), selector-item-amount-mode: 1 (hiển thị số lượng item theo số thứ tự kho, lặp lại sau 64).
- Tương tác GUI và block: gui-refresh-cooldown-milliseconds: 100, clicking-outside-open-selector: false (click ra ngoài không quay lại menu chọn), selector-stay-open: false (chọn icon xong tự đóng menu chọn icon), vault-selector-blocks: [] (không gán toàn cục lên loại block nào như Ender Chest; chỉ dùng /axvaultsadmin set [số] cho từng block riêng lẻ nếu cần).
- Bộ lọc vật phẩm và tùy biến MMOItems (đang tắt): blacklist-items hiện chỉ chứa 2 mẫu mặc định (BARRIER với custom-model-data 100 tên '*Some custom item*' và 150 tên '*Another custom item*'). Phần mở rộng gồm mmoitems-type-whitelist: [] (có comment gợi ý DAGGER, FLY_SWORD, LUA_THAN, SHIELD, STAFF, STAVE, ARMOR, ACCESSORY, SWORD), mmoitems-id-whitelist: [] (có comment gợi ý MATERIAL:MANH_VU_KHI_DE_BINH, MATERIAL:MANH_MU_DE_BINH, MATERIAL:MANH_AO_DE_BINH, MATERIAL:MANH_QUAN_DE_BINH, MATERIAL:MANH_GIAY_DE_BINH, MATERIAL:MANH_LUA_THAN_LIMITED), block-vanilla-items: false và vanilla-item-whitelist: [].
- Thông báo và gỡ lỗi: update-notifier.enabled: true, update-notifier.on-join: true, debug: false, prefix dùng MiniMessage gradient xanh lá cho chữ AxVaults. Toàn bộ messages.yml đã được Việt hóa hoàn chỉnh (version: '12', config.yml version: '14').

## 4. Lệnh & Quyền Chính
- Lệnh người chơi (alias trong player-command-aliases: /axvault, /vault, /pv, /axpv, /axvaults, /vaults): /axvaults (mở menu chọn kho chứa), /axvaults <số> (mở trực tiếp kho chứa theo số thứ tự).
- Lệnh quản trị (alias trong admin-command-aliases: /axvaultsadmin, /axvaultadmin, /vaultadmin, /vaultsadmin): /axvaultsadmin view <người chơi> <kho chứa>, forceopen <người chơi>, set [số] (gán hoặc gỡ kho trên block đang nhìn), reload, delete <người chơi> <kho chứa>, stats, converter <plugin>, save, debug.
- Quyền tham chiếu trong config.yml: axvaults.vault.<số> (theo permission-mode: 0, mỗi số kho yêu cầu một quyền riêng biệt chứ không tự mở các kho nhỏ hơn), axvaults.rows.<số> (ghi đè số hàng của kho chứa thay cho mặc định 6 hàng), axvaults.update-notify (nhận thông báo cập nhật khi vào game theo update-notifier.on-join: true).
- Ghi chú kiểm chứng: jar_descriptor của AxVaults-2.15.3.jar báo lỗi "unpack requires a buffer of 32 bytes" và dữ liệu phân quyền LuckPerms nằm trong database chứ không có file YAML trong snapshot, nên chưa đối chiếu được danh sách nhóm rank thực tế đang giữ các node axvaults.*.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu chọn kho (guis.selector, 6 hàng - 54 ô): tiêu đề chữ nhỏ small-caps hiển thị "KHO ĐỒ" màu đen (&0). Kho đã mở khóa (item-owned) dùng vật phẩm BARREL, tên "Kho đồ #%num%", lore hiển thị "Ô trống: %used%/%max%", hướng dẫn "Click - Mở kho chứa" và "Shift + Click - Đổi icon item". Kho chưa mở khóa (item-locked) dùng RED_STAINED_GLASS_PANE, tên "Kho đồ #%num%", lore báo "Bạn chưa mở khóa kho chứa này!" và "Kho chứa bị khóa".
- Menu chọn biểu tượng (guis.item-picker, 6 hàng - 54 ô): tiêu đề "Chọn Vật Phẩm" màu đen (&0), cho phép người chơi có quyền đổi icon đại diện cho từng kho thay cho BARREL mặc định.
- Menu bên trong kho chứa (guis.vault, mặc định 6 hàng - 54 ô): tiêu đề chữ nhỏ small-caps hiển thị "KHO ĐỒ #%num%" màu đen (&0).
- Các nút điều hướng chung (gui-items): close (BARRIER - "Đóng"), back (BARRIER - "Quay lại"), previous-page (ARROW - "Trang Trước"), next-page (ARROW - "Trang Sau"). Không cấu hình rương quay thưởng (crate), shop hay bảng tỷ lệ rơi đồ trong plugin này.
- Âm thanh giao diện (messages.yml -> sounds): mở kho phát block.barrel.open (volume 1.0, pitch 1.0), đóng kho phát block.barrel.close (volume 1.0, pitch 1.0), chọn icon phát block.barrel.close (volume 1.0, pitch 1.0). Không ghi nhận danh sách thế giới hay quái vật riêng trong cấu hình AxVaults.

## 6. Liên Kết Hệ Sinh Thái Plugin
- AxAPI: thư mục plugins/AxAPI có mặt trên server làm thư viện lõi cho họ plugin Ax (AxVaults, AxKoth, AxInventoryRestore).
- MMOItems (tích hợp ở mức cấu hình tùy biến): config.yml có các khóa mmoitems-type-whitelist, mmoitems-id-whitelist, block-vanilla-items và messages.yml có 2 thông báo mmoitems-type-not-whitelisted, vanilla-item-not-whitelisted. Tuy nhiên cả hai danh sách whitelist đều đang để trống [] và block-vanilla-items là false nên hiện chưa chặn bất kỳ vật phẩm MMOItems hay vanilla nào.
- Quét chéo các plugin khác trong snapshot (DeluxeMenus, RozenMenu, KaMenu, CommandHider, Skript, LuckPerms): không tìm thấy file cấu hình dạng text nào gọi trực tiếp chuỗi axvault, axpv, /pv hay /vault; lưu ý việc cấu hình link menu hoặc quyền có thể nằm trong database hoặc file cấu hình riêng không nằm trong tập YAML đã quét.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Blacklist và lọc MMOItems chưa được cấu hình thực tế: blacklist-items vẫn giữ nguyên 2 mục mẫu của tác giả gốc (BARRIER custom-model-data 100 và 150), trong khi mmoitems-type-whitelist, mmoitems-id-whitelist đang rỗng [] và block-vanilla-items: false. Nếu server có vật phẩm sự kiện, đồ khóa hồn, tiền tệ ảo dạng item hoặc nguyên liệu nhạy cảm cần cấm cất vào kho từ xa (đặc biệt qua lệnh /pv khi đang ở dungeon hoặc PvP), người chơi hiện vẫn cất được bình thường.
- Rủi ro mất dữ liệu giữa chu kỳ auto-save hoặc phình H2 DB đơn lẻ: database.type: h2 hiện nặng khoảng 36.8 MB với auto-save-minutes: 5. Nếu máy chủ sập đột ngột giữa chu kỳ 5 phút trước khi kịp lưu từ RAM, dữ liệu thao tác kho gần nhất có nguy cơ mất; đồng thời giữ async-item-serializer: false giúp an toàn nhất quán nhưng cần theo dõi spike CPU khi lưu lượng lớn item có NBT phức tạp (MMOItems, Nexo). Cần có tác vụ backup định kỳ file .db.
- Rủi ro nhầm lẫn alias lệnh và cập nhật đè bản tùy chỉnh: player-command-aliases đăng ký cả /vault và /pv, cần đảm bảo không trùng với plugin khác có dùng /pv hoặc /vault. Đồng thời update-notifier.enabled và on-join đều đang bật true: do config.yml có các khóa mở rộng cho MMOItems (có khả năng là bản build đã được chỉnh sửa từ bản 2.15.3 gốc), việc admin tải bản mới đè lên theo thông báo update có thể làm mất tính năng lọc MMOItems nếu không kiểm tra mã nguồn JAR trước.
- Sai sót nhỏ trong messages.yml và lỗi đọc descriptor JAR: dòng delete ở messages.yml bị lặp mã màu "&#FF0000&#FF0000%player%", hai dòng mmoitems-type-not-whitelisted và vanilla-item-not-whitelisted viết sai chính tả tiếng Việt thành "Vật phầm" (thay vì "Vật phẩm"). Ngoài ra công cụ audit gặp lỗi "unpack requires a buffer of 32 bytes" khi đọc header JAR AxVaults-2.15.3.jar, nên cần kiểm tra trực tiếp file JAR trên server nếu muốn xác minh plugin.yml và bản vá MMOItems bên trong.
- Cần lưu ý khi phân quyền theo permission-mode: 0: với chế độ 0, mỗi kho cần cấp đủ từng quyền axvaults.vault.1, axvaults.vault.2... riêng lẻ. Nếu phân quyền qua LuckPerms thiếu một số ở giữa, người chơi vẫn nhìn thấy kho đó ở trạng thái khóa đỏ trong menu (do show-locked-vaults: true) và không mở được.
