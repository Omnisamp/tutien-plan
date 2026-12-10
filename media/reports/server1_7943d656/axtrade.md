# Kênh Báo Cáo Plugin: AxTrade (server1_7943d656)

- **Mã kênh (Unit ID)**: `axtrade`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `AxTrade-1.28.2.jar`
- **Nhóm chức năng**: Kinh tế và Giao dịch người chơi
- **Trạng thái**: Đang hoạt động và đã Việt hóa phần lớn giao diện cùng thông báo theo chủ đề Tu Tiên, nhưng danh sách chặn vật phẩm, danh sách chặn thế giới và phần đăng ký tiền tệ vẫn còn giữ cấu hình mẫu mặc định.

## 1. Vai Trò & Tóm Tắt
AxTrade (phiên bản 1.28.2) là plugin giao dịch trực tiếp giữa người chơi với nhau trên server Tu Tiên (Purpur 1.21.11), cho phép trao đổi vật phẩm, tiền tệ Bạc (Vault) và Kinh Nghiệm (Experience) qua giao diện 54 ô có cơ chế xác nhận 2 bước và tổng kết giao dịch.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay server Tu Tiên và MMORPG, AxTrade đóng vai trò là kênh giao dịch trực tiếp an toàn giữa hai người chơi đứng gần nhau (tối đa 10 block) thông qua Shift-chuột phải hoặc lệnh /trade và /giaodich. Người chơi dùng tính năng này để mua bán, trao đổi trang bị, nguyên liệu tu luyện, Bạc (Vault) và điểm Kinh Nghiệm theo cơ chế kiểm tra chéo hai lớp với đếm ngược 5 giây và bảng tổng kết rõ ràng nhằm tránh lừa đảo đổi đồ phút chót.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Quản lý phiên giao dịch: thời gian chờ xác nhận cuối cùng là 5 giây (trade-confirm-seconds: 5), lời mời hết hạn sau 60 giây (trade-request-expire-seconds: 60), khoảng cách tối đa 10 block (trade-max-distance: 10), giữ nguyên số lượng vật phẩm nút xác nhận (static-accept-item-amount: false).
- Chống gian lận và điều kiện an toàn: bật enable-safety: true, bật prevent-adding-items-when-inventory-full: true để chặn thêm đồ khi túi đối phương đầy, tự động hủy giao dịch nếu di chuyển (abort.move: true), tương tác (abort.interact: true) hoặc dùng lệnh (abort.command: true). Chặn người chơi ở chế độ SPECTATOR (disallowed-gamemodes). Cho phép giao dịch cùng địa chỉ IP (disallow-same-ip-trade: false).
- Tổng kết và định dạng số: bật enable-trade-summaries: true để in chi tiết vật phẩm và tiền tệ cộng trừ sau giao dịch, định dạng số mode: 0 với mẫu #,###.## (short: en_US).
- Ngôn ngữ và âm thanh: đặt language: en_US (dùng tệp assets/en_us.yml gồm 1676 dòng ánh xạ tên vật phẩm Minecraft sang tiếng Anh), trong khi tiền tố prefix (Giao Dịch) và toàn bộ thông báo trong lang.yml đã được Việt hóa. Cấu hình âm thanh phản hồi gồm entity.player.levelup (bắt đầu và hoàn tất), block.anvil.destroy (hủy giao dịch), block.anvil.land (từ chối), entity.experience_bottle.throw (gửi lời mời), ui.button.click (xác nhận, đếm ngược, hủy xác nhận).
- Danh sách chặn và trạng thái lưu trữ: blacklisted-worlds hiện chỉ chứa giá trị mẫu example_world. blacklist-items hiện chỉ chứa 2 mục mẫu BARRIER (custom-model-data 100 và 150). Tệp toggled.yml đang rỗng (toggled: []). Thông báo cập nhật update-notifier đang bật (enabled: true, on-join: true).

## 4. Lệnh & Quyền Chính
- Alias lệnh chính trong config.yml: /axtrade, /trade, /giaodich.
- Lệnh người chơi trong lang.yml: /trade <player> (gửi lời mời giao dịch), /trade accept <player> (chấp nhận lời mời), /trade deny <player> (từ chối lời mời), /trade toggle (bật hoặc tắt nhận lời mời giao dịch).
- Lệnh quản trị trong lang.yml: /trade reload (nạp lại cấu hình), /trade force <player> (mở trực tiếp phiên giao dịch với người chơi), /trade preview (xem trước giao diện giao dịch).
- Cơ chế gửi lời mời nhanh: bật shift-click-send-request: true cho phép giữ Shift và chuột phải vào người chơi trong phạm vi 10 block để gửi lời mời.
- Quyền hạn (Permissions): tệp AxTrade-1.28.2.jar không trích xuất được descriptor (báo lỗi unpack requires a buffer of 32 bytes), nên danh sách node permission cụ thể chưa có trong dữ liệu snapshot và cần đối chiếu trực tiếp trong LuckPerms.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Giao diện chính (guis.yml): tên menu là TU TIÊN - Giao Dịch (%player%), kích thước 6 hàng (54 ô). Không có dữ liệu rương thưởng (crates), cửa hàng (shop), quái (mobs) hay thế giới thực tế trong plugin này.
- Khu vực vật phẩm trong menu: own-slots của bản thân gồm 20 ô tại các dải 9-12, 18-21, 27-30, 36-39, 45-48. partner-slots của đối phương gồm 20 ô tại các dải 14-17, 23-26, 32-35, 41-44, 50-53. Vách ngăn decoration-example dùng vật phẩm LIGHT_BLUE_STAINED_GLASS_PANE đặt tại các ô giữa 4, 13, 22, 31, 40, 49.
- Nút chức năng của bản thân (own): ô 0 (confirm-item) dùng RED_CONCRETE tên [Giao Dịch] [Xác Nhận] khi chưa chốt và đổi sang LIME_CONCRETE tên [Giao Dịch] [Hủy Xác Nhận] khi đã chốt. Ô 2 (currency1, Vault) dùng GOLD_NUGGET tên [Giao Dịch] [Bạc]. Ô 3 (currency2, Experience) dùng EXPERIENCE_BOTTLE tên [Giao Dịch] [Kinh Nghiệm]. Khi nhấn vào ô tiền tệ sẽ mở giao diện bảng hiệu (currency-editor-sign) yêu cầu nhập số lượng ở dòng đầu.
- Nút hiển thị đối phương (partner): ô 8 (confirm-item) dùng RED_CONCRETE tên [Đối Phương] [Chưa Xác Nhận] và LIME_CONCRETE tên [Đối Phương] [Đã Xác Nhận]. Ô 6 (currency1, Vault) dùng GOLD_NUGGET tên [Đối Phương] [Bạc]. Ô 5 (currency2, Experience) dùng EXPERIENCE_BOTTLE tên [Đối Phương] [Kinh Nghiệm].
- Vật phẩm bị chặn (blacklist-items trong config.yml): 2 mục mẫu là BARRIER với custom-model-data 100 (tên *Some custom item*) và BARRIER với custom-model-data 150 (tên *Another custom item*). Thế giới bị chặn (blacklisted-worlds): example_world.

## 6. Liên Kết Hệ Sinh Thái Plugin
- AxAPI: plugin thư viện lõi đi kèm trên server để vận hành AxTrade.
- Vault (kết hợp Essentials trên server): được gắn trực tiếp vào mục currency1 trong guis.yml với tên hiển thị là Bạc, cho phép người chơi đưa tiền vào giao dịch.
- Experience (kinh nghiệm gốc của Minecraft): được gắn trực tiếp vào mục currency2 trong guis.yml với tên hiển thị là Kinh Nghiệm, thuế tax: 0 và mức tối thiểu required: 0.
- PlayerPoints: có cài đặt trên server và đang bật register: true trong currencies.yml (tên points), nhưng chưa được gán vào ô tiền tệ nào trong guis.yml nên hiện tại người chơi không thể giao dịch điểm PlayerPoints qua giao diện.
- Các hook tiền tệ khác trong currencies.yml (RoyaleEconomy, CoinsEngine, ExcellentEconomy, UltraEconomy, KingdomsX, RivalHarvesterHoes, SuperMobCoins, TheOnly-MobCoins, TokenManager, AxQuestBoard, AxHoes, RedisEconomy, BeastTokens, EcoBits, RivalCredits): đều đang để register: true theo mặc định dù các plugin này không có trong thư mục plugins của server. Mục placeholder-currencies (Example-Currency dùng %vault_eco_balance_fixed% và lệnh eco give, eco take) đang tắt (register: false).
- Hệ sinh thái Tu Tiên và RPG (MMOItems, TuTienCore, Nexo, ItemEdit, LeDatTheForge, LeDatMMOUpgrade, floodgate): AxTrade xử lý trao đổi vật phẩm trực tiếp qua rương ảo, nên mọi trang bị, nguyên liệu hay vật phẩm tùy chỉnh không bị plugin gốc khóa giao dịch và không nằm trong blacklist-items đều có thể trao đổi tự do.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Danh sách chặn vật phẩm (blacklist-items) vẫn là cấu hình mẫu mặc định (2 khối BARRIER custom-model-data 100 và 150): trên server MMORPG có MMOItems, TuTienCore, Nexo, LeDatQuests, nếu có vật phẩm khóa tài khoản (soulbound), vật phẩm nhiệm vụ hoặc vật phẩm giao diện bị rớt ra ngoài thì người chơi vẫn có thể đưa vào giao dịch nếu không bổ sung quy tắc chặn cụ thể.
- Danh sách chặn thế giới (blacklisted-worlds) chỉ có example_world: các thế giới thực tế như khu vực đấu trường, phó bản hoặc thế giới sự kiện cần cấm giao dịch hiện chưa được đưa vào danh sách chặn.
- Cho phép giao dịch cùng IP (disallow-same-ip-trade: false): có thể phát sinh rủi ro người chơi dùng nhiều tài khoản phụ trên cùng một máy để farm tài nguyên, kinh nghiệm hoặc bạc rồi chuyển dồn về tài khoản chính. Cần cân nhắc bật lại hoặc giám sát log nếu server giới hạn tài khoản phụ.
- Lệch cấu hình giữa currencies.yml và guis.yml đối với PlayerPoints: PlayerPoints có cài đặt trên server và bật register: true trong currencies.yml, nhưng chưa có ô hiển thị trong guis.yml nên không giao dịch được. Đồng thời 15 loại tiền tệ khác không có trên server vẫn đang bật register: true gây dư thừa khi plugin khởi tạo hook.
- Không đồng nhất ngôn ngữ ở dòng tổng kết vật phẩm: language: en_US sử dụng tệp assets/en_us.yml khiến tên vật phẩm vanilla trong thông báo tổng kết (%item%) hiển thị bằng tiếng Anh (như Acacia Button, Ancient Debris) xen lẫn với giao diện tiếng Việt. Ngoài ra, phần summary trong lang.yml dùng mã màu hex kiểu cũ (&#00FF00&l+) khác với định dạng MiniMessage ở phần còn lại của lang.yml, cần kiểm tra thực tế trong game để bảo đảm không bị hiển thị lỗi mã màu.
- Thiếu vật phẩm trang trí ở hai ô trên cùng (slot 1 và slot 7) trong guis.yml và cần kiểm tra khả năng tương thích của màn hình nhập số bằng bảng hiệu (Sign GUI) đối với người chơi Bedrock kết nối qua Floodgate.
- Thiếu dữ liệu plugin.yml từ AxTrade-1.28.2.jar do lỗi đọc tệp nén trong quá trình quét snapshot, cần kiểm tra trực tiếp phân quyền axtrade trong LuckPerms để chắc chắn thành viên thường không có quyền admin như /trade force hoặc /trade preview.
