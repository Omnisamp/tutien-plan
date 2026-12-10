# Kênh Báo Cáo Plugin: Vault (server1_7943d656)

- **Mã kênh (Unit ID)**: `vault`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `Vault.jar`
- **Nhóm chức năng**: Plugin thư viện API trung gian (Economy, Permissions, Chat Bridge)
- **Trạng thái**: Cấu hình tối giản mặc định, đang đóng vai trò lớp trung gian cho nhiều plugin nhưng cần kiểm tra lại tệp Vault.jar do bộ phân tích JAR báo lỗi unpack requires a buffer of 32 bytes.

## 1. Vai Trò & Tóm Tắt
Vault là plugin thư viện API trung gian bắt buộc trên server Purpur 1.21.11, dùng để kết nối các hệ thống Economy, Permission và Chat với toàn bộ hệ sinh thái plugin trên server. Dữ liệu thực tế cho thấy thư mục cấu hình plugins/Vault chỉ có 1 file duy nhất là config.yml với dung lượng 19 bytes.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong server Tu Tiên / MMORPG server1_7943d656, Vault là nền tảng trung gian để các tính năng kinh tế và quyền hạn vận hành đồng bộ: người chơi dùng số dư tiền tệ Vault (do Essentials quản lý) để giao dịch trong AxTrade, lập và nâng cấp bang hội trong BangHoi, tham gia cược tiền minigame trong LeDatQuests, chế tạo trang bị và nguyên liệu sự kiện trong EpicCraftCustom, hoặc sử dụng tính năng trong LeDatGarden, đồng thời hiển thị số dư trên giao diện VietHUD thông qua PlaceholderAPI.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- plugins/Vault/config.yml chỉ có duy nhất 1 khóa cấu hình: update-check: true (19 bytes).
- Không có cấu hình menu, vật phẩm, rương, quái, thế giới hay cửa hàng nào bên trong thư mục plugins/Vault.
- Vault đóng vai trò API cầu nối chuẩn hóa giữa các plugin cung cấp dịch vụ (như Essentials Economy và LuckPerms) với các plugin tiêu thụ dịch vụ kinh tế, quyền hạn và prefix/suffix.

## 4. Lệnh & Quyền Chính
- Trong dữ liệu trích xuất từ Vault.jar, mục commands là {} và permissions_count là 0 do bộ đọc descriptor gặp lỗi khi đọc file jar.
- Thực tế thư mục plugins/Vault chỉ có 1 file là config.yml và không định nghĩa lệnh gameplay hay bộ quyền tùy chỉnh nào cho người chơi.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Bản thân plugin Vault không chứa vật phẩm, rương, tỷ lệ rơi, menu, thế giới, quái hay shop nào; thư mục plugins/Vault chỉ có duy nhất 1 tệp config.yml (19 bytes).
- Các mục liên quan đến giá tiền Vault ghi nhận từ plugin khác trên cùng server: phí tạo bang hội trong BangHoi là 1000 (type: VAULT), vault-money trong LeDatGarden là 20000, các công thức trade_hoe (1 đến 21) và Event_trade_ring (gem, gemhp, gemmana, gemgiap, gemdmg, ring1s, ring_2s, event_3s, event_4s) cùng nguyenlieu5s trong EpicCraftCustom bật CheckVault: true, và mục tiền tệ Vault (name: money) trong AxTrade.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Essentials (plugins/Essentials/config.yml): cung cấp hệ thống Economy (starting-balance: 0, max-money: 10000000000000, min-money: -10000, minimum-pay-amount: 0.001, economy-log-update-enabled: false để tắt ghi log giao dịch qua Vault).
- LuckPerms (plugins/LuckPerms/config.yml): tích hợp Vault cho quyền và nhóm (vault-unsafe-lookups: false, vault-group-use-displaynames: true, vault-npc-group: default, vault-npc-op-status: false, use-vault-server: false, vault-server: global, vault-include-global: true, vault-ignore-world: false).
- PlaceholderAPI (plugins/PlaceholderAPI/config.yml): cấu hình định dạng số cho expansion vault (thousands: k, millions: M, billions: B, trillions: T, quadrillions: Q) để hiển thị trên HUD như VietHUD (%vault_eco_balance_formatted%).
- AxTrade (plugins/AxTrade/currencies.yml và guis.yml): đăng ký tiền tệ Vault với tên money trong giao dịch giữa người chơi và dùng placeholder %vault_eco_balance_fixed%.
- BangHoi (plugins/BangHoi/config.yml và upgrade.yml): yêu cầu tiền tệ loại VAULT với giá trị 1000 khi tạo bang hội và dùng VAULT làm currency-type trong nâng cấp bang hội.
- LeDatGarden (plugins/LeDatGarden/integrations.yml và config.yml): bật vault: true và sử dụng vault-money: 20000 trong cấu hình Linh Mộc Tu Luyện.
- LeDatQuests (plugins/LeDatQuests/messages.yml): các minigame như ClickGame, Trốn Tìm, Oẳn Tù Tì, Dò Mìn yêu cầu có Vault và economy để hoạt động và cược tiền.
- EpicCraftCustom (plugins/EpicCraftCustom/craft/): nhiều công thức chế tạo trong trade_hoe, Event_trade_ring, event_ticketboss đặt CheckVault: true và hiển thị CraftVaultLore khi thiếu tiền Vault.
- TuTienCore (plugins/TuTienCore/config.yml): đang đặt integrations.vault: false (chưa bật tích hợp Vault trực tiếp trong core này).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc descriptor tệp Vault.jar: dữ liệu trích xuất ghi nhận kích thước 274430 bytes nhưng gặp lỗi unpack requires a buffer of 32 bytes và không đọc được descriptor_type, name, version hay main. Cần kiểm tra lại tệp plugins/Vault.jar trên server xem file có bị hỏng, cắt giữa chừng khi tải lên hoặc dùng định dạng nén không chuẩn hay không.
- Cấu hình update-check: true trong plugins/Vault/config.yml: khi khởi động server, Vault sẽ thực hiện kết nối ra ngoài để kiểm tra phiên bản mới, có thể làm chậm nhẹ quá trình boot hoặc gây cảnh báo nếu máy chủ chặn kết nối mạng ra ngoài. Nên đặt thành false khi đã ổn định phiên bản trên production.
- Lệ thuộc đa plugin nhưng thiếu kiểm soát phiên bản từ dữ liệu JAR: do không đọc được version từ Vault.jar, cần xác minh trên console thực tế xem server đang chạy Vault bản gốc hay VaultUnlocked để đảm bảo tương thích ổn định với Purpur 1.21.11 và các plugin như LuckPerms, Essentials, AxTrade.
- Trong TuTienCore/config.yml, mục integrations.vault đang là false, cần xác nhận xem đây là chủ đích tách riêng hệ thống tiền tệ nội bộ của TuTienCore hay do quên bật tích hợp.
