# Kênh Báo Cáo Plugin: TurtleAC (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtleac`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleAC.jar`
- **Nhóm chức năng**: Anti-Cheat và Bảo Mật Server
- **Trạng thái**: ĐÃ PHÂN TÍCH XONG (CẦN XỬ LÝ DUNG LƯỢNG ML VÀ CẤU HÌNH CHẾ ĐỘ XỬ PHẠT)

## 1. Vai Trò & Tóm Tắt
TurtleAC là plugin Anti-Cheat tùy chỉnh của server TuTien Skyblock (Purpur 1.21.11). Hiện tại plugin chỉ thực thi chặn và kick với module Nuker, trong khi 21 check PvP, Mace, Elytra, Movement và Raytrace đang chạy ở chế độ chỉ ghi nhận điểm VL cho hệ thống ML Shadow Logging (không chặn, không kick, không gửi cảnh báo admin). Ngoài ra, thư mục dữ liệu ML của plugin đang chiếm hơn 140 GB dung lượng đĩa.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleAC đóng vai trò là plugin chống gian lận (Anti-Cheat) tùy chỉnh cho cụm TuTien Skyblock trên nền Purpur 1.21.11. Nhiệm vụ thực tế hiện tại của plugin chia làm hai phần rõ rệt: (1) chặn và kick trực tiếp các hành vi đào block tốc độ cao hoặc Nuker trong các khu vực đảo và mỏ (kể cả mẫu đào tự động tinh vi, đã tinh chỉnh riêng cho người chơi đứng yên đào kiểu BoxMine), và (2) thu thập dữ liệu hành vi gói tin ở chế độ quan sát (Shadow Logging) cho 21 loại check PvP, Mace, Elytra, Di chuyển và Tương tác để phục vụ đánh giá hoặc huấn luyện mô hình ML về sau mà không gây kick nhầm trong lúc chơi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kiểm tra Nuker cấp độ packet (nuker, đang BẬT): giới hạn tối đa 25 gói tin đào block mỗi giây (check-window-ms: 1000), lệch góc nhìn tối đa 90.0 độ, đào cùng một vị trí tối đa 5 lần trong 5000ms. Đạt ngưỡng 20 VL sẽ hủy gói tin đào (cancel-on-flag: true), đóng băng đào 3000ms (3 giây) và giảm 1 VL mỗi giây.
- Phát hiện mẫu đào Nuker giả lập hợp lệ (nuker.legit-pattern, đang BẬT): phân tích cửa sổ 30 lần phá vỡ gần nhất (tối thiểu 24 lần), yêu cầu 3 cửa sổ liên tiếp khi di chuyển hoặc 6 cửa sổ khi đứng yên (được nới lỏng cho người chơi đào BoxMine đứng yên), ngưỡng tỷ lệ gần nhất 0.75, thứ tự trục Y 0.8, lặp lại 0.65, đứng yên 0.92, và kiểm tra phân bố vùng đào rộng tối thiểu 6x6x4 block.
- Xử phạt Kick và chống vào lại sớm (kick, đang BẬT): kick người chơi khi đạt 20 VL, kick ngay lập tức nếu vượt quá 22 gói tin mỗi giây (max-pps-kick: 22), và nếu người chơi bị kick quay lại trong vòng 60 giây (rejoin-window-seconds: 60) sẽ bị dịch chuyển về spawn.
- Cảnh báo Admin (alert, đang TẮT): enabled: false, cooldown-ms: 10000. Khi tắt, admin có quyền turtleac.alert không nhận được tin nhắn cảnh báo trong game.
- Kiểm tra chống hack Mace và Elytra PvP (checks.mace-*, 4 check đều đang BẬT nhưng chỉ ghi nhận, không chặn và không kick): mace-silent-swap (max VL 9), mace-smash (max VL 11, +2 VL), mace-auto-firework (max VL 9), mace-elytra-aim (max VL 11).
- Kiểm tra Combat (checks.combat-*): combat-reach đang TẮT (max VL 9); 4 check còn lại đang BẬT ở chế độ quan sát (cancel: false, kick: false, punish-command rỗng) gồm combat-hitbox (max VL 11), combat-rotation (max VL 14), combat-criticals (max VL 11), combat-autoclicker (max VL 11).
- Kiểm tra Di chuyển, Tương tác và Túi đồ (checks.movement-*, player-*, interaction-*): 13 check đang BẬT ở chế độ quan sát (không chặn, không kick, không lệnh phạt) gồm movement-speed (VL 16), movement-flight (VL 13), movement-nofall (VL 13), movement-noslow (VL 16), movement-blink (VL 11), movement-phase (VL 11, +2 VL), movement-elytra-flight (VL 11, max-level-hspeed 1.0, level-vdelta -0.15, min-streak 6), movement-wind-jump (VL 11, tolerance 1.3, min-launches 3 trong 4000ms), movement-trident-boost (VL 8, +2 VL), player-elytra-swap (VL 11, human-floor-ms 150, min-consecutive 3), player-elytra-replace (VL 8, độ bền <= 12.0%, phản xạ < 120ms), movement-timer (VL 20, ngưỡng vượt thời gian thực 120ms), interaction-raytrace (VL 13).
- Các check thử nghiệm hoặc mô phỏng vật lý đang TẮT (enabled: false): world-breakspeed (max VL 10, ghi chú chưa nối xong logic thời gian đào và độ cứng block), movement-physics (VL 16, strategy: CAREFUL), movement-hspeed (VL 16), movement-worldclip (VL 20, penetration-threshold: 0.3), velocity-antikb (VL 17, min-taken-ratio-scale: 1.0).
- Ghi dữ liệu huấn luyện ML Shadow Logging (ml, đang BẬT): server-id: default, thu thập vector đặc trưng gói tin của người chơi mỗi 2000ms (buffer tối đa 256 mẫu mỗi người chơi mỗi tín hiệu), mã hóa UUID bằng SHA-256 có salt riêng và ghi ra file NDJSON theo ngày trong thư mục ml/shadow/YYYY-MM-DD.ndjson. Phần upload lên cloud (ml.upload) đang để trống URL và API key nên không gửi dữ liệu ra ngoài.
- Các module phụ trợ đang TẮT: duplicate-name (tắt ngày 2026-07-02 do báo nhầm giữa người chơi thật có đuôi số khác nhau như thien1705 và Thien1905), discord-verify (tắt, dùng placeholder %signlink_linked%, bypass-op: true), fly-disable (tắt), anti-spam (tắt công tắc tổng dù nhánh duplicate đang bật bên trong), cobweb-block (tắt).

## 4. Lệnh & Quyền Chính
- Không đọc được plugin.yml từ TurtleAC.jar do lỗi trích xuất ("unpack requires a buffer of 32 bytes"), nên danh sách đầy đủ lệnh và quyền từ descriptor bị thiếu.
- Lệnh ghi nhận trong config.yml: /turtleac debug (bật hoặc tắt chế độ debug ghi log chi tiết ra console).
- Chức năng lệnh gián tiếp qua messages.yml: có thông báo reload config/messages và reset điểm vi phạm (VL) của người chơi (chưa xác minh được cú pháp subcommand chính xác từ hai file cấu hình).
- Quyền ghi nhận trong config.yml: turtleac.alert (nhận thông báo cảnh báo khi người chơi bị gắn cờ).
- Quyền ghi nhận trong LeDatClone-Backend/config/integrations.yml: turtleac.bypass (quyền miễn kiểm tra anti-cheat).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có menu GUI, rương (crate), shop hay quái vật vì đây là plugin Anti-Cheat.
- Trang bị và vật phẩm được giám sát hành vi trong gameplay: Mace (chùy - mace-silent-swap, mace-smash), Elytra (cánh cứng - mace-elytra-aim, movement-elytra-flight, player-elytra-swap, player-elytra-replace), Firework (pháo hoa - mace-auto-firework, mace-smash), Chestplate (áo giáp ngực - player-elytra-swap), Wind Charge (cầu gió - movement-wind-jump), Trident có Riptide (đinh ba - movement-trident-boost), và Cobweb (mạng nhện - cobweb-block, đang tắt).
- Tên thế giới được tham chiếu trong config.yml: SuperiorWorld (trong fly-disable.blacklist-worlds), world và world_nether (trong cobweb-block.worlds).
- Lệnh xử phạt mẫu cấu hình trong anti-spam (hiện đang tắt): "mute %player% Bot Spam 1h" và "mute %player% Spam 1h".

## 6. Liên Kết Hệ Sinh Thái Plugin
- SuperiorSkyblock2: xuất hiện thế giới SuperiorWorld trong fly-disable.blacklist-worlds để giữ quyền bay trên đảo nếu tính năng tắt fly theo thế giới được bật.
- PlaceholderAPI và LeDatSignLink: cấu hình discord-verify sử dụng placeholder %signlink_linked% (hiện đang tắt; cơ chế fail-open cho phép vào server nếu thiếu plugin).
- LeDatClone-Backend: trong plugins/LeDatClone-Backend/config/integrations.yml (mục external-awareness.extra-exempt-permissions) có khai báo quyền miễn trừ turtleac.bypass.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro nghiêm trọng về dung lượng đĩa và I/O: thư mục plugins/TurtleAC hiện có 81 file với tổng dung lượng 151,097,407,824 bytes (khoảng 140.72 GB), trong đó có 79 file .ndjson từ tính năng ml.file-sink (ghi mỗi 2000ms cho tất cả người chơi online). Nếu không xóa hoặc xoay vòng file cũ, server có nguy cơ đầy ổ cứng và giảm hiệu năng I/O.
- Hầu hết check chống hack không hề bảo vệ gameplay: toàn bộ 21 check PvP, Mace, Elytra, Speed, Flight, Phase, Blink, Timer, Raytrace đang bật nhưng đều để cancel: false, kick: false, punish-command rỗng và alert.enabled: false. Như vậy hacker dùng KillAura, Hitbox, Criticals, Speed, Fly, Phase, MaceSwap không bị chặn và admin cũng không nhận được bất kỳ thông báo nào.
- Xung đột ngưỡng giữa PPS Kick và Nuker check: kick.max-pps-kick đang đặt là 22 gói tin mỗi giây, thấp hơn nuker.max-packets-per-second là 25. Người chơi đào nhanh hoặc lag mạng đạt 23-24 PPS sẽ bị kick thẳng vì PPS cao trước khi bộ đếm Nuker (ngưỡng 25 PPS và 20 VL) kịp kích hoạt chức năng đóng băng đào 3 giây.
- Ngôn ngữ thông báo không đồng nhất: trong messages.yml, hầu hết thông báo là tiếng Anh nhưng khóa discord-verify-kick vẫn còn tiếng Việt ("Bạn cần liên kết Discord trước khi vào server!..."), cần chuẩn hóa lại nếu bật tính năng này.
- Dấu vết jar và quy trình kiểm tra: TurtleAC.jar (5,535,023 bytes) bị lỗi đọc metadata ("unpack requires a buffer of 32 bytes") nên không xác minh được phiên bản, main class hay plugin.yml; ngoài ra config vẫn còn tên cũ LeDatSignLink trong discord-verify và cấu hình trong LeDatClone-Backend vẫn tham chiếu quyền turtleac.bypass.
- Khuyến nghị hành động: (1) Dọn dẹp hoặc nén/xoay vòng 79 file .ndjson trong plugins/TurtleAC/ml/shadow để giải phóng hơn 140 GB ổ cứng, hoặc tắt ml.enabled: false nếu không cần thu thập dữ liệu ML; (2) Bật alert.enabled: true để admin theo dõi được các cờ vi phạm; (3) Rà soát và bật cancel/kick cho các check ít báo nhầm như movement-trident-boost, combat-criticals, movement-phase, movement-elytra-flight; (4) Điều chỉnh lại kick.max-pps-kick cao hơn hoặc bằng nuker.max-packets-per-second để tránh kick sớm người chơi lag.
