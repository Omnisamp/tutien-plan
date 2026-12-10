# Kênh Báo Cáo Plugin: antidamageparticles (server2_01e721c5)

- **Mã kênh (Unit ID)**: `antidamageparticles`
- **Loại**: `jar_only` | **JAR**: `antidamageparticles-1.0.jar`
- **Nhóm chức năng**: Performance / Visual Packet Utility (JAR-only, chưa đọc được descriptor)
- **Trạng thái**: Partial / Unverified Binary (jar_only, lỗi trích xuất descriptor và không có thư mục config trong snapshot)

## 1. Vai Trò & Tóm Tắt
Plugin jar-only siêu nhẹ (antidamageparticles-1.0.jar, 5182 bytes) nằm tại plugins/antidamageparticles-1.0.jar trên server2_01e721c5. Snapshot không có thư mục cấu hình đi kèm và trình trích xuất descriptor bị lỗi đọc buffer nên chưa xác minh được plugin.yml, tác giả hay dependency bên trong JAR.

## 2. Dùng Cho Việc Gì Trong Gameplay
Mục đích suy luận từ tên file antidamageparticles-1.0.jar trong môi trường TuTien Skyblock (Purpur 1.21.11): ngăn chặn hiển thị particle sát thương mặc định của Minecraft (damage_indicator particles) khi người chơi hoặc quái/boss bị gây sát thương lớn. Trong gameplay TuTien RPG có chỉ số sát thương rất cao từ MMOItems, MythicMobs và RozenDungeon, việc chặn particle mặc định giúp giảm giật lag client, tránh ngập màn hình và giữ giao diện chiến đấu sạch để hiển thị chỉ số sát thương riêng (như TurtleDamageIndicator). Lưu ý: đây là suy luận từ tên và ngữ cảnh server, vì bản thân JAR chưa được giải nén thành công trong dữ liệu snapshot.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Dạng triển khai: jar_only (plugins/antidamageparticles-1.0.jar, kích thước 5182 bytes), dir_report là null, không có file config hay dữ liệu mẫu (sample_files: [], config_excerpts: {}).
- Không có thông tin cấu hình cụ thể nào được ghi nhận trong snapshot do lỗi đọc metadata JAR ('unpack requires a buffer of 32 bytes') và không có thư mục dữ liệu riêng.
- Suy luận từ tên plugin và kích thước 5182 bytes: đây là một micro-plugin cực nhẹ chỉ chứa vài class xử lý sự kiện/packet nhằm chặn hoặc lọc particle sát thương (damage indicator particles mặc định của vanilla Minecraft như tim đen/đỏ khi entity nhận sát thương).

## 4. Lệnh & Quyền Chính
- Dữ liệu snapshot cho thấy commands: {} và permissions_count: 0, tuy nhiên descriptor của JAR bị lỗi giải nén ('unpack requires a buffer of 32 bytes') nên không xác nhận được chính xác plugin.yml hoặc paper-plugin.yml có khai báo lệnh hay quyền nào hay không.
- Không tồn tại thư mục cấu hình plugins/antidamageparticles/ trong snapshot, cho thấy plugin nhiều khả năng hoạt động tự động không cần cấu hình YAML hay lệnh reload.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ, menu, thế giới, quái hay shop nào trong dữ liệu của plugin này (snapshot không có thư mục cấu hình và JAR không có dữ liệu YAML).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Chưa thể xác minh depend và softdepend do descriptor_type bị null khi đọc snapshot (depend: [], softdepend: [] rỗng do lỗi đọc JAR).
- Ngữ cảnh server server2_01e721c5: trong danh sách plugins/ có ProtocolLib.jar, packetevents-spigot-2.12.0.jar, TurtleDamageIndicator.jar, MMOItems-6.10.1-SNAPSHOT.jar, MythicMobsPremium-5.13.0-SNAPSHOT.jar, RozenDungeon-1.0.0-SNAPSHOT.jar. Suy luận vận hành: trên server TuTien RPG có sát thương cao, vanilla damage particles (số tim bay ra theo sát thương) dễ gây lag client và che tầm nhìn, nên plugin thường dùng để tắt particle mặc định và nhường chỗ cho TurtleDamageIndicator.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Khoảng trống dữ liệu nghiêm trọng: jar_descriptor trả về descriptor_type null, name null, version null, main null kèm lỗi 'unpack requires a buffer of 32 bytes' (xuất hiện ở nhiều JAR trong snapshot_index.json), và file JAR không có sẵn trong thư mục snapshot cục bộ để phân tích bytecode. Cần tải trực tiếp file plugins/antidamageparticles-1.0.jar để kiểm tra plugin.yml và mã nguồn dịch ngược.
- Không có file cấu hình (zero config): vì không tạo thư mục plugins/antidamageparticles/, mọi tham số (nếu có như ngưỡng lọc particle, danh sách thế giới hoặc dependency ProtocolLib/PacketEvents) đều có nguy cơ đang hardcode trong Java hoặc phụ thuộc hoàn toàn vào API của server.
- Rủi ro tương thích phiên bản Purpur 1.21.11: các plugin nhỏ phiên bản 1.0 thường dùng tên packet cũ hoặc API cũ của ProtocolLib/PacketEvents; cần kiểm tra startup log của server2_01e721c5 xem antidamageparticles-1.0.jar có được nạp thành công không hay bị lỗi ClassNotFoundException / NoSuchFieldError trên 1.21.11.
- Kiểm tra trùng lặp chức năng: Purpur/Paper có một số tùy chọn hạn chế particle và Server hiện có cả ProtocolLib.jar, packetevents-spigot-2.12.0.jar, TurtleDamageIndicator.jar. Cần xác nhận plugin này không gây xung đột packet với TurtleDamageIndicator hoặc client Bedrock qua Floodgate.
