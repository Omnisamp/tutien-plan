# Kênh Báo Cáo Plugin: TuTienPhiKiem (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutienphikiem`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TuTienPhiKiem-1.0.0.jar`
- **Nhóm chức năng**: Custom Combat - Fly Sword VFX & Celestial PvP Passives (TuTienPhiKiem)
- **Trạng thái**: Đã kích hoạt và đang hoạt động (enabled: true, passive.enabled: true, celestial.enabled: true) trong cấu hình plugins/TuTienPhiKiem/config.yml; có file JAR TuTienPhiKiem-1.0.0.jar (98313 bytes) nhưng bị lỗi đọc header khi trích xuất descriptor.

## 1. Vai Trò & Tóm Tắt
Plugin nội bộ TuTienPhiKiem (TuTienPhiKiem-1.0.0.jar, thư mục cấu hình chỉ có 1 file config.yml) đảm nhận lớp logic chiến đấu, hoạt ảnh, hiệu ứng hình ảnh/âm thanh và kỹ năng nội tại của hệ thống Phi Kiếm (loại trang bị FLY_SWORD). Cụ thể, plugin xử lý hai mảng chính: (1) hiệu ứng tấn công, model bay/mặt đất và nội tại Hỏa ấn PvE cho Phi Kiếm Xích Diễm (XICH_DIEM_KIEM) kèm cơ chế chặn chỉ bay cho XICH_DIEM_KIEM_BAY; (2) cơ chế kỹ năng PvP theo tích lũy đòn đánh cho 6 thanh Ngự Kiếm thuộc nhóm celestial (Thanh Phong, Hàn Sương, Tử Lôi, Xích Long, Huyền Nguyệt, Thái Hư).

## 2. Dùng Cho Việc Gì Trong Gameplay
TuTienPhiKiem đóng vai trò plugin hiệu ứng chiến đấu và nội tại đặc thù cho hệ thống Phi Kiếm trong game. Plugin biến các cây Phi Kiếm trang bị trong ô fly_sword của /trangbi (không chỉ để bay hoặc cộng chỉ số Tu Vi) thành vũ khí hỗ trợ giao tranh thực tế: (1) với Xích Diễm Kiếm nhận từ BattlePass Leo Tháp mốc 30 Premium, người chơi được kích hoạt hoạt ảnh kiếm bay tấn công, hiệu ứng chém/va chạm và nội tại Hỏa ấn tăng 20% sát thương cận chiến vào quái (tối đa 10.000, hồi chiêu 2 giây), đồng thời tách riêng bản Xích Diễm Kiếm Ngự Không (mốc 30 Free) chỉ để bay mà không có chiêu đánh; (2) với 6 cây Ngự Kiếm thượng/hoàng kiếm mở từ rương Kiếm Tiên Bí Tàng (Thanh Phong, Hàn Sương, Tử Lôi, Xích Long, Huyền Nguyệt, Thái Hư), plugin vận hành bộ nội tại kỹ năng PvP theo cơ chế tích lũy đòn đánh trong cửa sổ thời gian (celestial.pvp) kèm cơ chế kiểm soát entity và particle chống lag.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Bật/tắt plugin toàn cục (enabled: true) và gán vật phẩm chính MMOItems loại FLY_SWORD, ID XICH_DIEM_KIEM vào ô trang bị fly_sword.
- Danh sách flight-only-ids gồm XICH_DIEM_KIEM_BAY: bản chỉ dùng để cưỡi/hiển thị bay, không kích hoạt chiêu đánh hay nội tại Hỏa ấn.
- Cấu hình model và tỷ lệ hiển thị (models): flight là phi_kiem_xich_diem, ground là xich_diem_attack_ground_effect, ground-scale 0.95, size-multiplier 1.5, full-bright true.
- Cấu hình hoạt ảnh (animation): attack_fly (bay), attack_fly_idle (lơ lửng), attack (mặt đất), thời lượng và hồi chiêu 16 ticks (0.8 giây), blend-seconds 0.1, motion-blend-seconds 0.3.
- Cấu hình hiệu ứng và âm thanh (effects): bật hiệu ứng trong tầm nhìn 32.0 block, màu hạt #FFAC37, dust-size 0.9, âm lượng trúng đòn 0.8, phóng kiếm 0.45, sử dụng launch-model xich_diem_slash_vfx và impact-model xich_diem_impact_vfx.
- Nội tại Xích Diễm (passive): tăng 20.0% sát thương đòn cận chiến, tối đa +10000.0 sát thương cộng thêm, hồi chiêu 40 ticks (2 giây), pvp: false (chỉ áp dụng với quái PvE).
- Hệ thống Bộ Ngự Kiếm PvP (celestial): giới hạn nhịp đánh tối thiểu 7 ticks, sát thương phụ tối đa 1000000000.0, tầm đánh tối đa PvP 8.0 block.
- Giới hạn hiệu năng hiển thị celestial.visuals: kích thước 1.35, cập nhật mỗi 2 ticks, tầm nhìn 24.0 block, full-viewers 8 người, tối đa 256 entity toàn server, 28 entity mỗi chủ sở hữu, ngân sách 160 particle mỗi tick, âm lượng 1.0.
- 6 bộ kỹ năng PvP trong celestial.pvp: thanh-phong (2 tích trữ, CD 140 ticks, cửa sổ 60 ticks, hiệu ứng 40 ticks), han-suong (2 tích trữ, CD 160 ticks, cửa sổ 60 ticks, hiệu ứng 30 ticks), tu-loi (3 tích trữ, CD 180 ticks, cửa sổ 80 ticks, 30.0% sát thương kiếm), xich-long (3 tích trữ, CD 200 ticks, cửa sổ 80 ticks, 12.0% mỗi kiếm, 24.0% DOT), huyen-nguyet (1 tích trữ, CD 240 ticks, cửa sổ 60 ticks, 15.0% phản kiếm, giảm 20.0% sát thương, khiên 4.0% máu tối đa trong 60 ticks), thai-hu (4 tích trữ, CD 320 ticks, cửa sổ 100 ticks, 8.0% mỗi kiếm ảnh, 30.0% sát thương cự kiếm, tăng thêm 25.0% khi mục tiêu dưới 30.0% máu).

## 4. Lệnh & Quyền Chính
- Không trích xuất được lệnh và quyền từ TuTienPhiKiem-1.0.0.jar do lỗi đọc header jar_descriptor ("unpack requires a buffer of 32 bytes"); commands: {}, permissions_count: 0.
- Trong plugins/TuTienPhiKiem/config.yml không khai báo lệnh hay permission nào.
- Lệnh liên quan để sử dụng vật phẩm trong game được cấu hình bên TuTienCore: /trangbi (mở GUI trang bị, chứa ô Phi Kiếm slot 22 nhận loại FLY_SWORD).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm chính trong TuTienPhiKiem: FLY_SWORD:XICH_DIEM_KIEM (Phi Kiếm Xích Diễm, tier THANPHAM, BattlePass Leo Tháp Premium mốc 30) - kích hoạt đầy đủ model, VFX, animation và nội tại Hỏa ấn PvE (+20% sát thương cận chiến vào quái, tối đa +10000, hồi chiêu 40 ticks).
- Vật phẩm bản bay: FLY_SWORD:XICH_DIEM_KIEM_BAY (Phi Kiếm Xích Diễm - Ngự Không, tier THANPHAM, BattlePass Leo Tháp Free mốc 30) - nằm trong flight-only-ids nên chỉ bay, không có chiêu đánh hay Hỏa ấn.
- 6 vật phẩm PvP liên kết mục celestial.pvp (đối chiếu từ MMOItems/item/fly_sword.yml và ExcellentCrates/crates/kiem_bay.yml - rương Kiếm Tiên Bí Tàng): BT_THANH_PHONG_NGU_KIEM (Thanh Phong Ngự Kiếm, tier TRUNGPHAM, trọng số Weight 6.0, nhóm độ hiếm thuongpham Weight 10 - đánh 2 lần trong 3s tăng 20% tốc chạy trong 2s, CD 7s); BT_HAN_SUONG_NGU_KIEM (Hàn Sương Ngự Kiếm, tier THUONGPHAM, Weight 3.0, nhóm độ hiếm cucpham Weight 8 - đánh 2 lần trong 3s làm chậm đối thủ 15% trong 1.5s, CD 8s); BT_TU_LOI_NGU_KIEM (Tử Lôi Ngự Kiếm, tier CUCPHAM, Weight 1.0, nhóm độ hiếm tienpham Weight 0.3 - đánh 3 lần trong 4s giáng lôi kích +30% sát thương, CD 9s); BT_XICH_LONG_NGU_KIEM (Xích Long Ngự Kiếm, tier TIENPHAM, Weight 1.0, nhóm độ hiếm bt_tienpham Weight 0.1, có broadcast - đánh 3 lần trong 4s gọi 3 kiếm ảnh mỗi kiếm 12% + Hỏa ấn DOT 24% trong 3s, CD 10s); BT_HUYEN_NGUYET_NGU_KIEM (Huyền Nguyệt Ngự Kiếm, tier THANPHAM, Weight 1.0, nhóm độ hiếm thanpham Weight 0.01, có broadcast - đánh trúng hộ thể 3s, giảm 20% sát thương đòn PvP kế tiếp, phản 2 kiếm 15%/kiếm và tạo khiên 4% máu tối đa trong 3s, CD 12s); BT_THAI_HU_NGU_KIEM (Thái Hư Ngự Kiếm, tier DAOPHAM, Weight 1.0, nhóm độ hiếm bt_daopham Weight 0.001, có broadcast - đánh 4 lần trong 5s gọi 6 kiếm ảnh mỗi kiếm 8% + cự kiếm 30%, mạnh thêm 25% nếu địch dưới 30% máu, CD 16s).
- Menu trang bị liên quan: /trangbi (TuTienCore/equipment-menu.yml) sử dụng ô fly_sword tại slot 22 để lắp các item FLY_SWORD. Không có menu riêng bên trong plugin TuTienPhiKiem.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems (plugins/MMOItems/item/fly_sword.yml và item-types.yml): định nghĩa loại vật phẩm FLY_SWORD cùng các ID XICH_DIEM_KIEM, XICH_DIEM_KIEM_BAY và 6 kiếm BT_THANH_PHONG_NGU_KIEM, BT_HAN_SUONG_NGU_KIEM, BT_TU_LOI_NGU_KIEM, BT_XICH_LONG_NGU_KIEM, BT_HUYEN_NGUYET_NGU_KIEM, BT_THAI_HU_NGU_KIEM.
- TuTienCore (plugins/TuTienCore/config.yml và equipment-menu.yml): cung cấp ô trang bị fly_sword tại slot 22 trong menu /trangbi, đồng bộ model bay phi_kiem_xich_diem, màu hạt #FFAC37 và các model tt_bt_* cho 6 cây Ngự Kiếm khi người chơi cưỡi/bay.
- TurtleBattlePass (plugins/TurtleBattlePass/passes/tower.yml): phát XICH_DIEM_KIEM_BAY ở mốc 30 Free và XICH_DIEM_KIEM ở mốc 30 Premium của pass Leo Tháp (activity-mode: rozendungeon-tower).
- ExcellentCrates (plugins/ExcellentCrates/crates/kiem_bay.yml): rương Kiếm Tiên Bí Tàng (đặt tại -32,61,-59,spawn) chứa 6 cây BT_*_NGU_KIEM làm phần thưởng gacha; không thấy XICH_DIEM_KIEM trong rương này.
- Nexo (plugins/Nexo/items/phi_kiem_xich_diem.yml): khai báo vật phẩm hiển thị phi_kiem_xich_diem trỏ tới model tutien:item/phi_kiem_xich_diem với custom_model_data 1007.
- ModelEngine / resource pack bên ngoài: plugin tham chiếu các model phi_kiem_xich_diem, xich_diem_attack_ground_effect, xich_diem_slash_vfx, xich_diem_impact_vfx nhưng trong snapshot plugins/ModelEngine/ chỉ có file config.yml, không chứa thư mục blueprints để đối chiếu trực tiếp.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất metadata JAR: jar_descriptor gặp lỗi "unpack requires a buffer of 32 bytes" khiến không đọc được plugin.yml/paper-plugin.yml, depend, softdepend, commands và permissions của TuTienPhiKiem-1.0.0.jar. Cần kiểm tra lại tính toàn vẹn của file JAR hoặc script đọc zip/descriptor khi audit.
- Thiếu khai báo cấu hình của 6 thanh Ngự Kiếm ở cấp item-mapping trong config.yml: trong config.yml, phần item chỉ khai báo XICH_DIEM_KIEM và XICH_DIEM_KIEM_BAY, còn celestial.pvp chỉ khai báo thông số của 6 nhánh thanh-phong, han-suong, tu-loi, xich-long, huyen-nguyet, thai-hu mà không có danh sách ID MMOItems tương ứng trong config.yml. Điều này cho thấy việc ánh xạ 6 cây BT_*_NGU_KIEM nhiều khả năng bị hardcode trong mã nguồn Java của plugin.
- Giới hạn trần sát thương rất cao ở celestial: maximum-secondary-hit đạt tới 1000000000.0 (1 tỷ), cao hơn rất nhiều so với trần max-extra-damage 10000.0 của passive Xích Diễm. Nếu sát thương đòn kích hoạt trong PvP bị phóng đại do buff ngoài, ngưỡng chặn 1 tỷ gần như không có tác dụng bảo vệ cân bằng PvP.
- Rủi ro đồng bộ tài nguyên model/VFX: config.yml phụ thuộc vào 4 model (phi_kiem_xich_diem, xich_diem_attack_ground_effect, xich_diem_slash_vfx, xich_diem_impact_vfx) và bộ model của 6 kiếm celestial, tuy nhiên trong snapshot plugins/ModelEngine/ chỉ có file config.yml, không chứa thư mục blueprints để xác minh sự tồn tại của các model này trên máy chủ.
- Điểm mạnh kỹ thuật: phần celestial.visuals đã cấu hình khá chặt chẽ các ngưỡng bảo vệ hiệu năng như max-entities: 256, max-per-owner: 28, full-viewers: 8, view-distance: 24.0 và particle-budget-per-tick: 160 giúp giảm nguy cơ tụt TPS khi nhiều người chơi PvP đồng thời.
