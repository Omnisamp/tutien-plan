# Kênh Báo Cáo Plugin: ChatHeadFont (server2_01e721c5)

- **Mã kênh (Unit ID)**: `chatheadfont`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Hiển thị giao diện chat và thông báo hệ thống (Chat Visual / Player Head Rendering)
- **Trạng thái**: Chỉ có thư mục cấu hình (plugin_dir_only), đã bật cho thông báo vào/ra/tử vong nhưng tắt cho tin nhắn chat, và có dấu hiệu trùng lặp chức năng với HeadsChat.

## 1. Vai Trò & Tóm Tắt
ChatHeadFont là plugin hiển thị ảnh đầu nhân vật (player head) dưới dạng ký tự font trong khung chat và các thông báo hệ thống (tham gia, rời server, tử vong) trên server TuTien Skyblock (Purpur 1.21.11). Trên snapshot server2_01e721c5, thư mục plugins/ChatHeadFont chỉ tồn tại dữ liệu cấu hình (plugin_dir_only, không có file jar trong snapshot).

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay TuTien Skyblock, ChatHeadFont không tạo ra tính năng chơi trực tiếp mà đóng vai trò trang trí và tăng khả năng nhận diện xã hội (social visual feedback) trong khung chat hệ thống. Cụ thể, plugin gắn ảnh đầu nhân vật (avatar 8x8 pixel) vào các thông báo người chơi đăng nhập, thoát game và tử vong (ví dụ khi người chơi chết trong phó bản hoặc ngoài đảo), giúp người chơi khác nhận biết nhanh ai vừa vào/ra hoặc gặp nạn. Do enable-chat-messages đang tắt (false), ảnh đầu không hiển thị trong tin nhắn trò chuyện hàng ngày.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- check-for-updates: true - Bật tự động kiểm tra phiên bản mới khi khởi động server.
- skin-source: MOJANG - Lấy dữ liệu skin người chơi trực tiếp từ nguồn Mojang để dựng ảnh đầu nhân vật.
- auto-download-pack: false - Tắt chế độ tự động ép người chơi tải resource pack riêng của ChatHeadFont.
- enable-skin-overlay: true - Bật hiển thị lớp phủ ngoài của skin (hat/overlay layer) trên biểu tượng đầu nhân vật.
- enable-join-messages: true - Bật chèn ảnh đầu người chơi vào thông báo khi người chơi tham gia server.
- enable-leave-messages: true - Bật chèn ảnh đầu người chơi vào thông báo khi người chơi rời khỏi server.
- enable-chat-messages: false - Tắt chèn ảnh đầu người chơi vào tin nhắn chat thường ngày của người chơi.
- enable-death-messages: true - Bật chèn ảnh đầu người chơi vào thông báo tử vong trong chat.
- join-messages-delay-seconds: 3 - Trì hoãn phát thông báo vào server 3 giây để chờ tải dữ liệu đầu nhân vật.
- head-cache-entry-lifetime-seconds: 300 - Lưu cache dữ liệu đầu nhân vật trong 300 giây (5 phút) trước khi hết hạn và tải lại.

## 4. Lệnh & Quyền Chính
- Trong dữ liệu trích xuất và thư mục plugins/ChatHeadFont/ của snapshot server2_01e721c5 chỉ có duy nhất tệp plugins/ChatHeadFont/config.yml (277 bytes), không có tệp jar_descriptor hay plugin.yml nên không có danh sách lệnh và quyền được khai báo trong snapshot.
- Tìm kiếm toàn bộ thư mục plugins/ trên server2_01e721c5 cho thấy không có menu DeluxeMenus, Skript hay cấu hình plugin nào khác gọi trực tiếp lệnh hoặc placeholder của ChatHeadFont.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương quay (crates), tỷ lệ rơi (rates), menu giao diện (GUI), thế giới (worlds), quái vật (mobs) hay cửa hàng (shops) nào được cấu hình trong ChatHeadFont. Dữ liệu thực tế chỉ gồm 1 tệp cấu hình duy nhất là plugins/ChatHeadFont/config.yml với 10 dòng thiết lập hệ thống.

## 6. Liên Kết Hệ Sinh Thái Plugin
- HeadsChat (plugins/HeadsChat/config.yml): Trùng lặp chức năng trực tiếp. HeadsChat đang bật join.enabled: true, leave.enabled: true và dm.enabled: true với placeholder {head}, trong khi tắt chat.enabled: false và motd.enabled: false. Cả ChatHeadFont và HeadsChat đều đang bật hiển thị đầu người chơi cho sự kiện vào/ra server, dễ gây xung đột hoặc trùng tin nhắn.
- LPC (plugins/LPC/config.yml): Đảm nhận định dạng kênh chat chính với các placeholder %deluxetags_tag%, %tutien_canhgioi_full%, %banghoi_clan_customname%. ChatHeadFont đã tắt enable-chat-messages: false nên không chen ngang vào định dạng chat của LPC và InteractiveChat.
- Essentials (plugins/Essentials/config.yml): Đang cấu hình custom-join-message: "none", custom-quit-message: "none" và death-messages: true. Thông báo chết của Essentials đang bật song song với enable-death-messages: true của ChatHeadFont.
- Nexo (plugins/Nexo/settings.yml): Quản lý gói tài nguyên chính của server (generate_pack: true, output_path: plugins/Nexo/pack/pack.zip, block_other_resourcepacks: false). ChatHeadFont tắt auto-download-pack: false để không xung đột ép tải pack riêng, tuy nhiên danh sách external_packs trong Nexo/settings.yml chỉ gồm 6 gói (dotpha-lossless-textures.zip, dotpha-screen-impact.zip, tutien-hologram-icons.zip, honphien-skins.zip, tutien-aurion-chest.zip, vote-skins.zip) và không có gói font nào của ChatHeadFont.
- SkinsRestorer và Geyser-Spigot / floodgate: Có mặt trên server nhưng ChatHeadFont đang để skin-source: MOJANG. Trong bối cảnh server chạy online-mode=false và hỗ trợ người chơi Bedrock qua Geyser/floodgate, nguồn MOJANG không đọc được skin tùy chỉnh từ SkinsRestorer hoặc skin của tài khoản offline/Bedrock.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Trạng thái thiếu JAR trong snapshot (plugin_dir_only, jar_name: null): Cần xác minh trên server thực tế xem ChatHeadFont.jar còn đang được nạp hay đã bị gỡ bỏ và thay bằng HeadsChat mà quên xóa thư mục config cũ.
- Nguy cơ trùng lặp và ghi đè thông báo với HeadsChat: Nếu cả hai plugin cùng chạy, ChatHeadFont (enable-join-messages: true, enable-leave-messages: true, trễ 3 giây) và HeadsChat (join.enabled: true, leave.enabled: true) sẽ cùng can thiệp vào thông báo vào/ra server, gây lặp tin nhắn hoặc sai thứ tự hiển thị do độ trễ join-messages-delay-seconds: 3. Cần chọn giữ lại một plugin duy nhất.
- Lệch nguồn skin do online-mode=false và Geyser: Server đặt online-mode=false trong server.properties, có SkinsRestorer và Geyser-Spigot/floodgate, nhưng config.yml lại để skin-source: MOJANG. Người chơi dùng tên không bản quyền, đổi skin qua SkinsRestorer hoặc chơi bằng Bedrock sẽ bị sai ảnh đầu hoặc mất ảnh đầu, đồng thời gây truy vấn API Mojang mỗi khi hết hạn cache 300 giây.
- Thiếu tích hợp font pack trong Nexo: auto-download-pack đang tắt (false) và Nexo/settings.yml không nạp gói tài nguyên ngoài nào cho ChatHeadFont. Nếu phiên bản ChatHeadFont đang dùng phụ thuộc vào custom font từ resource pack thay vì cơ chế native của client mới, người chơi có thể thấy ký tự lỗi hoặc ô vuông rỗng trong thông báo vào/ra/tử vong.
- Kiểm tra cập nhật ngoài mạng: check-for-updates: true tạo kết nối ra ngoài khi khởi động server; nếu không cần thiết trên môi trường production, nên tắt để tránh trễ startup hoặc lỗi mạng.
