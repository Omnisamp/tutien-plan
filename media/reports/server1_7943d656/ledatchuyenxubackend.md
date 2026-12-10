# Kênh Báo Cáo Plugin: LeDatChuyenXuBackend (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatchuyenxubackend`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatChuyenXuBackend-0.4.3.jar`
- **Nhóm chức năng**: He thong kinh te, nap the va dong bo Xu lien cum
- **Trạng thái**: Đã kiểm tra đầy đủ config.yml thực tế và các tệp tích hợp liên quan; tệp JAR chưa đọc được descriptor

## 1. Vai Trò & Tóm Tắt
LeDatChuyenXuBackend (Plugin B - Agent, phiên bản 0.4.3 từ tên tệp JAR) là plugin cầu nối phía backend chạy trên cụm Tu Tiên (server.name: tutien). Plugin liên tục polling cơ sở dữ liệu MySQL trung tâm (s49_topup) để nhận các giao dịch chuyển xu được gửi từ lobby, cộng trực tiếp tiền tệ vào PlayerPoints (Tiên Ngọc) cho người chơi, cập nhật trạng thái giao dịch (PENDING, CLAIMED, APPLIED, FAILED, EXPIRED, CANCELLED) và cung cấp hệ thống PlaceholderAPI phục vụ hiển thị tiến độ nạp, mốc nạp và bảng xếp hạng ủng hộ.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay máy chủ Tu Tiên (Purpur 1.21.11), plugin là cầu nối biến số xu người chơi đã nạp ở lobby thành đơn vị tiền tệ Tiên Ngọc (qua PlayerPoints API) và ghi nhận lịch sử, tổng tích lũy nạp theo ngày, tuần, tháng và toàn thời gian. Dữ liệu từ plugin quyết định trực tiếp điều kiện nhận quà Nạp Lần Đầu, chuỗi điểm danh Duy Trì Nạp hằng ngày, mở khóa 20 Mốc Nạp Tích Lũy từ 50K đến 50TR, mua sắm trong Shop Tiên Ngọc (vũ khí, linh thú, lượt quay) và hiển thị bảng xếp hạng Top Ủng Hộ Tháng tại spawn.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chế độ áp dụng xu (apply.mode): sử dụng PLAYERPOINTS_API để cộng trực tiếp xu vào PlayerPoints thay vì chạy lệnh console, hỗ trợ cộng khi người chơi offline (require-online: false). Lệnh dự phòng khai báo là /points give {player} {amount}, confirm-command đang để trống.
- Hệ số và công thức quy đổi (apply): multiplier đặt là 1.0; khai báo 5 công thức gồm money ({multiplied} * 100), points ({multiplied} * 0.5), tax ({multiplied} * 0.1), after_tax ({multiplied} * 0.9) và newyear ({multiplied} * 2.0). Danh sách multi-command đang để comment chưa kích hoạt.
- Cơ chế Polling và đồng bộ MySQL: bật polling (enabled: true) với chu kỳ 100 ticks (khoảng 5 giây) và kích thước lô batch-size: 25 giao dịch mỗi lượt. Kết nối MySQL tới host 11.11.11.20 cổng 3306, database s49_topup qua HikariCP (poolName: LeDatChuyenXuBackendPool, minimumIdle: 3, maximumPoolSize: 10, connectionTimeout: 10000ms, validationTimeout: 5000ms, idleTimeout: 600000ms, maxLifetime: 1800000ms, keepaliveTime: 300000ms, testQuery: SELECT 1).
- An toàn giao dịch và tự động tạm dừng (safety): thử lại tối đa 5 lần (retry-max: 5, backoff-seconds tham khảo [5, 10, 20, 40, 60]), tự đánh dấu EXPIRED nếu giao dịch PENDING quá 4320 phút (3 ngày), tắt tự hoàn tiền (refund-on-fail: false). Tự tạm dừng polling sau 10 lỗi liên tiếp và tự chạy lại sau 300 giây (5 phút).
- Thông báo và định dạng (general, logging, messages, webhook): sử dụng định dạng minimessage, prefix rỗng, log mức INFO (tắt show-sql và include-stacktrace). Toàn bộ thông báo applied, failed, stats, paused, resumed đang cấu hình tiếng Việt. Discord/Slack webhook đang tắt (enabled: false, url rỗng), dù có cấu hình sẵn sự kiện APPLIED và FAILED.
- PlaceholderAPI Expansion (Backend v2): cung cấp các nhóm placeholder %chuyenxu_backend_server%, %chuyenxu_backend_agent%, bộ đếm trạng thái TX (pending, claimed, applied, failed, expired, cancelled, processable, total_tx theo all-time, today, weekly, monthly), tổng lượng xu (amount_applied, amount_pending và bản _formatted), thông số agent (agent_claimed, agent_today, last_applied), bảng xếp hạng top nhận xu (%chuyenxu_backend_top_<rank>_name%, _amount, bản _weekly và _monthly) và thông số cấu hình (polling_enabled, batch_size, retry_max, require_online). Thiết lập placeholders: top-within-days: 0, default-name: N/A, default-amount: 0.

## 4. Lệnh & Quyền Chính
- Không thể trích xuất danh sách lệnh và permission từ tệp LeDatChuyenXuBackend-0.4.3.jar do lỗi đọc descriptor (unpack requires a buffer of 32 bytes), và thư mục plugin chỉ có duy nhất config.yml.
- Trong cấu hình hiện tại có tham chiếu lệnh thực thi dự phòng /points give {player} {amount} (thuộc PlayerPoints), và hologram bảng top tại spawn có hướng dẫn người chơi dùng lệnh /napthe để ủng hộ server.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Plugin LeDatChuyenXuBackend không trực tiếp định nghĩa vật phẩm, rương quà, quái hay thế giới trong config.yml, mà cấp tiền tệ Tiên Ngọc (qua PlayerPoints) và placeholder cho các menu zMenu cùng hologram tại spawn.
- Quy đổi hiển thị trong zMenu (patterns/mocnap-claim-layout.yml): 10.000đ = 10 xu = 10 Tiên Ngọc.
- Menu Nạp Lần Đầu (zMenu/inventories/NAPLANDAU.yml): kiểm tra %chuyenxu_backend_my_total_amount% với điều kiện tổng nạp >= 20 xu, phần thưởng liệt kê gồm Thanh Mộc Kiếm (+14 ATK), Linh Thú Tinh Hà Điểu (RARE, tự săn -18% chu kỳ, EXP +15%), 50 Tiên Ngọc, 15 Thiên Cơ Lệnh (dùng quay Cầu Duyên) và Thanh Phong Kiếm.
- Menu Duy Trì Nạp (zMenu/inventories/DUYTRINAP.yml): kiểm tra %chuyenxu_backend_my_amount_today% với mức >= 50 xu mỗi ngày và %chuyenxu_backend_my_total_amount%, mốc Hôm Nay thưởng 50.000 Ngân Lượng, 15 Tiên Ngọc và 8x Tinh Thạch Lò Rèn.
- Hệ thống Shop Tiên Ngọc và Mốc Nạp (zMenu): shopdonate_hub.yml (hiển thị %playerpoints_points% và %chuyenxu_backend_my_total_amount%, mở shopdonate_weapons.yml, shopdonate_pets.yml, shopdonate_rolls.yml và nhắc lệnh /tt tienngoc), cùng bộ 20 mốc nạp tích lũy từ 50K đến 50TR trong MOCNAP/mocnap_premium_designer.yml (các tệp chi tiết từ 50k, 100k, 200k, 500k, 1tr đến 50tr) và patterns/mocnap*.yml.
- Hologram Top Ủng Hộ Tháng (FancyHolograms/holograms.yml): hiển thị Top 1 đến Top 10 bằng %chuyenxu_backend_top_1_name_monthly% đến %chuyenxu_backend_top_10_name_monthly% và %chuyenxu_backend_top_1_amount_formatted_monthly% đến %chuyenxu_backend_top_10_amount_formatted_monthly%.

## 6. Liên Kết Hệ Sinh Thái Plugin
- PlayerPoints: tích hợp trực tiếp qua PLAYERPOINTS_API để cộng Tiên Ngọc khi giao dịch được áp dụng, kể cả khi người chơi đang offline.
- PlaceholderAPI: xuất hệ thống placeholder %chuyenxu_backend_*% cho menu và hologram đọc trực tiếp.
- zMenu: sử dụng dữ liệu %chuyenxu_backend_my_total_amount%, %chuyenxu_backend_my_amount_today%, %chuyenxu_backend_my_amount_weekly%, %chuyenxu_backend_my_amount_monthly%, %chuyenxu_backend_my_total_tx%, %chuyenxu_backend_server%, %chuyenxu_backend_agent% trong 30 tệp menu và pattern (NAPLANDAU, DUYTRINAP, shopdonate_hub, shopdonate_weapons, shopdonate_pets, shopdonate_rolls, bộ MOCNAP).
- FancyHolograms: hiển thị bảng xếp hạng Top Ủng Hộ Tháng (10 hạng) từ placeholder %chuyenxu_backend_top_<1..10>_*_monthly%.
- LeDatFunnel: bật hook ledat-chuyenxu: true và ghi nhận nguồn nạp trả phí topup:chuyenxu trong phân tích kinh tế người chơi.
- LeDatPlatform: cấu hình luồng xử lý riêng ledat_chuyenxu ở mức ưu tiên critical (max-queued-tasks: 4096, drop-when-full: false, hot-write-warn-threshold: 500, hot-write-throttle-threshold: 2000).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Trùng lặp khóa YAML trong config.yml: dưới mục apply, hai khóa multiplier và formulas (cùng khối comment Multi-Command) bị lặp nguyên văn 2 lần (dòng 111-145 và dòng 147-181). Điều này dễ gây nhầm lẫn khi vận hành nếu admin sửa ở khối trên nhưng parser lại ghi đè bằng khối dưới.
- Thiếu thông tin JAR descriptor: công cụ audit báo lỗi unpack requires a buffer of 32 bytes khi đọc LeDatChuyenXuBackend-0.4.3.jar (kích thước 4.794.640 bytes), nên chưa kiểm chứng được plugin.yml/paper-plugin.yml, thư viện đóng gói, lệnh nội bộ, quyền admin và mức độ tương thích Folia/Purpur trong bytecode.
- Rủi ro đồng bộ offline với PlayerPoints: cấu hình đặt require-online: false và dùng PLAYERPOINTS_API. Nếu PlayerPoints trên cụm Tu Tiên không dùng chung cơ sở dữ liệu hoặc cache không đồng bộ chuẩn khi người chơi đang ở cụm khác hoặc vừa đăng nhập, có thể xảy ra sai lệch hoặc trễ hiển thị số dư.
- Lệnh dự phòng có dấu gạch chéo đầu: apply.command đang đặt là /points give {player} {amount}. Nếu sau này chuyển mode sang COMMAND để chạy qua console, một số phiên bản Bukkit/Spigot sẽ không nhận lệnh có dấu / ở đầu.
- Chưa bật cảnh báo và hoàn tiền tự động: webhook.enabled đang là false (url rỗng) nên khi polling bị auto-pause do 10 lỗi liên tiếp hoặc có giao dịch FAILED, quản trị viên sẽ không nhận cảnh báo tức thì qua Discord/Slack. Ngoài ra refund-on-fail: false đòi hỏi lobby hoặc admin phải đối soát thủ công khi giao dịch quá hạn 3 ngày (EXPIRED) hoặc thất bại.
- Bảo mật kết nối MySQL và chuỗi cấu hình cũ: JDBC đang dùng useSSL=false và allowPublicKeyRetrieval=true tới 11.11.11.20:3306 (an toàn chỉ khi mạng nội bộ được cô lập). Trong config.yml còn tồn tại tiền tố thương hiệu cũ LeDat, chuỗi tiếng Việt hardcoded trong phần messages/webhook và ký tự biểu tượng Unicode trong cấu hình.
