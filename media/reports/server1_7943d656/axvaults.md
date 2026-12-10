# Kênh Báo Cáo Plugin: AxVaults (server1_7943d656)

- **Mã kênh (Unit ID)**: `axvaults`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `AxVaults-2.15.3.jar`
- **Nhóm chức năng**: Quản lý kho đồ cá nhân (Player Vaults / Storage)
- **Trạng thái**: Đã cài đặt với 1 file cơ sở dữ liệu H2 khởi tạo (~233 KB), nhưng cấu hình còn ở trạng thái mặc định (chưa Việt hóa, chưa cấu hình blacklist vật phẩm thực tế, chưa liên kết menu Tu Tiên).

## 1. Vai Trò & Tóm Tắt
AxVaults (bản 2.15.3) là plugin quản lý kho đồ cá nhân ảo (Player Vaults) cho người chơi trên server Tu Tiên server1_7943d656, giúp mở rộng không gian lưu trữ vật phẩm qua giao diện rương 54 ô và hệ thống lệnh /pv, /vault, /axvaults. Hiện tại toàn bộ file config.yml và messages.yml vẫn giữ nguyên cấu hình gốc tiếng Anh của nhà phát triển Artillex Studios, chưa được Việt hóa hay tùy chỉnh cho bộ vật phẩm Tu Tiên.

## 2. Dùng Cho Việc Gì Trong Gameplay
AxVaults đóng vai trò là hệ thống kho đồ cá nhân ảo (Player Vaults / Tủ Đồ Riêng) cho phép người chơi cất giữ tài nguyên, trang bị MMOItems, nguyên liệu luyện khí và vật phẩm giá trị ở bất kỳ đâu thông qua lệnh (/pv, /vault, /axvaults) thay vì chỉ dùng Ender Chest hoặc rương đặt ngoài thế giới. Trong gameplay Tu Tiên MMORPG, đây thường là đặc quyền mở rộng túi đồ theo rank, cảnh giới hoặc gói nạp. Tuy nhiên theo dữ liệu thực tế, plugin này hiện chỉ mới được cài đặt ở trạng thái mặc định và chưa được tích hợp sâu vào menu hay kịch bản Tu Tiên (không có dữ liệu riêng về quái, thế giới, shop hay tỷ lệ drop bên trong AxVaults).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Lưu trữ kho đồ ảo cá nhân dạng GUI (AxVaults-2.15.3.jar) sử dụng cơ sở dữ liệu cục bộ database.type: h2, có chu kỳ tự động lưu từ RAM xuống database mỗi 5 phút (auto-save-minutes: 5) và tự động xóa rương rỗng khỏi DB (delete-empty-vaults: true).
- Kích thước giao diện mặc định tối đa: menu chọn rương (vault-selector-rows: 6), menu chọn biểu tượng rương (item-picker-rows: 6) và mỗi rương chứa đồ (vault-storage-rows: 6, tương đương 54 ô mỗi rương).
- Chế độ phân quyền và hiển thị: permission-mode: 0 (cần quyền riêng cho từng rương), show-locked-vaults: true (vẫn hiện rương chưa mở khóa), selector-item-amount-mode: 1 (số lượng item đại diện bằng số thứ tự rương, reset khi đạt 64), max-vault-amount: -1 (không giới hạn số rương hiển thị), clicking-outside-open-selector: false, selector-stay-open: false.
- Bộ lọc vật phẩm trong config.yml: blacklist-items đang để 2 mẫu mặc định của plugin (BARRIER custom-model-data 100 tên '*Some custom item*' và BARRIER custom-model-data 150 tên '*Another custom item*'); mmoitems-type-whitelist: [] (rỗng), vanilla-item-whitelist: [] (rỗng), block-vanilla-items: false (cho phép cất mọi loại vật phẩm MMOItems và vanilla).
- Hiệu ứng và bảo vệ GUI: gui-refresh-cooldown-milliseconds: 100, async-item-serializer: false (tắt serialize bất đồng bộ để tránh mất đồ), vault-selector-blocks: [] (chưa gán block nào để mở nhanh menu rương). Âm thanh sử dụng block.barrel.open|1.0|1.0 khi mở và block.barrel.close|1.0|1.0 khi đóng hoặc chọn icon.

## 4. Lệnh & Quyền Chính
- Lệnh người chơi (aliases trong config.yml): /axvaults, /axvault, /vault, /vaults, /pv, /axpv. Lệnh cụ thể: /axvaults (mở menu chọn rương) và /axvaults <so> (mở trực tiếp rương theo số thứ tự).
- Lệnh quản trị (aliases trong config.yml): /axvaultsadmin, /axvaultadmin, /vaultadmin, /vaultsadmin. Các lệnh con trong messages.yml: view <player> <vault>, forceopen <player>, set [number], reload, delete <player> <vault>, stats, converter <plugin>, save, debug.
- Quyền (permissions) ghi nhận trong config.yml: axvaults.vault.<so> (mở khóa từng rương, hiện đang dùng permission-mode: 0 nên phải cấp riêng từng rương), axvaults.rows.<so> (ghi đè số hàng của rương, mặc định 6 hàng), và <plugin-name>.update-notify (nhận thông báo cập nhật khi đăng nhập). Trong snapshot LuckPerms không có file dữ liệu quyền văn bản nên chưa xác minh được rank nào đã được cấp quyền thực tế.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu My Vaults (guis.selector trong messages.yml, tiêu đề '&0My Vaults', 6 hàng): rương đã sở hữu (item-owned) dùng vật phẩm BARREL với tên '&#55ff00&lVault #%num%', lore hiển thị số ô đã dùng 'Slots: %used%/%max%', thao tác Click để mở rương và Shift + Click để đổi biểu tượng (Change Item). Rương chưa mở khóa (item-locked) dùng RED_STAINED_GLASS_PANE với tên '&#FF0000&lVault #%num%', lore báo chưa mở khóa ('Locked Vault').
- Menu Item Picker (guis.item-picker trong messages.yml, tiêu đề '&0Item Picker', 6 hàng): cho phép người chơi đổi hình ảnh đại diện cho từng rương trong danh sách.
- Menu Vault (guis.vault trong messages.yml, tiêu đề '&0Vault #%num%', 6 hàng mặc định): giao diện rương chứa vật phẩm 54 ô. Các nút điều hướng dùng chung (gui-items): close (BARRIER - 'Close'), back (BARRIER - 'Back'), previous-page (ARROW - 'Previous Page'), next-page (ARROW - 'Next Page').
- Vật phẩm bị cấm mặc định trong config.yml (blacklist-items): chỉ có 2 mẫu thử nghiệm là BARRIER (custom-model-data 100, tên '*Some custom item*') và BARRIER (custom-model-data 150, tên '*Another custom item*'). Không có vật phẩm thực tế của Tu Tiên, shop, quái hay thế giới nào được khai báo trong thư mục AxVaults.

## 6. Liên Kết Hệ Sinh Thái Plugin
- AxAPI: thư viện nền tảng bắt buộc của hệ sinh thái Artillex Studios (cùng có mặt với AxTrade và AxKoth trong thư mục plugins).
- MMOItems: có tích hợp trực tiếp thông qua 3 tùy chọn mmoitems-type-whitelist, vanilla-item-whitelist và block-vanilla-items trong config.yml, nhưng hiện tại đều để trống/tắt nên chưa áp dụng hạn chế nào đối với trang bị hay nguyên liệu MMOItems.
- LuckPerms: chịu trách nhiệm cấp quyền axvaults.vault.<so> và axvaults.rows.<so>, tuy nhiên không có dữ liệu config quyền LuckPerms trong snapshot để kiểm tra rank Tu Tiên.
- LeDatSignLink (membership-gui): các file membership-buy-1.yml, membership-buy-2.yml, membership-buy-3.yml và membership-top.yml có ghi quyền lợi 1, 2, 3 và 5 /pv, nhưng các mục này nằm trong phần quyền lợi của cụm Earth, không phải của server Tu Tiên. Trong TuTienCore, zMenu và Skript chưa ghi nhận chỗ nào gọi trực tiếp lệnh /axvaults hay /pv.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chưa bản địa hóa và đồng bộ UI: toàn bộ messages.yml (tiêu đề menu, lore, thông báo lỗi, help) vẫn là tiếng Anh mặc định với mã màu legacy &0, chưa chuyển sang tiếng Việt và phong cách giao diện của server Tu Tiên.
- Lỗ hổng blacklist-items mặc định: blacklist-items chỉ chặn 2 item mẫu BARRIER ('*Some custom item*' và '*Another custom item*'). Cần bổ sung các vật phẩm khóa (soulbound), vật phẩm nhiệm vụ, item giao diện hoặc vật phẩm sự kiện đặc thù để tránh người chơi cất giữ lách cơ chế hoặc làm đầy DB không cần thiết.
- Rủi ro phân quyền permission-mode: 0: chế độ này bắt buộc cấp quyền lẻ cho từng rương (axvaults.vault.1, axvaults.vault.2...). Nếu quản trị viên cấp thiếu số thứ tự, người chơi có thể mở được rương số cao nhưng bị khóa rương số thấp. Nên xem xét đổi sang permission-mode: 1 nếu muốn cấp theo bậc VIP kế thừa.
- Hiển thị rương khóa gây rối mắt: show-locked-vaults: true kết hợp max-vault-amount: -1 và 6 hàng GUI khiến người chơi mới thấy hàng loạt ô kính đỏ bị khóa dù chưa sở hữu rương nào.
- Giới hạn đồng bộ đa cụm với H2 và chu kỳ lưu 5 phút: database.type: h2 chỉ phù hợp 1 máy chủ đơn, không chia sẻ dữ liệu kho đồ giữa các cụm nếu server chạy mạng nhiều cụm. Ngoài ra auto-save-minutes: 5 có thể gây mất dữ liệu thay đổi trong khoảng dưới 5 phút nếu server bị crash đột ngột.
- Lỗi đọc metadata file JAR và bật update-notifier.on-join: công cụ scan báo lỗi 'unpack requires a buffer of 32 bytes' khi đọc descriptor của AxVaults-2.15.3.jar (cần kiểm tra tính toàn vẹn file JAR trên server). Đồng thời nên tắt update-notifier.on-join để tránh thông báo phiên bản cho người chơi khi đăng nhập.
