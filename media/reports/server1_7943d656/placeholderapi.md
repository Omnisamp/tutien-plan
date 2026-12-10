# Kênh Báo Cáo Plugin: PlaceholderAPI (server1_7943d656)

- **Mã kênh (Unit ID)**: `placeholderapi`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `PlaceholderAPI-2.12.2.jar`
- **Nhóm chức năng**: Hạ tầng kết nối dữ liệu và hiển thị placeholder (Placeholder Engine)
- **Trạng thái**: Đang hoạt động với phiên bản mới (2.12.2), dùng rộng rãi ở nhiều plugin UI, nhưng tồn tại lỗi cấu trúc YAML nghiêm trọng ở nửa cuối file config.yml và rủi ro bảo mật từ expansion checkitem.

## 1. Vai Trò & Tóm Tắt
PlaceholderAPI 2.12.2 (PlaceholderAPI-2.12.2.jar, 1.160.690 bytes) là thư viện phân giải chuỗi biến (placeholder) trung tâm trên server Purpur 1.21.11. Trong thư mục plugins/PlaceholderAPI ghi nhận tổng cộng 14 tệp (493.076 bytes), gồm 1 tệp config.yml (5.118 bytes) và 13 tệp .jar expansion nằm ở thư mục con (không có nội dung text trong snapshot).

## 2. Dùng Cho Việc Gì Trong Gameplay
PlaceholderAPI đóng vai trò cầu nối dữ liệu trung tâm cho toàn bộ giao diện của server Tu Tiên / MMORPG. Nhờ plugin này, thông tin cảnh giới tu luyện, thanh tiến độ đột phá, lượng tiền tệ Vault, độ trễ mạng (ping), thanh máu trên đầu nhân vật, tình trạng sự kiện KOTH hoặc Boss và tên người chơi trong các menu nạp đầu, gói quà, bảng xếp hạng được đồng bộ theo thời gian thực lên TAB, Scoreboard, BossBar, NameTag, Chat, Hologram và GUI. Ngoài ra, expansion floodgate hỗ trợ nhận diện người chơi đăng nhập từ Minecraft Bedrock qua Geyser/Floodgate để điều chỉnh hiển thị phù hợp.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình lõi (config.yml dòng 13-22): check_updates: true, cloud_enabled: true, cloud_sorting: name, detect_malicious_expansions: true, use_adventure_provided_replacer: false, debug: false, boolean hiển thị "yes"/"no", date_format mặc định "MM/dd/yy HH:mm:ss".
- Expansion player (dòng 24-40): ngưỡng ping medium 50ms (&e), high 100ms (&c), low (&a), bộ chữ viết tắt 8 hướng la bàn N, S, NW, NE, E, SE, W, SW.
- Expansion server (dòng 41-55): đặt server_name là "A Minecraft Server", múi giờ "Asia/Ho_Chi_Minh", locale "en-US", hậu tố thời gian w/d/h/m/s, màu TPS high (&a), medium (&e), low (&c).
- Expansion localtime (dòng 56-57): định dạng ngày giờ "dd/MM/yyyy hh:mma".
- Expansion checkitem (dòng 58-60): bật cả give_enabled: true và remove_enabled: true, cho phép placeholder của checkitem thực thi tặng hoặc xóa vật phẩm trong túi người chơi.
- Expansion vault (dòng 61-67): cấu hình rút gọn tiền tệ theo mốc k (thousands), M (millions), B (billions), T (trillions), Q (quadrillions).
- Expansion progress (dòng 68-77): thanh tiến độ độ dài 10 ô (length: 10), maximum_value: 100, decimal: 2, ký hiệu ô vuông màu xanh lá cho đã hoàn thành (&a), màu vàng cho đang tiến hành (&e), màu xám cho phần còn lại (&7), chuỗi khi đầy là "&aCompleted", replace_placeholder: [",;."].
- Expansion formatter (dòng 78-111): rút gọn số lớn từ K, M, B, T, Q, Qi, Sx, Sp, Oc, No đến Dc với pattern "###.#" và rounding_mode half-up; định dạng số theo "en-US" pattern "#,###,###.##"; định dạng thời gian d/h/m/s/ms (ẩn các đơn vị bằng 0, condensed: false); làm tròn precision: 0.
- Expansion floodgate (dòng 112-143): ánh xạ loại thiết bị Java ("Java") và Bedrock ("Bedrock", "IOS", "WIN32", "XBOX", "PS4", "NX", "GOOGLE", "UWP", "OSX", "AMAZON", "GEARVR", "HOLOLENS", "DEDICATED", "UNKNOWN"), trạng thái is-bedrock ("true"/"false"), xbox-xuid, xbox-username, locale, version.
- Expansion string và math trong mục expansions (dòng 144-162): string dùng separator "_" và chuyển đổi chữ số 0-9 sang dạng chỉ số dưới (subscript); math đặt Decimals: 3, Rounding: half-up, Disable-Warnings: false, Debug: false.
- Khối cấu hình nằm sai vị trí và trùng lặp ở gốc file (dòng 163-252): mục string nằm ngoài khối expansions với replacements.cleanup ("_" thành rỗng), replacements.small-text (chuyển a-z sang chữ in hoa cỡ nhỏ small-caps và 0-9 sang chỉ số dưới), replacements.small-numbers, đồng thời bên trong string lại thụt lề lồng thêm 2 khối math và floodgate trùng lặp.

## 4. Lệnh & Quyền Chính
- Trong dữ liệu jar_descriptor của PlaceholderAPI-2.12.2.jar (1.160.690 bytes), bộ trích xuất snapshot gặp lỗi "unpack requires a buffer of 32 bytes" nên descriptor_type, commands và permissions_count chưa đọc được từ file mô tả bên trong JAR.
- Trong chú thích của plugins/PlaceholderAPI/config.yml (dòng 12) có ghi nhận lệnh tải expansion từ eCloud là "/papi ecloud".
- PlaceholderAPI không tự khai báo vật phẩm hay quyền gameplay riêng trong config.yml, mà cung cấp dữ liệu cho các lệnh và điều kiện quyền của plugin khác (ví dụ zMenu dùng %player_name% trong lệnh cấp quyền "lp user %player_name% permission set ..." ở mocnap-claim.yml, NAPLANDAU.yml, BUNDLE.yml).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Bản thân PlaceholderAPI không chứa danh sách vật phẩm, rương, tỷ lệ rơi đồ, quái hay shop trong plugins/PlaceholderAPI/config.yml (chỉ có 1 file config.yml và 13 file .jar expansion bị bỏ qua khi tải snapshot).
- Trong dữ liệu các plugin sử dụng PlaceholderAPI trên server: zMenu dùng %player_name% trong menu NAPLANDAU.yml (cấp vật phẩm SWORD THANH_MOC_KIEM, pet_13, skin_kiem_thanh_phong, TICKET, MONEY) và BUNDLE.yml (cấp SWORD THUONG_LAN_KIEM, SWORD XICH_VIEM_KIEM, CONSUMABLE TT_DAN_HUYET_SAT_TRUNG, chìa khóa rương HexoCrates tt_bicanh_so_cap, pet_16, pet_19, skin_kiem_han_suong, skin_vip_ho_linh).
- MMOInventory/inventory/default_mmoinventory.yml dùng %vault_eco_balance% để hiển thị số dư Gold trong túi đồ MMO. AxTrade/currencies.yml dùng %vault_eco_balance_fixed% cho giao dịch tiền tệ. zMenu/inventories/pro_inventory.yml dùng %vault_eco_balance%.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TAB (TAB/config.yml, TAB/groups.yml): dùng %player_ping%, %online%, %world%, %player%, %health%, %vault_prefix% cùng hệ thống placeholder TuTienCore (%tutien_realm_name%, %tutien_tab_progress%, %tutien_realm_sort%, %tutien_sb_world_level%, %tutien_sb_bossbar_*, %tutien_sb_koth_*, %tutien_sb_event_*, %tutien_sb_onboard_*, %tutien_sb_return_*) cho danh sách TAB, scoreboard và bossbar.
- zMenu (hơn 294 lần tham chiếu): dùng %player_name%, %server_name%, %server_online%, %vault_eco_balance% trong các menu giao diện như NAPLANDAU.yml, BUNDLE.yml, pro_inventory.yml, mocnap-claim.yml và các file dialog (default-dialog.yml, multi_action-dialog.yml, confirmation-dialog.yml, dialog_list-dialog.yml, server_link-dialog.yml).
- UnlimitedNameTags (UnlimitedNameTags/settings.yml): dùng %progress_bar_{player_health}_m:{player_max_health}_l:10_c:&e...% để vẽ thanh máu trên đầu nhân vật và ghi chú caching %vault_eco_balance%.
- InteractiveChat (InteractiveChat/config.yml): dùng %vault_prefix%, %player_name%, %vault_eco_balance_commas%, %server_time_dd/MM/yyyy HH:mm:ss zzz% trong tooltip và tin nhắn chat.
- LPC (LPC/config.yml): định dạng chat dùng %tutien_realm_name% và %deluxetags_tag% (lưu ý plugin DeluxeTags không có mặt trong thư mục plugins của snapshot).
- MMOInventory, AxTrade, VietHUD, TurtleGiftCode, ItemEdit, MMOItems, MMOCore, FancyHolograms, GrimAC: sử dụng các placeholder tiền tệ Vault (%vault_eco_balance%, %vault_eco_balance_fixed%, %vault_eco_balance_formatted%), tên người chơi và hệ thống placeholder riêng (như VietHUD định nghĩa %viethud_uppage% và hỗ trợ lồng placeholder bên trong).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi cấu trúc YAML và thụt lề trong config.yml (dòng 163-252): khối "string:" nằm ở cấp gốc ngoài mục "expansions:", và bên trong "string:" lại lồng thêm "math:" (dòng 216) và "floodgate:" (dòng 221). Hậu quả là các quy tắc chuyển font small-text (a-z thành chữ nhỏ), cleanup ("_" thành rỗng) không được expansion string đọc vào, còn math và floodgate bị trùng lặp dư thừa. Cần dọn sạch hoặc đưa "replacements.small-text" và "replacements.cleanup" vào đúng "expansions.string.replacements".
- Rủi ro bảo mật nghiêm trọng ở expansion checkitem (dòng 58-60): cả "give_enabled: true" và "remove_enabled: true" đều đang bật. Nếu bất kỳ plugin nào cho phép người chơi tự nhập hoặc parse placeholder trong chat, sách, biển hiệu, tên vật phẩm hay anvils (ví dụ %checkitem_give_...% hoặc %checkitem_remove_...%), kẻ gian có thể lợi dụng để tạo vật phẩm hoặc xóa vật phẩm trái phép. Nên tắt cả hai cờ này về false nếu không bắt buộc dùng trong menu quản trị.
- Thông tin máy chủ chưa được cấu hình chuẩn: "expansions.server.server_name" vẫn để mặc định là "A Minecraft Server" (dòng 42), trong khi các dialog của zMenu có gọi %server_name%. Múi giờ đã đặt đúng "Asia/Ho_Chi_Minh" (dòng 45).
- Thiếu dữ liệu kiểm tra 13 expansion .jar: snapshot bỏ qua 13 tệp .jar trong plugins/PlaceholderAPI (chỉ còn config.yml), nên không xác minh được phiên bản cụ thể của từng expansion JAR và không biết liệu các expansion cũ như DeluxeTags (%deluxetags_tag% trong LPC/config.yml) đã được gỡ bỏ sạch hay chưa. Cần kiểm tra trực tiếp thư mục plugins/PlaceholderAPI/expansions trên server thật bằng lệnh /papi list.
- Hiệu năng replacer trên Purpur 1.21.11: "use_adventure_provided_replacer" đang để false (dòng 21), "cloud_enabled: true" và "check_updates: true". Cần theo dõi qua spark xem việc parse placeholder lồng nhau (ví dụ %progress_bar_{player_health}_...% trong UnlimitedNameTags hoặc các placeholder TuTienCore cập nhật liên tục trong TAB) có gây chiếm dụng main thread hay không, và cân nhắc tắt cloud_enabled trên server production nếu không thường xuyên tải expansion mới.
