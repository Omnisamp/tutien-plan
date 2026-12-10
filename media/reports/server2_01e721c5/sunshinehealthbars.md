# Kênh Báo Cáo Plugin: SunshineHealthBars (server2_01e721c5)

- **Mã kênh (Unit ID)**: `sunshinehealthbars`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `SunshineHealthBars.jar`
- **Nhóm chức năng**: Hiển thị giao diện chiến đấu và thanh máu quái vật RPG
- **Trạng thái**: Đang hoạt động với cấu hình thanh máu dạng chữ cho 86 quái MythicMobs, nhưng phần resource pack ảnh tùy chỉnh đang tắt và metadata plugin.yml bên trong file JAR bị lỗi khi đọc.

## 1. Vai Trò & Tóm Tắt
Plugin hiển thị thanh máu, tên, ngũ hành, cấp độ và tầng tháp trên đầu quái MythicMobs và mô hình ModelEngine trong gameplay PVE Tu Tiên Skyblock và Leo Tháp Rozen.

## 2. Dùng Cho Việc Gì Trong Gameplay
Cung cấp thông tin chiến đấu trực quan ngay trên đầu quái vật trong gameplay Tu Tiên Skyblock và Leo Tháp, giúp người chơi nhận diện nhanh tên quái, ngũ hành gồm Mộc, Âm, Hỏa, Băng, Lôi, cấp bậc thường, Elite hay Tinh Anh và BOSS, lượng máu hiện tại trên tối đa và cấp độ quái hoặc số tầng tháp đang chinh phục.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Hiển thị thanh máu nổi 3 dòng phía trên đầu 86 loại quái vật và Boss MythicMobs trong mob_assignments.yml.
- Chế độ tạo thanh máu ON_DAMAGE trong config.yml: chỉ khởi tạo thanh máu khi quái chịu sát thương lần đầu để giảm tải cho server.
- Khoảng cách cập nhật update-distance: 8 block và chu kỳ cập nhật update-interval: 5 tick.
- Hỗ trợ gắn thanh máu trực tiếp vào xương đầu mount-bone: head của mô hình ModelEngine cho 75 trên 86 quái đã khai báo.
- Sử dụng 2 bố cục đang hoạt động: layout-vanilla-3 cho 54 quái thường, Elite, Boss, sự kiện Trung Thu, Bí Cảnh 6 và rozen-tower cho 32 quái Leo Tháp.
- Toàn bộ 86 quái đều dùng thanh máu dạng chữ health-bar-vanilla-1 gồm 12 nấc khối vuông thay vì thanh máu hình ảnh.
- Hệ thống hình ảnh và font số riêng gồm 32 file PNG, sunshine_numbers.yml, fonts_sunshine.yml, sunshine.yml, layout-sunshine.yml, health-bar-sunshine.yml đã có sẵn nhưng tất cả 3 chế độ resource-pack là nexo, itemsadder, standalone.enabled đều đang tắt.
- Bố cục rozen-tower hiển thị dòng tầng tháp bằng giá trị %sunshine_mob_level% kèm chữ Tầng và rút gọn số máu bằng %sunshine_formatted_health_current% và %sunshine_formatted_health_max%.
- Thông báo lỗi trong messages.yml giữ nguyên 4 dòng tiếng Anh với tiền tố [SunshineHB].

## 4. Lệnh & Quyền Chính
- Lệnh ghi nhận trong mob_assignments.yml: /sbinspect <model_id>, dùng để kiểm tra danh sách tên xương của mô hình ModelEngine đang tồn tại trong thế giới để gán vào mount-bone.
- Các lệnh và permission khác trong plugin.yml của SunshineHealthBars.jar chưa xác định được do trình trích xuất báo lỗi giải nén: unpack requires a buffer of 32 bytes.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương hay shop trong plugin này, dữ liệu chỉ gồm 5 bố cục, 3 kiểu thanh máu, 2 kiểu hiển thị cấp, 1 bộ font số và 86 quái MythicMobs.
- Bố cục đang dùng: layout-vanilla-3 cho 54 quái và rozen-tower cho 32 quái. Bố cục chưa dùng: layout-sunshine, layout-vanilla-1, layout-vanilla-2.
- Thành phần thanh máu và cấp độ: health-bar-vanilla-1 được gán cho toàn bộ 86 quái, trong khi health-bar-sunshine, health-bar-vanilla-2 và level-display-vanilla chưa được gán. Mục level_display: level-display-sunshine được khai báo ở cả 86 quái nhưng 2 bố cục đang chạy không gọi placeholder %component_level_display%.
- Quái hướng dẫn: Dummy_Tutorial với tên hiển thị Bù nhìn.
- Quái hệ Mộc khu vực thường: SoiHoang, GauRung, RanDoc, NhenKhongLo, HoTinh cấp Elite, SoiVuong cấp BOSS, DocTrung, DocNhenHoang, DocYeu, HuThucTrung, VanDocVuong cấp Elite.
- Quái hệ Âm và Huyết Tộc khu vực thường: AmHon, CuongThi, BachCot, HacQuyTuong cấp Elite, MaSatKySi tên Kiếm Ma Tử cấp BOSS, HuyetTocLinh, HuyetBuc, HuyetPhapSu, HuyetDoi, HuyetTocCongTuoc cấp Elite, KiemMaHuyetToc cấp BOSS.
- Quái hệ Hỏa khu vực thường: QuyLua, HoaYeu, NhamThachQuai, ViemXa, ViemMaTuong cấp Elite, ViemMaKiemTu cấp BOSS.
- Quái hệ Băng khu vực thường: BangTinhLinh, TuyetNhan, BangLang, BangGiapTuong tên Hắc Băng cấp Elite, TuyetSonHungBa cấp BOSS.
- Quái hệ Lôi khu vực thường: LoiLinh, LoiUng, LoiNguyenTo, LoiNguyenTo_Sao, LoiDeTuong cấp Elite, LoiDinhThanhLong cấp BOSS.
- Quái sự kiện Trung Thu 2026: TT2026_NGOC_THO_TINH, TT2026_NGOC_THO_CLONE, TT2026_DANG_LINH, TT2026_QUE_MOC_YEU, TT2026_NGUYET_VE cấp Tinh Anh, TT2026_NGUYET_VE_CLONE, TT2026_NGUYET_BOSS tên Boss Trung Thu Nguyệt Lộ.
- Quái Leo Tháp Rozen Tower: 32 mã RD_Tower_* gồm bản sao tháp của bộ quái 5 hệ Mộc, Âm, Hỏa, Băng, Lôi cùng với RD_Tower_HoaTinhLinh, RD_Tower_HanQuy, RD_Tower_Mob tên U Hồn Trấn Tháp và RD_Tower_Boss tên Trấn Tháp Ma Tướng.
- Quái Bí Cảnh 6 thử nghiệm: BiCanh6_LoiLinh, BiCanh6_LoiUng, BiCanh6_LoiNguyenTo, BiCanh6_LoiNguyenTo_Sao, BiCanh6_DienQuangThu cấp Elite, BiCanh6_LoiDeTuong cấp Elite, BiCanh6_LoiDinhThanhLong cấp BOSS.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MythicMobs: ánh xạ trực tiếp 86 mã quái nội bộ của MythicMobs trong mob_assignments.yml, không có cấu hình cho quái Vanilla.
- ModelEngine: sử dụng thuộc tính mount-bone: head cho 75 quái và lệnh /sbinspect <model_id> để lấy tên xương mô hình.
- Rozen Tower / hệ thống Leo Tháp: phục vụ riêng 32 quái tiền tố RD_Tower_* gắn với bố cục rozen-tower để hiển thị tên tầng tháp.
- PlaceholderAPI: hỗ trợ nhúng placeholder bên ngoài trong cấu trúc bố cục, đồng thời dùng định dạng font placeholder cho số máu tùy chỉnh.
- Nexo và ItemsAdder: có mục cấu hình tích hợp gói tài nguyên trong config.yml nhưng cả hai đang tắt ở trạng thái false.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata JAR: trình trích xuất báo lỗi unpack requires a buffer of 32 bytes đối với SunshineHealthBars.jar kích thước 94279 byte, cần kiểm tra trực tiếp file JAR trên server để xác nhận phiên bản và tính toàn vẹn.
- Tầm hiển thị quá ngắn: update-distance trong config.yml chỉ đặt là 8 block thay vì mức khuyến nghị 32 block, khiến người chơi đánh tầm xa hoặc đứng cách Boss hơn 8 block sẽ không thấy thanh máu.
- Nhịp cập nhật chậm với ModelEngine: update-interval đặt là 5 tick trong khi 75 quái sử dụng mount-bone: head, dễ gây cảm giác thanh máu di chuyển giật cục hoặc trễ nhịp theo animation quái.
- Lãng phí tài nguyên ảnh và font: 32 file PNG, sunshine_numbers.yml, layout-sunshine.yml và health-bar-sunshine.yml không được sử dụng do nexo, itemsadder và standalone.enabled đều là false.
- Cấu hình dư thừa tiềm ẩn rủi ro đổi bố cục: cả 86 quái đều gán level_display: level-display-sunshine vốn sử dụng placeholder ảnh %sunshine_image_level_display%. Nếu quản trị viên đổi layout sang layout-vanilla-1 khi vẫn tắt resource pack sẽ bị lỗi mất hình ảnh.
- Thiếu đồng bộ tên quái trong Tháp: 2 mục RD_Tower_HoaTinhLinh và RD_Tower_HanQuy để tên thô không dấu và thiếu mã màu mở đầu như các quái RD_Tower_* khác.
- Hiển thị số máu chưa đồng nhất: bố cục rozen-tower dùng placeholder rút gọn máu %sunshine_formatted_health_current% còn layout-vanilla-3 vẫn dùng số nguyên thô %sunshine_health_current% và %sunshine_health_max%, dễ bị dài dòng khi Boss Bí Cảnh hoặc Trung Thu có lượng máu lớn.
- Chuỗi thông báo lỗi trong messages.yml vẫn để tiếng Anh mặc định và chưa có cấu hình thanh máu cho quái Vanilla.
