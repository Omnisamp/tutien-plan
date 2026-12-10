# Kênh Báo Cáo Plugin: TuTienPetPass (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutienpetpass`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TuTienPetPass-1.0.0.jar`
- **Nhóm chức năng**: Plugin hệ thống Linh Thú Tiện Ích Leo Tháp và Vòng Quay Gacha (Custom Pet Gamepass)
- **Trạng thái**: Đang hoạt động trên server với 1 file config.yml thực tế và tích hợp sâu với RozenDungeon, TurtlePet, MMOItems, DeluxeMenus; tuy nhiên đang tồn tại sai lệch cấu hình chi phí quay, yêu cầu chìa khóa, tọa độ rương và lỗi đọc JAR descriptor.

## 1. Vai Trò & Tóm Tắt
TuTienPetPass (TuTienPetPass-1.0.0.jar) là plugin nội bộ giúp chuyển hóa các quyền lợi tiện ích Gamepass Leo Tháp thành hệ thống Linh Thú có thể quay gacha tại Linh Thú Đài (world Dungeon) và dung hợp nâng bậc (C, B, A, S), đồng bộ chặt chẽ với RozenDungeon, TurtlePet và MMOItems.

## 2. Dùng Cho Việc Gì Trong Gameplay
TuTienPetPass là plugin quản lý hệ thống Gamepass dạng Linh Thú (Pet Pass) phục vụ chế độ Leo Tháp (/leothap) trên server TuTien Skyblock. Thay vì bán gói tiện ích VIP vĩnh viễn trong shop xu như trước đây, server chuyển toàn bộ các tiện ích Leo Tháp (tự đánh, tua nhanh qua đợt, tự chọn thẻ, sổ thẻ, túi thưởng) thành nội tại gắn trên 5 dòng linh thú thuộc 4 phẩm chất C, B, A, S. Người chơi săn boss Bí Cảnh 6 ở thế giới Dungeon hoặc dùng Cổ Thạch (token) để quay Linh Thú Đài, thu thập và dung hợp linh thú để nâng chỉ số PvE, máu tối đa cũng như kích hoạt các tiện ích hỗ trợ leo tháp khi trang bị pet.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Rương quay Linh Thú Đài (crate & physical-chest): Đặt tại thế giới Dungeon, tọa độ x: 6003.5, y: 64.0, z: 6002.5. Cấu hình hiện tại: cost: 50, require-key: false, key-id: CHIA_LINH_THU_DAI, physical-chest.cost-mode: token-only.
- Hệ thống 5 dòng Linh Thú Tiện Ích Leo Tháp (tổng 20 biến thể theo 4 bậc C, B, A, S): Mỗi dòng có trọng số quay gacha cố định theo bậc: bậc C trọng số 75 (15% mỗi con, tổng 75% toàn rương), bậc B trọng số 20 (4% mỗi con, tổng 20%), bậc A trọng số 4 (0.8% mỗi con, tổng 4%), bậc S trọng số 1 (0.2% mỗi con, tổng 1%). Tổng trọng số cả 20 con là 500, xác suất rơi giữa 5 dòng thú là đều nhau (mỗi dòng 20%).
- Chiến Khởi Hổ (feature: auto-combat): Mở khóa nội tại Tự đánh quái trong Leo Tháp (/leothap) khi trang bị pet tại /pet. Gồm 4 bậc: GP_CHIEN_KHOI_HO_C, GP_CHIEN_KHOI_HO_B, GP_CHIEN_KHOI_HO_A, GP_CHIEN_KHOI_HO_S.
- Thời Luân Quy (feature: fast-forward): Mở khóa nội tại Qua đợt nhanh / Tua nhanh giữa các đợt trong Leo Tháp (cần cả đội cùng bật, vẫn phải hạ đủ quái), gồm 4 bậc: GP_THOI_LUAN_QUY_C, GP_THOI_LUAN_QUY_B, GP_THOI_LUAN_QUY_A, GP_THOI_LUAN_QUY_S.
- Thiên Cơ Hồ (feature: auto-cards): Mở khóa nội tại Tự động chọn thẻ nâng cấp trong Leo Tháp, gồm 4 bậc: GP_THIEN_CO_HO_C, GP_THIEN_CO_HO_B, GP_THIEN_CO_HO_A, GP_THIEN_CO_HO_S.
- Vạn Quyển Hạc (feature: notebook): Mở khóa Sổ thẻ Leo Tháp qua /leothap vip (Tiện ích - Sổ thẻ) để xem bộ sưu tập và đặt bộ ưu tiên chọn thẻ, gồm 4 bậc: GP_VAN_QUYEN_HAC_C, GP_VAN_QUYEN_HAC_B, GP_VAN_QUYEN_HAC_A, GP_VAN_QUYEN_HAC_S.
- Tụ Bảo Thỏ (feature: bag): Mở khóa Túi thưởng Leo Tháp qua /leothap vip (Tiện ích - Túi thưởng) để nhận các rương đã lưu bằng chìa tháp (/thapkey), gồm 4 bậc: GP_TU_BAO_THO_C, GP_TU_BAO_THO_B, GP_TU_BAO_THO_A, GP_TU_BAO_THO_S.
- Cơ chế dung hợp nâng bậc (next): Mỗi dòng linh thú cho phép dung hợp 2 pet cùng loại, cùng bậc (phải tháo khỏi trang bị, giữ nguyên cấp và EXP của pet chính) để tiến hóa từ C lên B, B lên A, A lên S (bậc S có next: '' là bậc tối đa).

## 4. Lệnh & Quyền Chính
- /petpass: Lệnh chính mở giao diện TuTienPetPass (được gọi từ DeluxeMenus shopxu_leothap.yml, shopxu_muarieng.yml và các menu xác nhận khi bấm vào biểu tượng Linh Thú Đài - Bí Cảnh 6).
- /petpass key <nguoi_choi> <so_luong>: Lệnh trao chìa khóa quay Linh Thú Đài, được gọi trong loot boss Bí Cảnh 6 của RozenDungeon (petpass key {killer} 1).
- /petpass noitai: Bật hoặc tắt nội tại tiện ích của linh thú đang trang bị (ghi trong lore MMOItems của Chiến Khởi Hổ, Thời Luân Quy, Thiên Cơ Hồ).
- /petpass dunghop: Mở giao diện dung hợp 2 linh thú cùng loại, cùng bậc để nâng cấp lên bậc tiếp theo (C lên B, B lên A, A lên S).
- Quyền hạn (Permissions): Chưa xác minh được danh sách permission node trong JAR do lỗi giải nén descriptor (error: unpack requires a buffer of 32 bytes) và không có node petpass nào được khai báo trong LuckPerms hoặc CommandHider của snapshot.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Thế giới và vị trí rương: World Dungeon, tọa độ x: 6003.5, y: 64.0, z: 6002.5 (trong TuTienPetPass/config.yml). So sánh với ExcellentCrates/head-crates.yml mục linh_thu_dai đặt tại Dungeon (5918.21, 60.0, 6005.12) và boss Bí Cảnh 6 BiCanh6_LoiDinhThanhLong spawn tại Dungeon (5950.95, 61.0, 6001.95).
- Vật phẩm chìa khóa: CHIA_LINH_THU_DAI (Tên hiển thị: Chìa Linh Thú Đài, loại MATERIAL trong MMOItems, vật phẩm TRIPWIRE_HOOK, tier THUONGPHAM). Nguồn rơi: 50.0% từ boss BiCanh6_LoiDinhThanhLong trong RozenDungeon/dungeons/bicanh6.yml. Lore ghi mỗi lượt quay cần 1 chìa và 100 Cổ Thạch.
- Dòng 1 - Chiến Khởi Hổ (Tự đánh Leo Tháp, feature: auto-combat): GP_CHIEN_KHOI_HO_C (weight 75, 15%, 24.0 PvE dmg, 500 HP), GP_CHIEN_KHOI_HO_B (weight 20, 4%, 48.0 PvE dmg, 1000 HP), GP_CHIEN_KHOI_HO_A (weight 4, 0.8%, 96.0 PvE dmg, 2000 HP), GP_CHIEN_KHOI_HO_S (weight 1, 0.2%, 192.0 PvE dmg, 4000 HP).
- Dòng 2 - Thời Luân Quy (Qua đợt nhanh, feature: fast-forward): GP_THOI_LUAN_QUY_C (weight 75, 15%, 20.0 PvE dmg, 425 HP), GP_THOI_LUAN_QUY_B (weight 20, 4%, 40.0 PvE dmg, 850 HP), GP_THOI_LUAN_QUY_A (weight 4, 0.8%, 80.0 PvE dmg, 1700 HP), GP_THOI_LUAN_QUY_S (weight 1, 0.2%, 160.0 PvE dmg, 3400 HP).
- Dòng 3 - Thiên Cơ Hồ (Tự chọn thẻ, feature: auto-cards): GP_THIEN_CO_HO_C (weight 75, 15%), GP_THIEN_CO_HO_B (weight 20, 4%), GP_THIEN_CO_HO_A (weight 4, 0.8%), GP_THIEN_CO_HO_S (weight 1, 0.2%).
- Dòng 4 - Vạn Quyển Hạc (Sổ thẻ Leo Tháp, feature: notebook): GP_VAN_QUYEN_HAC_C (weight 75, 15%, 14.0 PvE dmg, 300 HP), GP_VAN_QUYEN_HAC_B (weight 20, 4%, 28.0 PvE dmg, 600 HP), GP_VAN_QUYEN_HAC_A (weight 4, 0.8%, 56.0 PvE dmg, 1200 HP), GP_VAN_QUYEN_HAC_S (weight 1, 0.2%, 112.0 PvE dmg, 2400 HP).
- Dòng 5 - Tụ Bảo Thỏ (Túi thưởng Leo Tháp, feature: bag): GP_TU_BAO_THO_C (weight 75, 15%, 12.0 PvE dmg, 250 HP), GP_TU_BAO_THO_B (weight 20, 4%, 24.0 PvE dmg, 500 HP), GP_TU_BAO_THO_A (weight 4, 0.8%, 48.0 PvE dmg, 1000 HP), GP_TU_BAO_THO_S (weight 1, 0.2%, 96.0 PvE dmg, 2000 HP).
- Menu liên quan: DeluxeMenus chuyển hướng từ shopxu_leothap.yml, shopxu_muarieng.yml và 6 menu shopxu_leothap_confirm_*.yml sang lệnh /petpass. Giao diện tiện ích tháp nằm tại RozenDungeon/menus/tower-utilities.yml (/leothap vip).

## 6. Liên Kết Hệ Sinh Thái Plugin
- RozenDungeon: Boss Bí Cảnh 6 (BiCanh6_LoiDinhThanhLong tại Dungeon, cần 500 quái để triệu hồi) có entry loot chia_linh_thu_dai với tỷ lệ 50.0% chạy lệnh petpass key {killer} 1. Ngoài ra, 5 feature trong TuTienPetPass/config.yml ánh xạ trực tiếp sang 5 tiện ích VIP của chế độ Leo Tháp trong RozenDungeon/tower-vip.yml và RozenDungeon/menus/tower-utilities.yml (auto-combat, auto-cards, fast-forward, notebook, bag). Tính năng cosmetics (Tinh Hoa Tước) đã ngừng mở và bị loại khỏi TuTienPetPass/config.yml.
- TurtlePet: Định nghĩa danh mục 20 linh thú gp_* trong plugins/TurtlePet/config.yml (từ dòng 468 đến 631), liên kết trực tiếp tới mmoitems-id tương ứng (GP_*) cùng tên hiển thị, skull-texture và passive-lore để người chơi trang bị trong /pet.
- MMOItems: Định nghĩa vật phẩm chìa khóa CHIA_LINH_THU_DAI (TRIPWIRE_HOOK) trong plugins/MMOItems/item/material.yml và toàn bộ 20 vật phẩm linh thú GP_* (PLAYER_HEAD) trong plugins/MMOItems/item/pet_skin.yml với chỉ số PvE Damage và Max Health tăng gấp đôi qua mỗi bậc C, B, A, S.
- DeluxeMenus: Các menu shop xu Leo Tháp cũ (shopxu_leothap.yml, shopxu_muarieng.yml, shopxu_leothap_confirm_bag.yml, notebook, cosmetics, fast_forward, auto_cards, auto_combat) đều đã chuyển thành thông báo Gamepass đã chuyển sang Linh Thú và gán lệnh [player] petpass để điều hướng người chơi.
- ExcellentCrates: Có định nghĩa head-crate linh_thu_dai trong plugins/ExcellentCrates/head-crates.yml tại world Dungeon (tọa độ x: 5918.21, y: 60.0, z: 6005.12), hoạt động song song hoặc chồng lấn vị trí với rương trong TuTienPetPass.
- PlayerPoints: Server sử dụng đơn vị Cổ Thạch qua PlayerPoints, được nhắc trong lore của CHIA_LINH_THU_DAI và phù hợp với cấu hình cost-mode: token-only.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Sai lệch nghiêm trọng giữa config.yml và mô tả game về điều kiện quay rương: TuTienPetPass/config.yml đang đặt crate.cost: 50, crate.require-key: false và physical-chest.cost-mode: token-only. Trong khi đó, lore vật phẩm CHIA_LINH_THU_DAI trong MMOItems ghi cần 1 chìa và 100 Cổ Thạch mỗi lượt, và boss Bí Cảnh 6 vẫn trao chìa qua lệnh petpass key {killer} 1 (50%). Việc tắt require-key và đặt token-only làm chìa khóa Bí Cảnh 6 mất giá trị hoặc không dùng được, đồng thời mức phí thực tế (50) không khớp lore (100).
- Lệch tọa độ rương giữa hai plugin: TuTienPetPass/config.yml đặt crate tại Dungeon (6003.5, 64.0, 6002.5), nhưng ExcellentCrates/head-crates.yml lại đặt linh_thu_dai tại Dungeon (5918.21, 60.0, 6005.12), cách nhau hơn 85 block. Cần kiểm tra xem người chơi đang tương tác với rương nào tại khu vào Bí Cảnh 6 để tránh kích hoạt nhầm hoặc vô hiệu hóa rương.
- Thiếu các tùy chọn cấu hình nâng cao trong config.yml: File config.yml chỉ chứa phần crate, pets và 1 dòng physical-chest.cost-mode; không có file messages.yml, menus.yml hay cấu hình tỷ lệ thành công dung hợp, giá dung hợp, hoặc bảng quy đổi phần thưởng nếu thất bại. Điều này cho thấy nhiều text giao diện, tên menu và logic dung hợp (/petpass dunghop, /petpass noitai) nhiều khả năng đang bị hardcode trong file JAR.
- Tồn đọng 30 file sao lưu .bak trong thư mục plugin: Trong plugins/TuTienPetPass có tới 30 file .bak (tổng hơn 100 KB) so với duy nhất 1 file config.yml (3,068 bytes), phản ánh việc chỉnh sửa trực tiếp nhiều lần trên server chạy thật. Cần dọn dẹp và quản lý phiên bản cấu hình.
- Lỗi trích xuất descriptor của file JAR: TuTienPetPass-1.0.0.jar (87,847 bytes) gặp lỗi unpack requires a buffer of 32 bytes khi audit tự động, không đọc được plugin.yml hay danh sách lệnh, quyền hạn và depend/softdepend chính thức. Cần kiểm tra lại tính toàn vẹn của file JAR hoặc kiểm tra trực tiếp trên hệ thống server.
- Khả năng tái sử dụng cho hệ thống sạch: Plugin gắn cứng tên tiếng Việt không dấu trong subcommand (noitai, dunghop), tên thế giới Dungeon, và ID các plugin nội bộ khác (RozenDungeon, TurtlePet, MMOItems). Khi chuẩn hóa thành module thương mại cần tách toàn bộ hardcode GUI/text ra YAML và đồng bộ quy trình kiểm tra input, quyền hạn.
