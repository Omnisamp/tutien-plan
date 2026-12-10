# Kênh Báo Cáo Plugin: PlayerPoints (server1_7943d656)

- **Mã kênh (Unit ID)**: `playerpoints`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `PlayerPoints-3.3.6.jar`
- **Nhóm chức năng**: Economy & Premium Currency (Tiền tệ cao cấp / Điểm nạp)
- **Trạng thái**: Hoạt động cốt lõi, đang bật và liên kết sâu với 11+ plugin kinh tế, shop, hòm quà, hội viên và phân tích dòng tiền trên server.

## 1. Vai Trò & Tóm Tắt
PlayerPoints (phiên bản 3.3.6) là plugin quản lý đơn vị tiền tệ nạp/cao cấp trung tâm của server Tu Tiên, được Việt hóa thành 'Tiên Ngọc' với lệnh bí danh /tiengoc và /p, lưu dữ liệu tập trung trên SQLite (playerpoints.db) cùng nhật ký giao dịch.

## 2. Dùng Cho Việc Gì Trong Gameplay
PlayerPoints đóng vai trò là hệ thống tiền tệ cao cấp (đơn vị chính thức trên server là 'Tiên Ngọc', gọi thân quen ở một số menu là 'xu' hoặc 'Cổ thạch') vận hành song song với tiền tệ thường (Vault/Linh Thạch). Người chơi kiếm Tiên Ngọc chủ yếu từ việc nạp chuyển xu từ Lobby về cụm Tu Tiên, nhận thưởng mốc nạp/nạp lần đầu, thắng KOTH PvP hoặc tham gia sự kiện GG vote, sau đó dùng để mua vũ khí đặc biệt, linh thú, chìa khóa hòm gacha, gói bundle, tẩy luyện trang bị/linh căn, gói hội viên (VIP/MVP), ngoại hình cosmetics, lò luyện khí cao cấp và giao dịch ngang hàng qua AxTrade.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản và lưu trữ: PlayerPoints-3.3.6.jar (651,484 bytes). Sử dụng SQLite cục bộ tại file playerpoints.db (khoảng 14.5 MB, mysql-settings.enabled: false), bật cache 30 giây (cache-duration: 30) và ghi log giao dịch vào bảng playerpoints_transaction_log (log-transactions: true).
- Bản địa hóa tiền tệ Tiên Ngọc: locale: vi_VN. Tiền tố chat trong vi_VN.yml đặt là '[Tiên Ngọc]' với màu gradient #D98BFF đến #FF71C8, tên đơn vị số ít và số nhiều đều là 'Tiên Ngọc'. Số dư khởi tạo cho người chơi mới là 0 (starting-balance: 0).
- Hệ thống điểm khóa tạm thời (locked-points): Đang bật (enabled: true), thời gian khóa mặc định 3d, tối đa 3650d, chu kỳ kiểm tra mở khóa 60 giây, hiển thị 10 mục mỗi trang khi xem /points locked. Có đầy đủ thông báo tiếng Việt không dấu cho các lệnh locked ở cuối file vi_VN.yml.
- Bảng xếp hạng và đồng bộ proxy: Bật leaderboard (leaderboard-disable: false), 10 người/trang, cập nhật placeholder bảng xếp hạng mỗi 15 giây cho top 10 (leaderboard-placeholder-entries: 10). Bật bungeecord-send-updates: true để đẩy cập nhật qua proxy. Tab-complete chỉ hiện người chơi online không tàng hình (tab-complete-show-all-players: false, làm mới danh sách mỗi 300 giây).
- Các tích hợp nội bộ đang tắt trong config.yml: vault: false, treasury: false, vote.enabled: false (Votifier hook tắt vì server nhận thưởng vote/chuyển xu qua plugin backend riêng), discord-webhook.enabled: false (chưa bật audit webhook khi /points give), legacy-database-mode.enabled: false.

## 4. Lệnh & Quyền Chính
- Lệnh chính /points với bí danh (aliases) là /p và /tiengoc (trong commands/points.yml, enabled: true, priority: false). Không đặt bí danh riêng cho các lệnh con.
- Lệnh người chơi hay dùng: /points me (hoặc gõ /points do base-command-redirect: me), /points pay <player> <amount> (không giới hạn tối thiểu vì minimum-pay-amount: -1), /points lead [page] (xem bảng xếp hạng, 10 người mỗi trang), /points look <player>, /points help.
- Lệnh quản trị và vận hành: /points give, /points giveall, /points take, /points set, /points reset, /points broadcast, /points reload, /points version. Hỗ trợ cờ -lock hoặc -lock:<thời gian> (kèm -s để ẩn thông báo) khi give điểm khóa tạm thời, kèm cụm lệnh /points locked, /points locked release <id> confirm, /points locked cancel <id> confirm.
- Lệnh quản lý dữ liệu và tài khoản: /points account create <name>, /points account delete <name> confirm, /points export [confirm], /points import [confirm], /points convert <plugin> [currency] confirm, /points importlegacy. Lưu ý: file plugin.yml trong JAR chưa trích xuất được do lỗi đọc descriptor (error: unpack requires a buffer of 32 bytes), nên danh sách node permission mặc định của PlayerPoints 3.3.6 chưa xuất trực tiếp từ JAR trong bản quét này.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Shop Vũ Khí (zMenu/inventories/shopdonate_weapons.yml): Thương Lan Hàn Nguyệt Kiếm (42 Tiên Ngọc), Xích Viêm Phần Thiên Đao (80), Trấn Nhạc Trọng Kiếm (148), Thanh Trúc Phong Vân Kiếm (268), Đột Biến Thạch (54), 1/10 Chìa Bí Cảnh Thượng Cấp (23 / 184), 1/10 Chìa Pháp Khí & Phù Ấn (26 / 208), 1/10 Chìa Bảo Vật & Bí Kíp (26 / 208), 1/10 Chìa Rương Tiên Bảo (30 / 240), 1/10 Bảo Hộ Phù (22 / 176), 10 Chìa Linh Thạch & Đan (105).
- Shop Linh Thú (zMenu/inventories/shopdonate_pets.yml): Tinh Hà Điểu (45), Long Lân Câu (45), Tiểu Phượng (100), Kỳ Lân Ấu (100), Thanh Long Ấu (250), Chu Tước Ấu (250), 1/10 Chìa Hòm Linh Thú (25 / 200), 100/500 Mảnh Linh Thú (65 / 295), Tháo Skin Linh Thú (22), 10 Chìa Linh Thạch & Đan (105).
- Shop Tẩy Luyện & Tài Nguyên (zMenu/inventories/shopdonate_rolls.yml): Tẩy Tủy Linh Căn RNG (16), Túi Kiếm Ý +300 EXP (50), Tu Luyện Offline x2 30 Ngày (75), 5/10 Thiên Cơ Lệnh Gacha (45 / 85), Tẩy Thiên Phú Hồn Phiên (25), Tẩy Luyện Vũ Khí Ô 1 (30), Hợp Thành Phù Hồn Phiên (36), Tháo Ngọc Khảm GEM_REMOVER (16), 10 Chìa Hòm Ngoại Hình (120).
- Gói Bundle (zMenu/inventories/BUNDLE.yml): Tân Thủ Khởi Hành (53 Tiên Ngọc), Kiếm Đạo Đột Phá (160), Linh Thú & Bí Cảnh (305), Chinh Phạt Tháp Vô Tận I (640), Chinh Phạt Tháp Vô Tận II (1300), Chí Tôn Khai Thiên (2520).
- Mốc Nạp và Nạp Lần Đầu (zMenu/inventories/NAPLANDAU.yml, MOCNAP/): Nạp lần đầu tặng 50 Tiên Ngọc cùng Thanh Mộc Kiếm, Tinh Hà Điểu, Thanh Phong Kiếm. Chuỗi mốc nạp từ 50k đến 40tr thưởng từ 10 đến 15,000 Tiên Ngọc qua lệnh points give.
- Hòm Ngoại Hình (HexoCrates/crates/tt_ngoai_hinh.yml): Mở trực tiếp bằng 30 Tiên Ngọc (currency: tienngoc), có cơ chế bảo hiểm pity legendary mỗi 60 lượt (tỷ lệ rarity: common 60%, uncommon 25%, rare 10%, epic 4%, legendary 1%).
- Hội viên cụm (LeDatSignLink/membership-gui/): Gói VIP 30 ngày giá 50 Tiên Ngọc (membership-buy-1.yml), MVP 30 ngày giá 200 (membership-buy-2.yml), gói bậc 3 giá 500 (membership-buy-3.yml).
- Lò Luyện Khí (TuTienForge): station-tiers.yml bán Tier 5 giá 100 và Tier 6 giá 200 Cổ thạch (PlayerPoints); stations/PhamCapLuyenKhiLo.yml tier-5 giá 5; stations/LinhCapLuyenKhiLo.yml tier-1 đến tier-5 có mức buy-playerpoints lần lượt là 10, 15, 20, 30, 45 (shop-enabled: false trên file này nhưng vẫn định nghĩa giá).

## 6. Liên Kết Hệ Sinh Thái Plugin
- zMenu: Dùng placeholder %playerpoints_points% để hiển thị ví Tiên Ngọc và kiểm tra điều kiện mua, kết hợp lệnh console 'points take %player_name% <giá>' và 'points give %player_name% <số lượng>' trên toàn bộ hệ thống shop donate, gói bundle, nạp lần đầu, duy trì nạp và mốc nạp.
- LeDatChuyenXuBackend: Cấu hình server.name là 'tutien', apply.mode là 'PLAYERPOINTS_API' (require-online: false), cho phép cộng Tiên Ngọc (xu nạp từ sảnh) trực tiếp qua PlayerPoints API kể cả khi người chơi đang offline.
- LeDatVote-Backend: Cấu hình gg-event.xu-fallback-command là 'points give {player} {xu}' để thưởng Tiên Ngọc khi có sự kiện GG vote.
- LeDatSignLink (membership-gui): Dùng %playerpoints_points% và currency PLAYERPOINTS trong membership-buy-1.yml, membership-buy-2.yml, membership-buy-3.yml để bán gói hội viên cụm 30 ngày (VIP giá 50, MVP giá 200, gói bậc 3 giá 500).
- HexoCrates: Khai báo tiền tệ mặc định và mục 'tienngoc' (balance: %playerpoints_points%, take: 'points take %player% %amount%', give: 'points give %player% %amount%'). Hòm Ngoại Hình (tt_ngoai_hinh.yml) đặt price: 30, currency: tienngoc.
- TuTienForge: Dùng PlayerPoints (gọi là 'Cổ thạch' trong ngôn ngữ TuTienForge) qua thuộc tính buy-playerpoints để mua một số lò luyện khí bậc cao trong station-tiers.yml và các file trong stations/.
- LeDatCosmetics: Bật playerpoints.enabled: true (hiển thị đơn vị là 'xu') để mở khóa vật phẩm trang trí ngoại hình bằng Tiên Ngọc.
- AxTrade và nightcore: AxTrade/currencies.yml bật giao dịch tiền tệ PlayerPoints (register: true, name: points) cho phép người chơi trade Tiên Ngọc với nhau; nightcore/currencies.yml cũng đăng ký hook playerpoints.
- AxKoth: Sự kiện PvP KOTH (AxKoth/koths/PvP.yml) thưởng trực tiếp bằng lệnh 'points give %player% 30' (hiển thị là 30 Points) cho người thắng.
- TurtleGiftCode: Mã quà tặng cấu hình tại TurtleGiftCode/config.yml (mục code '129', hiện enable: false) có lệnh 'CONSOLE_COMMAND points give %player_name% 129'.
- LeDatFunnel: Bật player-points: true để theo dõi dòng tiền vào/ra (free, paid, spend) và tốc độ tiêu thụ Tiên Ngọc qua lệnh /funnel economy.
- BangHoi: Có hỗ trợ PLAYERPOINTS trong chú thích cấu hình nâng cấp bang (upgrade.yml), nhưng hiện tại max-storages và max-members đều đang để currency-type: VAULT.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Tên gọi đơn vị chưa đồng nhất giữa các plugin: PlayerPoints locale đặt là 'Tiên Ngọc', LeDatCosmetics và LeDatSignLink hiển thị là 'xu', TuTienForge gọi là 'Cổ thạch', còn AxKoth/nightcore hiển thị là 'Points'. Dễ gây nhầm lẫn cho người chơi mới nếu không có giải thích rõ đây cùng là một loại tiền tệ.
- Lưu trữ SQLite kèm bungeecord-send-updates: true: Hiện mysql-settings.enabled là false (dùng file playerpoints.db cục bộ khoảng 14.5 MB). Nếu server chạy nhiều cụm chung proxy mà không dùng chung MySQL, chỉ bật bungeecord-send-updates có thể không đồng bộ số dư an toàn nếu ví dùng liên cụm (hiện LeDatChuyenXuBackend xử lý nạp về riêng cụm 'tutien'). Ngoài ra, file playerpoints.db đã phình tới 14.5 MB chủ yếu do log-transactions: true ghi lịch sử giao dịch liên tục vào bảng playerpoints_transaction_log mà không tự xóa.
- Rủi ro thao tác qua lệnh console với dấu phẩy/tên biến ở plugin ngoài: Một số nơi như zMenu, HexoCrates, AxKoth gọi 'points take/give' qua console command thay vì API trực tiếp (khác với LeDatChuyenXuBackend dùng PLAYERPOINTS_API). Cần đảm bảo ở zMenu bước kiểm tra placeholder %playerpoints_points% và bước trừ 'points take' không bị race condition khi người chơi spam click nhanh, và nhớ rằng file playerpoints.db không có trong snapshot text nên chưa kiểm tra trực tiếp được số lượng dòng log hay số dư thực tế trong DB.
- Chưa bật Discord webhook audit cho /points give (discord-webhook.enabled: false) và trong locale/vi_VN.yml dòng command-take-taken đang để rỗng ('') còn phần locked-points (dòng 127-142) đang viết tiếng Việt không dấu, chưa đồng bộ thẩm mỹ với phần tiếng Việt có dấu phía trên.
- Lỗi trích xuất JAR descriptor: Bản quét tự động báo lỗi 'unpack requires a buffer of 32 bytes' khi đọc PlayerPoints-3.3.6.jar (không đọc được metadata plugin.yml từ file JAR), nên mọi đánh giá cấu hình lệnh/quyền chỉ dựa trên thư mục cấu hình và các plugin gọi tới nó.
