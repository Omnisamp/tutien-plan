# Kênh Báo Cáo Plugin: Vault (server2_01e721c5)

- **Mã kênh (Unit ID)**: `vault`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `Vault.jar`
- **Nhóm chức năng**: Core API - Kinh tế, Quyền hạn và Chat Bridge (Economy, Permissions and Chat API)
- **Trạng thái**: Hoạt động với cấu hình tối giản mặc định (chỉ có update-check: true trong config.yml), nhưng tệp Vault.jar gặp lỗi đọc descriptor khi quét tự động.

## 1. Vai Trò & Tóm Tắt
Plugin hạ tầng cầu nối API chuẩn (Economy, Permissions, Chat) kết nối giữa nhà cung cấp dữ liệu (Essentials, LuckPerms) với toàn bộ hệ thống gameplay TuTien và Skyblock trên server2_01e721c5.

## 2. Dùng Cho Việc Gì Trong Gameplay
Vault là plugin cầu nối API trung tâm về kinh tế (Economy), quyền hạn (Permissions) và tiền tố/hậu tố trò chuyện (Chat) trên server2_01e721c5 (Purpur 1.21.11). Trong gameplay TuTien Skyblock, người chơi không tương tác trực tiếp với lệnh hay giao diện riêng của Vault, nhưng toàn bộ dòng tiền chính là Linh Thạch (do Essentials quản lý) đều đi qua Vault để phục vụ mua bán tại cửa hàng (EconomyShopGUI, ShopGUIPlus), tiến hóa kiếm bay (TuTienCore), chế tạo trang bị (EpicCraftCustom), đóng góp quỹ bang hội/đội (BetterTeams, ClansPlus, BangHoi), đấu giá (TurtleAuction) và giao dịch đảo (SuperiorSkyblock2).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tệp cấu hình duy nhất: plugins/Vault/config.yml (dung lượng 19 bytes, 1 tệp .yml trong thư mục plugins/Vault).
- update-check: true - bật tự động kiểm tra phiên bản cập nhật của Vault khi khởi động hoặc định kỳ.
- Kích thước tệp thực thi plugins/Vault.jar: 272321 bytes. Không có thêm tệp ngôn ngữ, tệp lưu trữ dữ liệu hay cấu hình phụ nào khác trong plugins/Vault/.

## 4. Lệnh & Quyền Chính
- Lệnh và quyền trích từ Vault.jar: không đọc được từ dữ liệu tự động do lỗi giải nén descriptor (jar_descriptor trả về descriptor_type: null, commands: {}, permissions_count: 0, error: "unpack requires a buffer of 32 bytes").
- Thư mục cấu hình plugins/Vault/ chỉ chứa duy nhất tệp config.yml (19 bytes), không định nghĩa lệnh hay nhóm quyền tùy chỉnh nào trong file cấu hình.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vault không tự tạo vật phẩm, rương quà (crates), tỷ lệ rơi, menu GUI, thế giới hay quái vật riêng trong dữ liệu cấu hình. Mọi vật phẩm, công thức chế tạo hoặc menu cửa hàng dùng đơn vị tiền tệ từ Vault đều nằm ở các plugin tiêu thụ như ShopGUIPlus, EconomyShopGUI, TuTienCore và EpicCraftCustom.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Essentials (plugins/Essentials/config.yml): đóng vai trò nhà cung cấp kinh tế (Economy Provider) cho Vault với đơn vị tiền tệ Linh Thạch (currency-symbol: '&f<glyph:linhthach_icon>'), số dư khởi đầu 0, giới hạn max-money: 10000000000000, min-money: -10000, economy-log-enabled: false.
- LuckPerms (plugins/LuckPerms/config.yml): đóng vai trò nhà cung cấp quyền hạn và chat prefix/suffix cho Vault với các thiết lập vault-unsafe-lookups: false, vault-group-use-displaynames: true, vault-npc-group: default, vault-npc-op-status: false, use-vault-server: false, vault-server: global, vault-include-global: true, vault-ignore-world: false.
- PlaceholderAPI (plugins/PlaceholderAPI/config.yml): cấu hình định dạng rút gọn số dư Vault (k cho nghìn, M cho triệu, B cho tỷ, T cho nghìn tỷ, Q cho triệu tỷ).
- EconomyShopGUI (economy-provider: VAULT, use-vault-prefix-suffix: true) và ShopGUIPlus (mục VAULT: "<glyph:linhthach_icon> Linh Thạch&f "): dùng Vault làm cầu nối giao dịch mua bán trong cửa hàng.
- TuTienCore (plugins/TuTienCore/config.yml): trừ tiền Vault (Linh Thạch) khi người chơi tiến hóa kiếm bay qua lệnh /ttc flysword evolve (cấp 2 cần vault-cost: 100000, cấp 3 cần vault-cost: 300000).
- EpicCraftCustom: kiểm tra điều kiện Vault (CheckVault: true) ở nhiều công thức chế tạo thuộc các nhóm thienco, linhduoc, thudanggiap, TT2026_Thienco, trade_hoe, TT2026_KIEM, trungthufix với thông báo CraftVaultLore yêu cầu tiền Vault để chế tạo.
- Các hệ thống bang hội, nhiệm vụ, đấu giá và đảo sử dụng Vault: BetterTeams (useVault: true cho quỹ team), ClansPlus và BangHoi (type: VAULT), TurtleQuest (integrations.vault.enabled: true), TurtleAuction (lấy prefix Chat và kiểm tra hệ thống thanh toán Vault), SuperiorSkyblock2 (xử lý giao dịch kinh tế trên đảo).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất metadata tệp Vault.jar: jar_descriptor báo lỗi "unpack requires a buffer of 32 bytes", khiến descriptor_type, name, version, main, commands và permissions_count đều trả về null hoặc rỗng. Cần kiểm tra trực tiếp tính toàn vẹn của tệp plugins/Vault.jar hoặc xác nhận bản Vault đang chạy (Vault gốc hay VaultUnlocked hỗ trợ Purpur 1.21.11 / Folia).
- Cảnh báo hiệu năng khởi động: update-check đang đặt là true. Trên server sản xuất có nhiều plugin phụ thuộc Vault, việc gọi kiểm tra cập nhật ra ngoài mạng khi khởi động có thể gây trễ nhỏ hoặc tạo cảnh báo log nếu dịch vụ kiểm tra phiên bản cũ của Vault không còn phản hồi ổn định. Khuyến nghị cân nhắc đặt update-check: false sau khi đã chốt phiên bản Vault ổn định.
- Thiếu ghi log giao dịch kinh tế tập trung: trong Essentials (nhà cung cấp Economy chính cho Vault), tùy chọn economy-log-enabled và economy-log-update-enabled đều đang là false. Nếu xảy ra lỗi dupe tiền hoặc thất thoát Linh Thạch qua các plugin gọi Vault (ShopGUIPlus, EconomyShopGUI, TurtleAuction, TuTienCore), quản trị viên sẽ không có nhật ký giao dịch để truy vết.
- Rủi ro xung đột hoặc phụ thuộc dây chuyền: nhiều plugin cốt lõi (SuperiorSkyblock2, TuTienCore, EpicCraftCustom, EconomyShopGUI, ShopGUIPlus, TurtleAuction, BetterTeams, ClansPlus, BangHoi) phụ thuộc cứng hoặc mềm vào Vault. Nếu Vault tải lỗi hoặc Essentials/LuckPerms không đăng ký provider kịp thời, các tính năng giao dịch, chế tạo tốn tiền và chat prefix sẽ ngừng hoạt động đồng loạt.
- Tối ưu an toàn luồng (Thread Safety): LuckPerms đã cấu hình vault-unsafe-lookups: false để chặn tra cứu offline player trên main thread qua Vault, đây là cấu hình tốt giúp giảm nguy cơ lag main thread trên Purpur 1.21.11.
