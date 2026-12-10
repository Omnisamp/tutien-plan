# Kênh Báo Cáo Plugin: antidamageparticles (server1_7943d656)

- **Mã kênh (Unit ID)**: `antidamageparticles`
- **Loại**: `jar_only` | **JAR**: `antidamageparticles-1.0.jar`
- **Nhóm chức năng**: Tiện ích hiển thị chiến đấu và tối ưu FPS phía client (Packet Visual Utility)
- **Trạng thái**: Active - Jar Only (không có thư mục cấu hình trong snapshot `server1_7943d656`, đã ghi nhận tải và kích hoạt trong log khởi động của hồ sơ `TuTienCore`, phụ thuộc cứng `ProtocolLib`)

## 1. Vai Trò & Tóm Tắt
`antidamageparticles` (`AntiDamageParticles` v1.0, tệp `plugins/antidamageparticles-1.0.jar`, dung lượng 7,664 bytes) là một micro-plugin tiện ích dạng `jar_only` phụ thuộc `ProtocolLib`. Plugin không có cấu hình, lệnh hay quyền hạn riêng, chỉ thực hiện một nhiệm vụ duy nhất là chặn các hạt hiệu ứng sát thương mặc định của Minecraft nhằm làm sạch tầm nhìn chiến đấu và giảm tụt FPS cho người chơi trên server Tu Tiên MMORPG.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trên server Tu Tiên MMORPG `server1_7943d656` (Purpur `1.21.11`), người chơi và quái vật thường xuyên gây ra lượng sát thương lớn. Theo cơ chế mặc định của Minecraft, lượng hạt sát thương (các hạt hình trái tim tối màu) sinh ra tỷ lệ thuận với mức sát thương, dễ gây che khuất tầm nhìn khi PvP hoặc đánh boss, làm rối hiệu ứng kỹ năng của `MythicMobs`, chồng chéo với số sát thương nổi của `LeDatDMGIndicator` và gây tụt FPS phía client. `AntiDamageParticles` giải quyết vấn đề này bằng cách chặn hoàn toàn các hạt sát thương vanilla ở tầng gói tin qua `ProtocolLib`, giúp giao diện chiến đấu sạch sẽ và ổn định khung hình hơn cho người chơi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chế độ hoạt động mặc định không cần cấu hình (`jar_only`, tệp `antidamageparticles-1.0.jar` dung lượng 7,664 bytes, không tạo thư mục cấu hình).
- Thông tin từ `plugin.yml` đối chiếu trong hồ sơ `TuTienCore`: tên `AntiDamageParticles`, phiên bản `1.0`, tác giả `Foreverably`, `api-version` `1.21`, lớp chính `forwynn.antiDamageParticles.AntiDamageParticles`.
- Tính năng theo mô tả gốc và tài liệu kiểm toán: chặn vĩnh viễn các hạt sát thương mặc định của Minecraft (damage particles) ở tầng gói tin thông qua `ProtocolLib`.
- Không có tùy chọn cấu hình bổ sung như tệp YAML, thông báo chat, lọc theo thế giới hoặc bật tắt theo từng người chơi trong dữ liệu thu thập được.

## 4. Lệnh & Quyền Chính
- Lệnh trong plugin.yml: Không có (trường commands rỗng `{}` trong descriptor `antidamageparticles-1.0.yml` và `catalogs/server-plugins.json`).
- Quyền hạn trong plugin.yml: Không có (trường permissions rỗng `{}` trong descriptor `antidamageparticles-1.0.yml` và `catalogs/server-plugins.json`).
- Thư mục cấu hình: Không có (plugin ở dạng `jar_only`, không có thư mục `plugins/antidamageparticles` hay `plugins/AntiDamageParticles` trong snapshot `server1_7943d656`).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có dữ liệu về vật phẩm, rương (crates), tỷ lệ rơi (drop rate), menu GUI, shop, quái vật hay thế giới riêng vì `antidamageparticles` là plugin tiện ích chặn packet dạng `jar_only`, không có thư mục cấu hình hoặc tệp YAML nào trong snapshot `server1_7943d656`.

## 6. Liên Kết Hệ Sinh Thái Plugin
- ProtocolLib (`plugins/ProtocolLib.jar`, kèm `plugins/ProtocolLib/config.yml`): là phụ thuộc bắt buộc (`depend: [ProtocolLib]`). Plugin sử dụng ProtocolLib để chặn gói tin hạt sát thương trước khi gửi tới client.
- LeDatDMGIndicator (`plugins/LeDatDMGIndicator/config.yml`): phối hợp gián tiếp trong hiển thị chiến đấu. Khi `antidamageparticles` loại bỏ hạt tim sát thương mặc định của vanilla, các chữ số sát thương dạng TextDisplay của `LeDatDMGIndicator` (gồm sát thương thường, chí mạng và sát thương cao từ ngưỡng `150.0` trở lên) hiển thị rõ ràng và gọn mắt hơn.
- MMOItems, MythicMobs và TuTienCore: hỗ trợ gián tiếp cho hệ thống PvE và PvP sát thương lớn, giúp hạn chế tình trạng màn hình người chơi bị che khuất bởi lượng hạt sát thương vanilla dày đặc.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất metadata trong snapshot tự động: `snapshot_index.json` và `per_plugin/antidamageparticles.json` ghi nhận lỗi `unpack requires a buffer of 32 bytes` khi đọc tệp JAR từ xa, khiến các trường `name`, `version`, `main` trong JSON snapshot bị `null`. Thông tin `plugin.yml` đã được đối chiếu bổ sung từ tệp `evidence/plugin-descriptors/antidamageparticles-1.0.yml` và `catalogs/server-plugins.json` trong kho `TuTienCore` (cùng tên JAR và cùng dung lượng 7,664 bytes).
- Rủi ro tương thích phiên bản: plugin khai báo `api-version: '1.21'` và có thời gian tệp `2026-08-25T14:27:38+00:00`, trong khi server đang chạy Purpur `1.21.11` (`1.21.11-2568-f57bd86`). Do phụ thuộc cứng vào `ProtocolLib`, độ ổn định của plugin trên `1.21.11` phụ thuộc hoàn toàn vào bản `ProtocolLib.jar` đi kèm, nếu `ProtocolLib` gặp lỗi mapping gói tin thì plugin sẽ không khởi chạy hoặc phát sinh lỗi listener.
- Thiếu khả năng tùy biến vận hành: do không có tệp cấu hình, quản trị viên không thể giới hạn theo thế giới, không thể lọc theo loại hạt cụ thể hoặc cho phép người chơi tự bật tắt, mà chỉ có thể gỡ bỏ tệp JAR nếu muốn khôi phục hạt sát thương mặc định. Ngoài ra, vì không kiểm tra trực tiếp bytecode bên trong tệp JAR trong snapshot, chưa xác minh được liệu plugin có vô tình chặn thêm loại hạt nào khác ngoài hạt sát thương hay không.
- Đề xuất tối ưu cho hệ sinh thái OmniSMP: khi chuẩn hóa sang bộ plugin `Omni*`, nên tích hợp logic chặn hạt sát thương trực tiếp qua `PacketEvents` (vốn đã có sẵn `packetevents-spigot-2.14.0.jar` trên server) vào module chiến đấu hoặc hiển thị sát thương với tùy chọn bật tắt trong YAML, thay vì duy trì riêng một tệp JAR rời phụ thuộc `ProtocolLib`.
