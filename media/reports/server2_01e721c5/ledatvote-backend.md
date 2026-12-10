# Kênh Báo Cáo Plugin: LeDatVote-Backend (server2_01e721c5)

- **Mã kênh (Unit ID)**: `ledatvote-backend`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatVote-Backend-1.2.0.jar`
- **Nhóm chức năng**: Vote, Gift Code và Sự kiện Vote Party (Backend)
- **Trạng thái**: Hoạt động (Chế độ BACKEND cho cụm tutien, kết nối MySQL dùng chung)

## 1. Vai Trò & Tóm Tắt
LeDatVote-Backend (phiên bản 1.2.0) là plugin xử lý phần thưởng vote ở phía máy chủ con (backend) cho cụm TuTien Skyblock (server id: tutien). Plugin kết nối đồng bộ qua cơ sở dữ liệu MySQL dùng chung để phát quà vote khi người chơi online, hiển thị mã quà tặng tiền tố VOTE (có nút bấm sao chép và dùng nhanh), và tổ chức sự kiện Vote Party gõ từ khóa GG hoặc GGWP nhận thưởng ngẫu nhiên theo trọng số.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay TuTien Skyblock, plugin này đóng vai trò cầu nối trả thưởng cho người chơi sau khi họ bình chọn (vote) cho máy chủ. Người chơi nhận được quyền lợi trực tiếp khi đăng nhập vào cụm tutien, nhận mã quà vote tiền tố VOTE để quy đổi bằng lệnh /code, và tham gia sự kiện tập thể Vote Party toàn mạng khi đủ mốc vote để đua gõ từ khóa GG hoặc GGWP nhận Xu (Points), tiền tệ ($), Điểm Vote (credits) và kinh nghiệm (XP).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chế độ Backend cụm tutien: chạy ở mode BACKEND với id máy chủ là tutien, sử dụng 4 luồng bất đồng bộ (async.database-threads: 4) để giao tiếp với cơ sở dữ liệu MySQL (database s8079_vote, cổng 3306, pool tối đa 5 kết nối và tối thiểu 3 kết nối nhàn rỗi).
- Xử lý hàng đợi phát quà vote (Claim Polling): quét tối đa 20 lượt claim mỗi 100 ticks (5 giây), tự động xử lý khi vào game (process-on-join: true) và chỉ xử lý khi người chơi đang online (process-claims-only-when-player-online: true, require-online-for-commands: true). Độ trễ giữa các lệnh là 1 tick, thử lại tối đa 3 lần và chờ 300 giây nếu thất bại hoặc lệnh trả về false.
- Hệ thống mã quà vote (Gift Code): quản lý mã có tiền tố VOTE và thời hạn sử dụng 168 giờ (7 ngày). Tin nhắn trong messages.yml hỗ trợ tương tác nhấp chuột để sao chép mã hoặc chạy trực tiếp lệnh /code {code}.
- Sự kiện Vote Party (GG Event): bật sẵn (enabled: true), kiểm tra dữ liệu từ MySQL mỗi 40 ticks (2 giây). Khi đạt mốc {target} vote, máy chủ hiển thị Title, Subtitle, thanh BossBar đếm ngược {remaining}s và thông báo chat kêu gọi người chơi gõ từ khóa GG hoặc GGWP.
- Phát thưởng Vote Party toàn mạng và cục bộ: tặng thêm 5 XP tại máy chủ hiện tại (local-gift-xp: 5), quay ngẫu nhiên 1 phần thưởng trong bảng trọng số (tổng trọng số 100) và phát thông báo người trúng thưởng ra toàn server (broadcast-winner: true). Khi kết thúc, sự kiện gửi bảng tổng kết số người gửi GG hợp lệ toàn mạng và tiến độ mốc vote tiếp theo.

## 4. Lệnh & Quyền Chính
- Metadata lệnh và quyền hạn trong tệp JAR (plugin.yml/paper-plugin.yml) không đọc được từ báo cáo trích xuất do lỗi đọc tệp JAR (unpack requires a buffer of 32 bytes).
- Lệnh người chơi được tham chiếu trong messages.yml: /code {code} (gắn vào nút bấm [Dùng] để kích hoạt mã quà vote tiền tố VOTE).
- Lệnh hệ thống được cấu hình thực thi trong config.yml: points give {player} {xu} (lệnh dự phòng cộng Xu) và eco give {player} 5000 (lệnh cộng tiền cho phần thưởng money_5k).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu GUI, vật phẩm (item), rương (crate), thế giới (world), quái vật (mob) và cửa hàng (shop): Không có cấu hình nào cho các thành phần này trong config.yml hoặc messages.yml của LeDatVote-Backend.
- Bảng phần thưởng sự kiện Vote Party (gg-event.rewards và gg-event.default-rewards, tổng trọng số 100):
- - xu_1: Tỷ lệ 35% (weight: 35), nhãn hiển thị +1 Xu, phần thưởng 1 Xu (xu: 1).
- - xu_2: Tỷ lệ 20% (weight: 20), nhãn hiển thị +2 Xu, phần thưởng 2 Xu (xu: 2).
- - xu_3: Tỷ lệ 10% (weight: 10), nhãn hiển thị +3 Xu, phần thưởng 3 Xu (xu: 3).
- - money_5k: Tỷ lệ 20% (weight: 20), nhãn hiển thị +5,000$, chạy lệnh eco give {player} 5000.
- - vote_credit_1: Tỷ lệ 15% (weight: 15), nhãn hiển thị +1 Điểm Vote, phần thưởng 1 Điểm Vote (credits: 1).
- Phần thưởng cục bộ khi tham gia Vote Party: +5 XP tại máy chủ tutien (local-gift-xp: 5).
- Mã quà vote: sử dụng tiền tố VOTE, thời hạn sử dụng 168 giờ (7 ngày).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Cơ sở dữ liệu MySQL dùng chung (s8079_vote): đồng bộ tiến độ Vote Party, lượt nhận quà vote (claim) và mã quà giữa tầng proxy/frontend hoặc các máy chủ khác với backend tutien.
- PlayerPoints: tích hợp thông qua lệnh dự phòng points give {player} {xu} để cộng Xu cho người chơi từ sự kiện Vote Party.
- Essentials / Vault Economy: tích hợp thông qua lệnh eco give {player} 5000 để cộng tiền tệ trong game cho gói thưởng money_5k.
- Plugin quản lý Gift Code (trên máy chủ có cài TurtleGiftCode): tin nhắn nhận mã quà vote gắn liên kết nhấp chuột chạy lệnh /code {code} để người chơi quy đổi phần thưởng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không trích xuất được descriptor của JAR (lỗi unpack requires a buffer of 32 bytes): chưa thể xác minh danh sách lệnh đăng ký, quyền hạn (permissions), depend/softdepend và mã nguồn bên trong nếu không kiểm tra trực tiếp tệp LeDatVote-Backend-1.2.0.jar.
- Kết nối MySQL tắt SSL (database.use-ssl: false): tiềm ẩn rủi ro lộ dữ liệu đường truyền nếu kết nối tới máy chủ cơ sở dữ liệu bên ngoài qua mạng công cộng.
- Thiếu dữ liệu quà vote trực tiếp tại backend: config.yml không chứa danh sách quà cho từng lượt vote cá nhân hay cửa hàng đổi Điểm Vote (credits), nên chưa thể kiểm toán toàn bộ giá trị kinh tế phát ra từ vote nếu chỉ xem cấu hình phía backend.
- Cấu hình trùng lặp và câu chữ chưa đồng nhất: mục gg-event.rewards và gg-event.default-rewards lặp lại giống hệt nhau trong config.yml; thông báo claimed-player và claimed-broadcast ghi cứng chữ GG trong khi từ khóa hợp lệ gồm cả GG và GGWP.
- Hiển thị và độ ổn định khi trả thưởng: messages.yml sử dụng ký tự đặc biệt Unicode và định dạng màu hex MiniMessage, có thể lỗi hiển thị trên một số client cũ. Ngoài ra, do fail-claim-when-command-returns-false bật true, nếu plugin kinh tế gặp sự cố hoặc trả về false thì lượt nhận quà sẽ bị trì hoãn 300 giây mỗi lần thử và dừng hẳn sau 3 lần thất bại.
- Dấu vết thương hiệu cũ và ngôn ngữ: plugin vẫn mang tên thương hiệu cũ LeDatVote-Backend và toàn bộ thông báo đang viết cứng bằng tiếng Việt trong messages.yml.
