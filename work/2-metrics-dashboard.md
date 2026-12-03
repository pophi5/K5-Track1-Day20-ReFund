# Chặng 2 · Đo và dựng dashboard

## Bộ metric (Bước 1)

| # | Metric | Định nghĩa | Tính từ file và cột nào | Output hay outcome | Vì sao chọn |
|---|---|---|---|---|---|
| 1 | **Tỷ lệ xem hết video (≥80%)** *(North Star / Tính năng Video)* | Tỷ lệ cặp `(ma_hv, video)` có tổng độ dài các đoạn đã phát (sau khi **khử trùng lặp** đoạn xem lại) đạt ≥ 80% `do_dai_giay` | `04_video_events.csv` (`ma_hv`, `video`, `cac_doan_da_xem`), nối `03_videos.csv` (`do_dai_giay`) | **Outcome** | Gần nhất với giá trị "tiếp nhận trọn vẹn bài giảng trước buổi lớp"; tránh ảo giác từ `video_opened` hay tua tới `video_ended`. |
| 2 | **Tỷ lệ kích hoạt trong 7 ngày** *(Activation / Chỉ báo sớm)* | Tỷ lệ người học hoạt động hoàn thành ≥ 1 video (≥80% không trùng) trong vòng 7 ngày kể từ lần hoạt động đầu tiên | `02_app_sessions.csv`, `04_video_events.csv`, `05_tutor_chat.csv` (`thoi_diem_vn`, `cac_doan_da_xem`), `03_videos.csv` (`do_dai_giay`) | **Outcome** | Nhích sớm trước Retention; dùng mốc hoạt động đầu tiên thay vì `ngay_tao_tai_khoan` (vì tài khoản được nhập hàng loạt). |
| 3 | **Tỷ lệ giữ chân Tuần 1 (W1 Retention)** *(Retention)* | Tỷ lệ người học hoạt động (đủ kỳ đo) quay lại có ít nhất 1 hành vi học tập trong tuần tiếp theo (ngày thứ 7–13 kể từ ngày hoạt động đầu tiên) | `02_app_sessions.csv`, `04_video_events.csv`, `05_tutor_chat.csv`, `08_notebook_events.csv` (`ma_hv`, `thoi_diem_vn`) | **Outcome** | Khớp với nhịp tự nhiên theo tuần/buổi học ở Chặng 1; đo xem người học có thật sự duy trì thói quen chuẩn bị bài không. |
| 4 | **Số ngày hoạt động trung bình & Độ rộng tính năng** *(Engagement)* | Số ngày khác nhau có hành vi học tập của mỗi người hoạt động (tần suất) và tỷ lệ người dùng ≥ 2/3 tính năng (độ rộng) | `02`, `04`, `05`, `07`, `08` (`ma_hv`, `thoi_diem_vn`) | **Output** (hành vi) | Đếm theo ngày khác nhau tránh sai số do mở tab cả ngày; độ rộng cho biết AI/Sổ có đi kèm xem video không. |
| 5 | **Tỷ lệ người học tự hỏi Trợ giảng AI** *(Tính năng AI)* | Tỷ lệ người hoạt động có ít nhất 1 tin **tự viết** (loại bỏ 2 mẫu câu bấm nút tự điền) gửi Snoop hoặc bạn học AI | `05_tutor_chat.csv` (`ma_hv`, `cau_hoc_vien_viet`, `thoi_diem_vn`) | **Output** | Đo mức độ chủ động tìm tới AI; tách tin bấm nút để không thổi phồng số người dùng AI thật sự (độ sâu sẽ gắn nhãn ở Chặng 3). |
| 6 | **Tỷ lệ viết Sổ hiểu bài** *(Tính năng Sổ hiểu bài)* | Tỷ lệ người hoạt động **từ 17/11/2026** viết ít nhất 1 ý chính trong Sổ hiểu bài (và tỷ lệ sửa lại ≥ 2 lần sau nhận xét) | `07_notebook_entries.csv` (`ma_hv`, `so_lan_nho_nhan_xet`, `tao_luc_vn`), `08_notebook_events.csv` (`su_kien`) | **Outcome** | Viết lại bằng lời mình và sửa sau nhận xét là dấu hiệu mạnh nhất cho thấy người học kiểm chứng độ hiểu bài. |
| 7 | **Độ trễ phản hồi AI (P90)** *(Chỉ số canh chừng)* | Phân vị thứ 90 thời gian AI trả lời (`do_tre_ms`) trên các tin chat hợp lệ | `05_tutor_chat.csv` (`do_tre_ms`, `thoi_diem_vn`) | **Guardrail** | Nếu đẩy mạnh dùng AI mà độ trễ tăng cao, trải nghiệm học sẽ gãy và người học bỏ hỏi. |
| 8 | **Tỷ lệ tin bấm nút tự điền & Tỷ lệ tua qua câu hỏi** *(Chỉ số canh chừng)* | % tin chat là câu tự điền khi bấm nút trên tổng tin chat; và % cặp video có `tua_qua_cau_hoi = 1` | `05_tutor_chat.csv` (`cau_hoc_vien_viet`), `04_video_events.csv` (`tua_qua_cau_hoi`) | **Guardrail** | Canh chừng việc "ép KPI": nếu tăng mạnh bấm nút gợi ý hoặc người học tua bỏ qua câu hỏi thì số lượt dùng tăng nhưng không học thật. |

**Activation:**
- **Sự kiện bắt đầu:** Ngày đầu tiên người học có dấu vết hoạt động trên app (từ 06/10/2026 trở đi — không dùng `ngay_tao_tai_khoan` vì hơn 2.000 tài khoản được nhập hàng loạt ngày 10/09 và 05/11).
- **Sự kiện activation:** Xem hết ít nhất 1 video bài giảng (đạt ≥ 80% thời lượng duy nhất, không tính trùng đoạn xem lại).
- **Khung thời gian:** Trong vòng **7 ngày** kể từ ngày hoạt động đầu tiên.

**Retention (6 thành phần):**
1. **Ai:** Người học thật sau khi lọc N1 (loại `dev`, `labcoach-k3`, `(không ghi)`) có hoạt động từ 06/10/2026.
2. **Mốc bắt đầu:** Ngày hoạt động đầu tiên của từng người học (`D0`).
3. **Hành vi tính là quay lại:** Có ít nhất 1 dấu vết hoạt động (mở app, xem video, nhắn AI, hoặc mở/viết Sổ) trong cửa sổ tuần tiếp theo.
4. **Nhịp:** **Theo tuần** (khớp với nhịp học 2–3 buổi/tuần ở Chặng 1).
5. **Kỳ đo:** **Tuần 1 (W1: ngày 7–13 kể từ `D0`)** và đối chiếu thêm Tuần 2 (W2: ngày 14–20).
6. **Mẫu số:** Tổng số người học thật có `D0 ≤ 23/11/2026` (để đảm bảo ai cũng có đủ 13 ngày quan sát trước hạn xuất data 30/11 — gồm **534** người cho W1; với W2 là `D0 ≤ 16/11` gồm **515** người).

**North Star:** Tỷ lệ xem hết video thực sự (≥ 80% không trùng) · **Chỉ báo sớm:** Tỷ lệ kích hoạt trong 7 ngày (Activation Rate) · **Chỉ số canh chừng:** Độ trễ AI (P90) và Tỷ lệ tin bấm nút tự điền / tua qua câu hỏi.

---

## Ba giả thuyết
1. **Giả thuyết 1 (AI & Video/Retention):** Người học có tự đặt câu hỏi với Trợ giảng AI thì có tỷ lệ xem hết video và tỷ lệ giữ chân Tuần 1 cao hơn người không dùng AI, vì họ được tháo gỡ chỗ vướng ngay trong lúc xem nên không bỏ dở bài.
2. **Giả thuyết 2 (Hành vi xem lướt):** Người học tua vượt qua câu hỏi bật lên giữa video (`tua_qua_cau_hoi = 1`) thì có tỷ lệ xem hết video thấp hơn người không tua qua câu hỏi, vì đó là dấu hiệu xem lướt đối phó thay vì học thật.
3. **Giả thuyết 3 (Sổ hiểu bài & Học sâu):** Người học không chỉ mở mà thực sự viết và sửa lại ý trong Sổ hiểu bài sau nhận xét của Snoop thì có mức độ gắn bó (số ngày học, quay lại tuần sau) cao hơn nhóm chỉ mở xem, vì họ trải nghiệm trọn vẹn giá trị tự kiểm chứng hiểu bài.

---

## Lọc tài khoản (Bước 2)
- **Dựa vào cột `nhom_lop`, `ngay_tao_tai_khoan` trong `01_learners.csv` và hành vi trong `02`, `04`, `05`, `07`, `08`**, chúng tôi lọc bỏ **79 tài khoản** (3,7% tổng tài khoản):
  1. **`dev` (5 tài khoản):** Tài khoản lập trình viên/nội bộ (tạo ngày `10/09` và `14/09`). Chỉ riêng 2 tài khoản `HV11B9E8` và `HV3A97C8` đã tạo ra **134 tin chat** (6,1% toàn bộ log chat!), **203 lượt sự kiện phiên** và **1.180 sự kiện video** — hành vi thử nghiệm hoàn toàn khác người học.
  2. **`labcoach-k3` (21 tài khoản):** Tài khoản đội ngũ hỗ trợ/coach (0 tài khoản hoạt động), không phải đối tượng học viên.
  3. **`(không ghi)` (53 tài khoản):** Không thuộc lớp học nào; gồm 47 tài khoản tạo lẻ ngày `15/09` (ngay trước khi mở log chat 16/09 — đợt UAT/pilot) và 6 tài khoản tạo lẻ vào đúng các mốc kiểm thử (`13/10`, `17/11` đúng ngày ra mắt Sổ hiểu bài, `26/11`, `29/11`) với các câu chat mang tính kiểm tra hệ thống (`T00523`, `T01651`).
- **Giữ lại 2.036 tài khoản người học thật** thuộc 6 nhóm lớp nhập danh sách hàng loạt (`AI20K Level 3-4`: 721, `AI20K Level 2`: 362, `3A`: 329, `3B`: 328, `2A`: 148, `2B`: 148). Lưu ý: nhóm `2A` (0 hoạt động), `2B` (1 hoạt động) và `AI20K Level 2` (17 hoạt động) là **lớp thật nhưng chưa dùng app**, không phải tài khoản test; tổng cộng có **1.362 / 2.036 (66,9%)** tài khoản học viên chưa từng có dấu vết hoạt động nào.
- **Số chính đổi bao nhiêu sau khi lọc 79 tài khoản:**
  - Tổng tài khoản: `2.115` → **`2.036`** (-79)
  - Tài khoản từng hoạt động (toàn kỳ): `686` → **`674`** (-12)
  - Tổng tin nhắn chat (`05_tutor_chat.csv`): `2.213` → **`2.049`** (-164 tin, tức **-7,4%** lượng chat)
  - Số người từng chat: `299` → **`291`** (-8)

---

## Năm ngã rẽ (Bước 3)

| # | Ngã rẽ | Phương án chọn | Số | Phương án bỏ | Số | Vì sao chọn |
|---|---|---|---|---|---|---|
| **N1** | **Lọc tài khoản** | Lọc chặt: bỏ `dev` (5) + `labcoach-k3` (21) + `(không ghi)` (53) = bỏ 79 TK | **2.036** TK thật · **2.049** tin chat | Lọc lỏng: chỉ bỏ `dev` + `labcoach-k3`, giữ `(không ghi)` (bỏ 26 TK) | **2.089** TK · **2.079** tin chat *(chưa lọc: 2.115 TK / 2.213 tin)* | Nhóm `(không ghi)` tạo ngoài đợt nhập danh sách lớp, rơi đúng ngày UAT (15/09) và ngày ra mắt Sổ (17/11), có tin thử nghiệm (`T00523`, `T01651`). Bỏ ra giúp dữ liệu sạch người học thật. |
| **N2** | **Ai là người hoạt động, trong khoảng thời gian nào** | Có ≥ 1 dấu vết ở bất kỳ file hành vi nào (`02, 04, 05, 06, 07, 08`) trong khoảng **06/10 – 30/11/2026** (khi các file chính `02, 04, 05` cùng ghi) | **589** người hoạt động (06/10–30/11) | (a) Tính toàn bộ từ 16/09–30/11; hoặc (b) Chỉ tính người có `session_started` ở file 02 | (a) **674** người toàn kỳ · (b) **601** người có file 02 *(có **73** người chỉ có chat trước 25/09 mà không có file 02)* | Các file bắt đầu ghi lệch ngày (`05` từ 16/09, `02` từ 25/09, `04` từ 06/10). Nếu lấy mẫu số toàn kỳ 674 để chia cho tỷ lệ video (ghi từ 06/10) thì tử số và mẫu số lệch thời gian; chọn cửa sổ chung **06/10–30/11** đảm bảo so sánh công bằng. |
| **N3** | **Thế nào là "xem hết" (và một lượt xem là gì)** | Đơn vị: cặp **`ma_hv × video`** (loại 6 video thiếu độ dài → 4.931 cặp). Luật: hợp (merge) các đoạn `cac_doan_da_xem` **không tính trùng** ≥ **80%** `do_dai_giay` | **42,5%** (2.095 / 4.931 cặp) · Theo người: **35,6%** (208 / 584 HV xem video) | (a) Dùng sự kiện `video_ended` trên cặp HV×video; (b) `video_ended` / tổng lượt `video_opened`; (c) Cộng thô đoạn xem không khử trùng ≥ 80% | (a) **40,1%** (1.977/4.931) · (b) **23,0%** (2.225/9.661) · (c) **43,4%** (2.140/4.931, có **948 cặp >100%**) | 1 người có thể mở 1 video nhiều lần nên đơn vị chuẩn là cặp `ma_hv × video`. Dùng `video_ended` bỏ sót **205 cặp** đã xem ≥80% nhưng tắt trước phần kết, đồng thời bị đánh lừa bởi **87 cặp** tua thẳng tới cuối để sinh `video_ended` dù xem <80%. Cộng thô gây ảo >100% ở 948 cặp. |
| **N4** | **Ai dùng Sổ hiểu bài & mẫu số** | Tử số: **viết ≥ 1 ý chính** (`07_notebook_entries.csv`). Mẫu số: người học hoạt động **từ ngày ra mắt 17/11/2026** | **8,0%** (25 / 314 HV hoạt động từ 17/11) *(đã viết thì 64% = 16/25 quay lại sửa ≥2 lần)* | (a) Tính người chỉ mở tab (`so_hieu_bai_opened`); (b) Chia cho toàn bộ 2.036 TK hoặc 674 HV toàn kỳ | (a) **36,0%** (113 / 314 mở tab) · (b) **1,23%** (25/2.036) hoặc **3,7%** (25/674) | Sổ ra mắt 17/11 nên chia cho người hoạt động trước đó là không công bằng. Mở tab rồi đóng ngay không tạo giá trị; phải viết ít nhất 1 ý mới khớp Core Action của Sổ. |
| **N5** | **Thế nào là "quay lại"** | Đếm **số ngày hoạt động khác nhau** (≥ 2 ngày khác nhau; và cho Retention là quay lại ở **Tuần 1: ngày 7–13** với mẫu đủ kỳ đo `D0 ≤ 23/11`) | **67,9%** có ≥2 ngày hoạt động (400/589) · **W1 Retention: 33,5%** (179/534) | Đếm số phiên `session_started ≥ 2` trong `02_app_sessions.csv` | **55,5%** (327 / 589 có ≥2 `session_started`) | Nếu người học mở app để tab suốt nhiều ngày thì `session_started` không tăng thêm (dẫn tới thấp hơn 12,4 điểm % so với đếm ngày thật), hoặc ngược lại đóng/mở tab trong 5 phút lại sinh 2 phiên giả. Đếm ngày khác nhau & giữ chân theo tuần phản ánh đúng thói quen học. |

---

## Kiểm tay 10 cặp người × video (Bước 4)

**Kết quả: Khớp 8 / 10.**

| # | Cặp `ma_hv × video` (độ dài) | Tóm tắt dấu vết đọc tay trong `04_video_events.csv` | Luật ≥80% | Đọc tay | Khớp? |
|---|---|---|---|---|---|
| 1 | `HV6FEC1A` × `d26-r1-v01` (778,4s) | Mở `23:25:12`, chỉ **5 giây sau** (`23:25:17`) ghi `segs=0-778.4` và `video_ended` | Hết (100%) | **Chưa** | **Lệch** |
| 2 | `HV6FEC1A` × `d26-r1-v06` (845,2s) | Mở `23:25:20`, **ngay cùng giây** `23:25:20` ghi `segs=43.1-845.2` và `video_ended` | Hết (94,9%) | **Chưa** | **Lệch** |
| 3 | `HV63E517` × `d02-r2-v04` (185,5s) | Mở `09:20:04`, xem liên tục 3 chặng `0-27.5`, `27.5-140.8`, `140.8-154.4` tới `09:26:13` (~6 phút thực), rời trước outro | Hết (83,2%) | Hết | Khớp |
| 4 | `HV1C4AF8` × `d04-r3-v02` (188,3s) | Mở `23:25:45`, xem `0-61.7`, tua qua 21s (`61.7→83`), xem tiếp `83-181.9` tới `23:27:40` | Hết (85,3%) | Hết | Khớp |
| 5 | `HV492A32` × `d04-v01-four-part-prompt` (462,4s) | Trong 17 giây tua liên tục `0→199.8` (`skipQ=1`), `194.1→380.2`, `380.5→462.4` (`skipQ=1`) để kích `video_ended` dù chỉ phát 4,1s | Chưa (0,9%) | Chưa | Khớp |
| 6 | `HVEFB0C8` × `d26-r1-v11` (387,8s) | Mở `20:05:22`, tua thẳng `0→337.4` rồi `308.4`, chỉ phát 79,4s cuối rồi `video_ended` | Chưa (20,5%) | Chưa | Khớp |
| 7 | `HVD29C27` × `d26-r1-v03` (550s) | Mở lặp 4 lần đoạn cuối `283-550` (cộng thô **121,7%** nhưng phần duy nhất chỉ 48,5%) | Chưa (48,5%) | Chưa | Khớp |
| 8 | `HVD29C27` × `d26-r1-v04` (628,2s) | Mở lặp 3 lần nửa sau `269.7-628.2` (cộng thô **122,4%** nhưng phần duy nhất chỉ 57,1%) | Chưa (57,1%) | Chưa | Khớp |
| 9 | `HV7449CD` × `d04-v01-four-part-prompt` (462,4s) | Mở 3 lần, tua `0→169.3` (`skipQ=1`), chuyển tab (`hidden`), 0s được phát | Chưa (0,0%) | Chưa | Khớp |
| 10 | `HV758042` × `d04-v01-four-part-prompt` (462,4s) | Mở rồi chuyển tab sau 3 giây (`hidden`), 0s được phát | Chưa (0,0%) | Chưa | Khớp |

**Phát hiện đắt giá từ 2 trường hợp lệch (#1, #2):** Dù luật khử trùng lặp đã bắt đúng 100% các ca tua nhanh (#5, #6) và xem lặp >100% (#7, #8), việc đọc tay phát hiện lỗi ghi log trình phát (player/resume sync bug) ở video `d26`: hệ thống flush cả đoạn `0-778.4s` chỉ trong **0–5 giây thời gian thực**! Vì vậy ở phiên bản luật nâng cao (v2), cần thêm điều kiện kiểm tra chéo: *thời gian thực giữa lúc mở và lúc flush phải tương xứng với độ dài đoạn phát (tối thiểu ≥ độ dài đoạn / tốc độ phát tối đa 2x)*.

---

## Đối chiếu với AI (Bước 4)

*(Ghi chú: Nhóm chạy kiểm chứng bằng cách đặt 2 câu hỏi ngắn gọn không nêu luật cho AI trên cùng bộ data gốc, sau đó đối chiếu với con số đã qua 5 ngã rẽ của nhóm.)*

**Câu hỏi 1:** *"Bao nhiêu % người học xem hết video?"*
- **Câu trả lời của AI (không nêu luật — cách tính mặc định):**
  > "Dựa trên `04_video_events.csv` (47.673 dòng) và `01_learners.csv` (2.115 tài khoản): có 213 tài khoản từng có sự kiện `video_ended`, tương đương **10,1%** tổng số tài khoản (213 / 2.115), hoặc **36,1%** trên tổng số 590 người từng mở video. Nếu tính theo lượt mở video, có 2.275 sự kiện `video_ended` trên 10.082 lượt `video_opened`, tương đương **22,6%**."
- **Số của chúng tôi:** **42,5%** theo cặp `ma_hv × video` đạt ≥80% độ dài duy nhất (2.095 / 4.931 cặp hợp lệ sau lọc N1); hoặc **35,6%** tính theo người (208 / 584 học viên thật có xem video).
- **Khác ở đâu, vì sao, bên nào đúng hơn:** AI mặc định (1) **không lọc 79 tài khoản test/UAT/nội bộ**; (2) **lấy sự kiện `video_ended`** làm tiêu chí mà không biết có 87 cặp tua tới cuối vẫn sinh `video_ended` và 205 cặp xem ≥80% nhưng tắt trước outro; (3) chia cho **2.115 tài khoản** (trong đó 67% chưa từng vào app) khiến tỷ lệ rớt xuống 10,1% gây hiểu sai nghiêm trọng. Cách của nhóm đúng hơn vì làm sạch đối tượng, đúng đơn vị phân tích và phản ánh đúng độ phủ nội dung thực tế.

**Câu hỏi 2:** *"Bao nhiêu % người học dùng trợ giảng AI?"*
- **Câu trả lời của AI (không nêu luật — cách tính mặc định):**
  > "Trong `05_tutor_chat.csv` có 299 mã người học (`ma_hv`) duy nhất trên tổng 2.115 tài khoản trong `01_learners.csv`, tương đương **14,1%** tổng số người học (hoặc **43,6%** trên 686 tài khoản từng có hoạt động trên hệ thống)."
- **Số của chúng tôi:** **29,9%** người hoạt động (06/10–30/11) **tự gõ câu hỏi** với AI (176 / 589); nếu tính cả người chỉ bấm nút gợi ý tự điền là **34,8%** (205 / 589).
- **Khác ở đâu, vì sao:** AI mặc định mắc 3 lỗi: (1) không lọc 8 tài khoản test/dev/`(không ghi)` đang chat (riêng 2 TK `dev` chiếm 134 tin); (2) cộng gộp **73 người chỉ có chat giai đoạn tháng 9** (trước khi log video mở ngày 06/10) vào cùng mẫu số không đồng bộ; (3) **không tách tin bấm nút gợi ý** (chiếm 25,6% tổng số tin) khỏi tin người học tự viết. Cách của nhóm cho sếp thấy đúng tỷ lệ người học chủ động dùng AI trong cùng một khung thời gian chuẩn.

---

## Dashboard (Bước 5)

**Ảnh dashboard:** [dashboard/dashboard.png](dashboard/dashboard.png) · **Nguồn:** [dashboard/dashboard.html](dashboard/dashboard.html) *(chỉ chứa số liệu đã tổng hợp, không có dữ liệu gốc hay chữ của người học)*

### A. Tổng quan (6 thẻ KPI)

| Thẻ | Con số | Định nghĩa | Mẫu số | Output hay outcome |
|---|---|---|---|---|
| **1. Kích hoạt trong 7 ngày** | **29,4%** | Tỷ lệ HV hoàn thành ≥ 1 video (≥80% không trùng) trong 7 ngày từ ngày hoạt động đầu | **589** HV hoạt động (06/10–30/11) | **Outcome** (Activation) |
| **2. Tỷ lệ xem hết video (≥80%)** | **42,5%** | Tỷ lệ cặp HV × video có độ phủ duy nhất ≥ 80% *(so với `video_ended`: 40,1%)* | **4.931** cặp HV × video hợp lệ | **Outcome** (North Star) |
| **3. Giữ chân Tuần 1 (W1)** | **33,5%** | Tỷ lệ HV quay lại vào ngày 7–13 từ lần đầu *(nhóm đã kích hoạt đạt **56,4%**)* | **534** HV đủ kỳ đo W1 (`D0 ≤ 23/11`) | **Outcome** (Retention) |
| **4. Tự hỏi Trợ giảng AI** | **29,9%** | Tỷ lệ HV có ≥ 1 tin tự viết cho AI *(tính cả bấm nút gợi ý: **34,8%** = 205/589)* | **589** HV hoạt động (06/10–30/11) | **Output** (Trợ giảng AI) |
| **5. Viết Sổ hiểu bài** | **8,0%** | Tỷ lệ HV viết ≥ 1 ý chính *(mở tab sổ: **36,0%** = 113/314 → rớt 78% ở bước viết)* | **314** HV hoạt động từ 17/11 | **Outcome** (Sổ hiểu bài) |
| **6. Canh chừng: Độ trễ P90 & Bấm nút** | **4,7s** · **25,6%** | P90 thời gian AI trả lời (P50: 2,4s) & % tin chat là câu tự điền từ nút bấm | **1.636** tin chat (06/10–30/11) | **Guardrail** |

### B. Theo tính năng
- **Video (`Biểu đồ 1 — Video Drop-off`):** Điểm rơi lớn nhất nằm ngay đoạn **0% → 10%**: **46,8%** lượt mở video (2.309 / 4.931 cặp) rời đi trước khi xem được 10% bài. Tuy nhiên, nếu người học vượt qua được mốc 10%, đường cong gần như phẳng — **80% số người vượt mốc 10% sẽ xem tới ≥ 80%** (42,5% / 53,2%).
- **Trợ giảng AI (`Biểu đồ 2 — Scatter vị trí hỏi`):** Lượng chat dồn cực mạnh vào **5 ngày học đầu** (riêng Day 1: 496 tin, Day 4: 208 tin, Day 3: 176 tin) và tập trung dày đặc ở **6–10 phút đầu** của video. Tin bấm nút tự điền chiếm **25,6%** tổng số tin, xen lẫn đều ở các ngày học đầu.
- **Sổ hiểu bài (`Biểu đồ 3 — Phễu hàng ngày 17/11–30/11`):** Trước 27/11 chỉ lác đác 4–10 người mở/ngày và 0–4 người viết. Đỉnh đột biến rơi vào **27/11** (**45 mở → 9 viết → 7 sửa ≥2 lần**). Tuy tỷ lệ chuyển đổi từ Mở → Viết rất thấp (**22,1%** = 25/113), nhưng một khi đã chịu viết thì có tới **64,0% (16/25)** quay lại sửa bài sau nhận xét của Snoop.

### C. Phân nhóm người dùng *(cập nhật từ Chặng 4 · `n = 589` HV hoạt động 06/10–30/11)*

| Nhóm | Định nghĩa | Số người (%) | W1 Retention | Video (cặp ≥80% · TB/người) | Trợ giảng AI (% tự hỏi · % nút bấm · % tổng reply AI) | Sổ hiểu bài *(từ 17/11)* |
|---|---|---:|---:|---|---|---|
| **Ghé qua** | `≤ 2 ngày` & `≤ 1 video ≥80%` | **283 (48,0%)** | **3,8%** *(9/237)* | **1,7%** (16/926) · 0,1/người | 16,3% tự hỏi · 7,7% nút bấm · 1,2% reply AI | Viết: **5,4%** *(4/74)* |
| **Học đều** | Không phải Pro & (`≥ 3 ngày` hoặc `≥ 2 video`) | **262 (44,5%)** | **54,2%** *(137/253)* | **46,7%** (1.388/2.972) · 5,3/người | 32,8% tự hỏi · **50,2% nút bấm** · 17,4% reply AI | Viết: **7,0%** *(14/201)* |
| **Học chủ động (Pro)** | `≥ 4 ngày` & `≥ 2 video` & (`≥ 5 tin tự viết` hoặc `≥ 2 ý Sổ`) | **44 (7,5%)** | **75,0%** *(33/44)* | **66,9%** (691/1.033) · 15,7/người | 97,7% tự hỏi · 24,5% nút bấm · **81,4% reply AI** | Viết: **17,9%** *(7/39)* |

- **Điểm chính:** 7,5% người hoạt động (44 Pro users — đã kiểm 100% lớp thật) tạo ra **56,2%** tin tự viết AI, **81,4%** lượt tự trả lời bạn học AI và **56,4%** số ý Sổ hiểu bài. Tuy nhiên, đọc sâu 4 pro user (172 tin gắn Bộ nhãn A) cho thấy **3/4 người sâu thật** (30,9% Mức 3–4, 0% Mức 0) nhưng **1/4 người (`HV2F457E`) chỉ nhắn nhiều** (44,9% Mức 0). Chi tiết xem [4-segments.md](4-segments.md).

### Ba insight

| # | Điều thấy (có số) | Vì sao có thể như vậy | Nên làm gì hoặc kiểm gì tiếp |
|---|---|---|---|
| **1** | **Người học có tương tác AI xem hết video và quay lại cao vượt trội:** nhóm tự hỏi AI đạt tỷ lệ xem hết video **55,0%** và W1 Retention **50,6%** (so với chỉ **15,2%** và **23,7%** ở nhóm không dùng AI — cao gấp **3,6 lần** về hoàn thành video và **2,1 lần** về giữ chân). Nhóm chỉ bấm nút gợi ý (n=29) thậm chí đạt **75,9%** xem hết video và **65,4%** W1 Retention. | Có 2 khả năng: (a) AI giúp gỡ vướng kịp thời nên người học không bỏ dở; hoặc (b) **thiên lệch tự chọn (selection bias)** — chính những người học chăm mới xem video đủ lâu để có câu hỏi với AI. | **Chặng 3 & 4:** Gắn nhãn chất lượng câu hỏi (hỏi sâu hay hỏi qua loa) và kiểm tra thứ tự thời gian (hỏi AI trước khi bỏ cuộc hay chỉ hỏi khi đã xem gần hết). |
| **2** | **Nút thắt cổ chai lớn nhất của Preclass nằm ở 10% đầu tiên của video:** **46,8%** cặp mở video bỏ dở trước mốc 10%, kéo tỷ lệ kích hoạt 7 ngày xuống chỉ còn **29,4%**; trong khi ai đã vượt mốc Activation thì W1 Retention nhảy vọt từ **33,5%** lên **56,4%**. | Người học có thể bấm nhầm video, xem thử cấu trúc bài rồi để sau, hoặc mất hứng thú ngay vài phút đầu (intro dài, chưa thấy liên quan tới buổi lớp sắp học). | Rà soát nội dung 2 phút đầu của các video có tỷ lệ rớt cao nhất (như Day 1–4); thử nghiệm tóm tắt mục tiêu buổi học ngay đầu video và kiểm tra thêm ở Chặng 4 xem nhóm bỏ sớm là ai. |
| **3** | **Sổ hiểu bài gặp rào cản "trang giấy trắng" rất lớn nhưng có độ dính cao với người vượt qua được:** **36,0%** (113/314) người học từ 17/11 tò mò mở tab Sổ, nhưng **77,9%** bỏ đi không viết (chỉ 25 người viết = **8,0%**). Ngược lại, trong 25 người đã viết có tới **64,0%** (16/25) quay lại sửa ít nhất 2 lần sau nhận xét của Snoop. | Viết lại ý chính từ đầu bằng lời mình tốn nhiều nỗ lực nhận thức (cognitive load) nên phần lớn người học ngại bắt đầu; nhưng khi đã nhận phản hồi cụ thể từ Snoop thì họ thấy hữu ích và muốn sửa cho chuẩn. | Giảm ma sát ở bước bắt đầu (ví dụ: gợi ý khung sườn 1 câu mở đầu hoặc nhắc mở Sổ đúng lúc vừa xem xong video thay vì để tab ẩn bên cạnh). |

**Đối chiếu 3 giả thuyết ở Bước 1:**
- **Giả thuyết 1:** **ĐÚNG về mặt tương quan trên data** (nhóm dùng AI có tỷ lệ xem hết video 55,0% vs 15,2%, W1 Retention 50,6% vs 23,7%), nhưng **chưa đủ bằng chứng nhân quả** (cần gắn nhãn độ sâu ở Chặng 3 và đọc Pro user ở Chặng 4 để loại trừ thiên lệch tự chọn).
- **Giả thuyết 2:** **ĐÚNG theo xu hướng** (nhóm có `tua_qua_cau_hoi = 1` chỉ xem hết **29,3%** video so với **42,6%** ở nhóm không tua), nhưng **cỡ mẫu rất nhỏ** (chỉ 13 người / 15 cặp video), chưa đủ mạnh để kết luận rộng.
- **Giả thuyết 3:** **Chưa đủ kỳ đo sau 17/11** để tính trọn vẹn W1 Retention cho toàn bộ 25 người viết Sổ (đặc biệt đợt bùng nổ ngày 27/11 mới cách ngày xuất data 3 ngày); sẽ kiểm chứng sâu hơn qua chân dung hành vi ở Chặng 4.
