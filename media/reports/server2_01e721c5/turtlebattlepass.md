# Kênh Báo Cáo Plugin: TurtleBattlePass (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtlebattlepass`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleBattlePass-1.1.0.jar`
- **Nhóm chức năng**: Hệ thống Battle Pass và Tiến trình Leo Tháp
- **Trạng thái**: Đang hoạt động với hồ sơ tower (Pass Leo Tháp 30 mốc, tính điểm qua hoạt động leo tháp RozenDungeon, giao diện native RozenMenu/TurtleCore). Vẫn còn tồn đọng nhiều file cấu hình mẫu và tên định danh cũ của cụm prison.

## 1. Vai Trò & Tóm Tắt
TurtleBattlePass (phiên bản 1.1.0, JAR 2.135.785 byte, 17 file YAML) là plugin hệ thống Battle Pass theo mùa thuộc bộ plugin Turtle. Trên server server2_01e721c5 (TuTien Skyblock Purpur 1.21.11), plugin đang chạy hồ sơ tower (MÙA LEO THÁP), đóng vai trò hệ thống tiến trình riêng cho hoạt động leo tháp RozenDungeon (template thap) với 30 mốc thưởng Free/Premium, sử dụng giao diện native của TurtleCore + RozenMenu và trả thưởng hoàn toàn bằng vật phẩm MMOItems.

## 2. Dùng Cho Việc Gì Trong Gameplay
Tạo hệ thống Battle Pass theo mùa chuyên biệt cho hoạt động Leo Tháp (Trấn Yêu Tháp) trong server TuTien Skyblock. Người chơi tham gia phụ bản tháp của RozenDungeon, tiêu diệt quái và boss trong tháp để tích lũy điểm (10 điểm/quái) mở khóa 30 mốc thưởng. Hệ thống này vừa cung cấp tài nguyên tiến trình Tu Tiên quan trọng (đan hồi thể lực, đan bảo hộ đột phá, nguyên liệu luyện khí, mảnh chìa khóa rương tháp, đan tăng công và sinh lực vĩnh viễn, trang bị Phi Kiếm Xích Diệm ở mốc 30), vừa là kênh tiêu thụ Cổ Thạch (POINTS) thông qua mở khóa nhanh Premium giá 300 Cổ Thạch, mua vượt tối đa 10 mốc (10 Cổ Thạch/mốc), và tích hợp trong gói quà Leo Tháp 4.000 của shop donate.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình chung (config.yml): đang chạy hồ sơ profile: tower, server-id: prison, mùa giải season: season-1, season-start và season-end đang để trống, autosave-seconds: 30, allowed-worlds: [] (cho phép mọi thế giới), vanilla-events: true, turtlecore-mining: false. Cấu hình gốc đặt currency: CREDITS (gold: 1000, diamond: 1000, multiplier-base: 100, multiplier-step: 100, multiplier step 0.1 tối đa cấp 20) nhưng được hồ sơ tower ghi đè khi hoạt động.
- Hồ sơ đang kích hoạt tower (passes/tower.yml): chế độ pass-mode: free-premium, activity-mode: rozendungeon-tower áp dụng cho template dungeon thap, gồm 30 mốc thưởng (tiers: 30). Ngưỡng EXP mỗi mốc tính theo base: 1000 và increment: 1000 (mốc 1 cần 1.000 điểm, tăng thêm 1.000 điểm mỗi mốc). Nguồn cộng điểm duy nhất là TOWER_KILL: 10 (10 điểm mỗi quái thường hoặc boss hạ trong lượt leo tháp, tính cho người hạ quái).
- Tùy chọn của hồ sơ tower: tắt thử thách (challenges-enabled: false, dù có khai báo sẵn 1 thử thách mẫu id tower-kills với target: 100, hours: 24, tier-percent: 5, filter: THAP), tắt vòng lặp vô hạn (infinite-enabled: false, infinite-xp: 100000), tắt hệ số EXP (multiplier.max-level: 0). Cho phép mua vượt mốc (skip.enabled: true, giới hạn levels: 10, giá price-per-tier: 10 POINTS/mốc). Giá nâng cấp Premium là 300 POINTS (Cổ Thạch).
- Di trú dữ liệu cũ (legacy-tower-migration.yml): enabled: true, server-id: prison, season: season-1, giữ phạm vi lưu trữ MAIN trong Core SQLite (source: tiers 27, base 5000, increment 500).
- Giao diện và thông báo: menus/tower-ui.yml đặt renderer: native (render UI resource-pack phong cách Minecraft Dungeons qua TurtleCore và RozenMenu, tiêu đề MÙA LEO THÁP, định nghĩa đơn vị POINTS là Cổ Thạch với GOLD_NUGGET và glyph cothach_icon, hỗ trợ ui.preview 2-32 frames). menus/tower-pass.yml cấu hình giao diện chest dự phòng bằng tiếng Việt. messages.yml đã Việt hóa đầy đủ bằng MiniMessage/Hex.
- Các hồ sơ và menu mẫu chưa kích hoạt: trong passes/ còn 6 file mẫu (dungeons.yml 63 mốc, factory.yml 54 mốc, gens.yml 54 mốc, skyblock.yml 54 mốc, survival.yml 20 mốc, prison.yml 27 mốc từ EnchantedMC Prison Map #6). Trong menus/ còn pass.yml, challenges.yml (tiêu đề PRISON) và prison-pass.yml, prison-challenges.yml (tiếng Anh).

## 4. Lệnh & Quyền Chính
- /pass: lệnh người chơi mở giao diện Battle Pass để xem tiến độ và nhận thưởng (được ghi nhận trong messages.yml ở thông báo tier-up).
- /bpa reload: lệnh quản trị dùng để nạp lại phần thưởng và giao diện mà không reset điểm hoặc quà đã nhận (được ghi chú trong menus/tower-ui.yml).
- Metadata JAR (TurtleBattlePass-1.1.0.jar): jar_descriptor gặp lỗi giải nén "unpack requires a buffer of 32 bytes" nên chưa trích xuất được danh sách commands, permissions, depend và softdepend gốc bên trong plugin.yml/paper-plugin.yml. Trong LuckPerms và CommandHider của server không thấy node quyền riêng của TurtleBattlePass (chỉ thấy quyền shopxu.limited.thap.4000 của gói donate chứa BattlePass gift).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Phần thưởng 30 mốc trong passes/tower.yml (nhánh Free và Premium từ mốc 1 đến mốc 29 có danh sách vật phẩm giống nhau, chỉ khác ở trang bị Phi Kiếm tại mốc 30):
- - Mốc 1: 2x DOT_PHA_DAN (MATERIAL - Đột Phá Đan).
- - Mốc 2, 4, 6, 8: mỗi mốc 1x HOI_NGUYEN_DAN_10P (DAN_DUOC_CONSUMABLE - Hồi Nguyên Đan 10 phút, hồi thể lực).
- - Mốc 3: 3x DOT_PHA_DAN (MATERIAL - Đột Phá Đan).
- - Mốc 5: 4x TRUNG_LUYEN_TINH (MATERIAL - Trung Phẩm Khí Tinh) và 1x BAO_HO_LOI_DAN_1H (DAN_DUOC_CONSUMABLE - Bảo Hộ Lôi Đan 1 giờ, bảo hộ đột phá).
- - Mốc 7: 6x TRUNG_LUYEN_TINH (MATERIAL - Trung Phẩm Khí Tinh).
- - Mốc 9: 8x TINH_THACH (MATERIAL - Tinh Thạch).
- - Mốc 10: 10x TINH_THACH (MATERIAL - Tinh Thạch) và 1x HOI_NGUYEN_DAN_1H (DAN_DUOC_CONSUMABLE - Hồi Nguyên Đan 1 giờ).
- - Mốc 11: 3x THUONG_LUYEN_TINH (MATERIAL - Thượng Phẩm Khí Tinh).
- - Mốc 12, 14: mỗi mốc 1x HOI_NGUYEN_DAN_30P (DAN_DUOC_CONSUMABLE - Hồi Nguyên Đan 30 phút).
- - Mốc 13: 4x THUONG_LUYEN_TINH (MATERIAL - Thượng Phẩm Khí Tinh).
- - Mốc 15: 2x TINH_LUYEN_DAN (MATERIAL - Tinh Luyện Đan) và 1x BAO_HO_LOI_DAN_3H (DAN_DUOC_CONSUMABLE - Bảo Hộ Lôi Đan 3 giờ).
- - Mốc 16, 18, 22, 24, 26, 28: mỗi mốc 2x HOI_NGUYEN_DAN_30P (DAN_DUOC_CONSUMABLE - Hồi Nguyên Đan 30 phút).
- - Mốc 17: 1x MANH_THAP_THANH_LONG (MATERIAL - Mảnh Thanh Long, mảnh ghép chìa khóa rương tháp).
- - Mốc 19: 1x MANH_THAP_BACH_HO (MATERIAL - Mảnh Bạch Hổ, mảnh ghép chìa khóa rương tháp).
- - Mốc 20: 3x TINH_LUYEN_DAN (MATERIAL - Tinh Luyện Đan) và 1x HOI_NGUYEN_DAN_3H (DAN_DUOC_CONSUMABLE - Hồi Nguyên Đan 3 giờ).
- - Mốc 21: 1x MANH_THAP_CHU_TUOC (MATERIAL - Mảnh Chu Tước, mảnh ghép chìa khóa rương tháp).
- - Mốc 23: 1x MANH_THAP_HUYEN_VU (MATERIAL - Mảnh Huyền Vũ, mảnh ghép chìa khóa rương tháp).
- - Mốc 25: 2 mục riêng lẻ đều là 1x TRAN_THAP_CONG_DAN (DAN_DUOC_CONSUMABLE - Trấn Tháp Công Đan, +12 Tấn công vĩnh viễn mỗi viên).
- - Mốc 27, 29: mỗi mốc 1x TRAN_THAP_THE_DAN_CAO (DAN_DUOC_CONSUMABLE - Trấn Tháp Thể Đan - Cao cấp, +80 Sinh lực tối đa vĩnh viễn).
- - Mốc 30 (Free): 1x TRAN_THAP_CONG_DAN (+12 Tấn công vĩnh viễn), 2 mục 1x TRAN_THAP_THE_DAN_CAO (+80 Sinh lực tối đa vĩnh viễn/viên), 2 mục 1x TRAN_THAP_THE_DAN (+40 Sinh lực tối đa vĩnh viễn/viên), và 1x XICH_DIEM_KIEM_BAY (FLY_SWORD - Phi Kiếm Xích Diệm - Ngự Không, phẩm chất THANPHAM, sát thương vũ khí 20.0, tỷ lệ chí mạng 3.0%, sát thương chí mạng 15.0%, máu tối đa +5.0%, bản bay không có chiêu đánh hay Hỏa ấn).
- - Mốc 30 (Premium): giữ nguyên các viên đan như nhánh Free và thay bằng 1x XICH_DIEM_KIEM (FLY_SWORD - Phi Kiếm Xích Diệm, phẩm chất THANPHAM, sát thương vũ khí 25.0, tỷ lệ chí mạng 8.0%, sát thương chí mạng 25.0%, máu tối đa +5.0%, có chiêu Bạt Kiếm Xích Diệm xuất kiếm khí và Hỏa ấn +20% sát thương cận chiến vào quái tối đa +10.000, hồi chiêu 2 giây, đeo ở ô Phi Kiếm trong /trangbi).
- Menu và giao diện: menus/tower-ui.yml (native renderer MÙA LEO THÁP), menus/tower-pass.yml (chest dự phòng Pass Tháp với IRON_SWORD hướng dẫn, PLAYER_HEAD hồ sơ, CHEST/ENDER_CHEST/LIME_DYE/CLOCK/BARRIER cho trạng thái mốc), menus/tower-challenges.yml (Thử thách leo tháp). Các menu chưa dùng đến: menus/pass.yml, menus/challenges.yml, menus/prison-pass.yml, menus/prison-challenges.yml.
- Phụ bản và Shop liên quan: template thap (RozenDungeon/dungeons/thap.yml, boss RD_Tower_Boss, 15 loại thẻ bài buff/debuff); gói bundle_4000 trong TuTienDonateShop/config.yml và DeluxeMenus/gui_menus/shopxu.yml (tặng kèm Gift BattlePass Premium 300 Cổ Thạch). Phần thưởng mẫu trong các file pass không hoạt động: EMERALD, DIAMOND (dungeons/factory/gens/skyblock/survival) và rusty_key, normal_key (prison.yml).

## 6. Liên Kết Hệ Sinh Thái Plugin
- RozenDungeon: tích hợp chặt qua activity-mode: rozendungeon-tower và rozendungeon.templates: [thap] (dungeons/thap.yml, tháp ảo vô hạn wave với boss RD_Tower_Boss và hệ thống chọn thẻ bài). Chỉ quái bị hạ trong tháp mới cộng 10 điểm TOWER_KILL.
- TurtleCore và RozenMenu: phối hợp render giao diện native cho Pass Leo Tháp (menus/tower-ui.yml) và lưu trữ backup/biên nhận trong Core SQLite (theo ghi chú legacy-tower-migration.yml).
- MMOItems: toàn bộ phần thưởng trong passes/tower.yml đều sử dụng type: mmoitems thuộc 3 loại item-type là MATERIAL, DAN_DUOC_CONSUMABLE và FLY_SWORD.
- TuTienDonateShop và DeluxeMenus (shopxu.yml): gói bundle_4000 (Leo Tháp 4.000, giá 4.000 Cổ Thạch, giới hạn 1 lần/tài khoản qua quyền shopxu.limited.thap.4000) có phần thưởng type: battlepass-gift, id: tower tương đương Gift BattlePass Premium trị giá 300 Cổ Thạch.
- LeDatFunnel và AxKoth: LeDatFunnel/config.yml bật cờ theo dõi ledat-battlepass: true; AxKoth/config.yml có khai báo mục cấu hình BattlePass.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu mô tả reward-appearance ở các mốc 25, 29, 30 trong passes/tower.yml: mục reward-appearance đang để rỗng (25: {}, 29: {}, 30: {}) đúng ngay các mốc quan trọng nhất chứa Trấn Tháp Công Đan, Trấn Tháp Thể Đan Cao cấp và hai cây Phi Kiếm Xích Diệm. Ngoài ra, dòng mô tả mốc 5 và mốc 15 trong reward-appearance bị thiếu dấu ngoặc vuông đóng ở tên Bảo Hộ Lôi Đan. Nếu UI native hoặc chest lấy text từ reward-appearance thì người chơi có thể không xem trước được chi tiết quà ở 3 mốc cuối.
- Trùng lặp gần như toàn bộ phần thưởng giữa nhánh Free và Premium trong passes/tower.yml: từ mốc 1 đến mốc 29, danh sách quà Free và Premium giống hệt nhau; mốc 30 cũng trùng toàn bộ đan dược, chỉ khác duy nhất XICH_DIEM_KIEM_BAY (Free) và XICH_DIEM_KIEM (Premium). Như vậy người mua Premium giá 300 Cổ Thạch sẽ nhận gấp đôi quà Free cộng thêm bản kiếm chiến đấu, trong khi menus/tower-pass.yml vẫn ghi dòng mô tả cũ là "30 mốc thưởng miễn phí". Cần xác minh xem đây là chủ ý thiết kế hay lỗi sao chép nhanh khi cấu hình.
- Tách lặp item giống nhau ở mốc 25 và mốc 30 trong passes/tower.yml: mốc 25 khai báo 2 block riêng cùng là TRAN_THAP_CONG_DAN amount: 1 thay vì amount: 2; mốc 30 lặp lại tương tự với TRAN_THAP_THE_DAN_CAO và TRAN_THAP_THE_DAN. Cần rà soát xem plugin yêu cầu tách dòng để né giới hạn stack hay chỉ là cấu hình dư thừa.
- Thông số mùa giải và định danh cũ chưa dọn dẹp: config.yml để trống season-start và season-end nên mùa season-1 không có mốc thời gian tự động kết thúc; server-id trong config.yml và legacy-tower-migration.yml vẫn để là prison (dễ xung đột hoặc nhầm lẫn nếu dùng chung SQLite với cụm khác); allowed-worlds: [] để trống. Thư mục plugins/TurtleBattlePass vẫn chứa 6 file pass mẫu và 4 file menu PRISON/EnchantedMC cũ (trong đó prison-pass.yml và prison-challenges.yml còn chuỗi tiếng Anh và ký tự định dạng cũ).
- Hạn chế audit JAR metadata: jar_descriptor của TurtleBattlePass-1.1.0.jar báo lỗi "unpack requires a buffer of 32 bytes" nên không đọc được plugin.yml/paper-plugin.yml, không xác minh được đủ bộ lệnh, permission nodes và dependency khai báo trong JAR. Cần giải nén trực tiếp bằng công cụ zip/jar nếu cần kiểm tra kỹ mã nguồn và quyền hạn.
