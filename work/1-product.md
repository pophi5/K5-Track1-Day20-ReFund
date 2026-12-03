# Chặng 1 · Hiểu sản phẩm

## Bản đồ dấu vết (Bước 1)

*Trải nghiệm dùng thử thực tế: mở module **Day 1 — AI & LLM Foundation** (bài giảng video có thuyết minh 21:51), gặp câu hỏi bật lên giữa video ("Lọc thư rác, viết thư trả lời, tạo ảnh: cả ba có dùng cùng một loại mô hình không?"), hỏi trợ giảng **Snoop**, xem tab **Sổ hiểu bài (0/3)**, và phát hiện tính năng **Chuỗi ngày học** (biểu tượng ngọn lửa góc trên phải).*

| Bước bạn làm | File và sự kiện | Cột quan trọng | Dấu vết này nói được gì, không nói được gì |
|---|---|---|---|
| **1. Đăng nhập & mở màn hình Lớp học AI (Day 1)** | `02_app_sessions.csv`: `logged_in`, `session_started`, `view_opened` | `ma_hv`, `thoi_diem_vn`, `thiet_bi`, `man_hinh` (`classroom`) | **Nói được:** người học vào app lúc nào, dùng thiết bị gì, mở màn nào. **Không nói được:** người học có thực sự bắt đầu học hay mở rồi thoát ngay. |
| **2. Mở & xem video Day 1 — AI & LLM Foundation** | `04_video_events.csv`: `video_opened`, `video_segments_flushed`, `video_seeked`, `video_ended` | `video`, `ngay_hoc`, `cac_doan_da_xem`, `ly_do_ghi`, `so_lan_dung`, `so_lan_chuyen_tab`, `toc_do_phat` | **Nói được:** các đoạn giây trình phát đã chạy, số lần dừng/chuyển tab, tốc độ phát. **Dễ nói sai:** trình phát chạy tới cuối (`video_ended`) nhưng người học có thể mở treo đi làm việc khác; hoặc xem lặp lại một đoạn nhiều lần khiến tổng thời gian xem dài dù chưa xem hết video. |
| **3. Gặp và trả lời câu hỏi bật lên giữa video** (*"Lọc thư rác, viết thư trả lời, tạo ảnh..."*) | **Không có sự kiện riêng ghi câu trả lời đúng/sai.** Chỉ có dấu vết gián tiếp ở `04_video_events.csv` (`video_seeked` với `tua_qua_cau_hoi = 1`) và `05_tutor_chat.csv` (`dang_lam_bai`, câu bấm nút *"Vì sao mình chọn sai câu này?"*) | `tua_qua_cau_hoi` (file 04); `dang_lam_bai`, `lan_hoi_thu_ve_cung_cau` (file 05) | **Phát hiện thiếu dấu vết:** Data không ghi trực tiếp người học trả lời đúng hay sai câu hỏi giữa video, nên không đo trực tiếp mức độ hiểu bài ngay tại mốc video này được. |
| **4. Hỏi trợ giảng AI Snoop** (`@Snoop giải thích giúp mình đoạn này trong bài giảng: "LLM là ông nào vậy?"`) | `05_tutor_chat.csv`: 1 dòng / lượt hỏi (`kenh` = `video_question`, `kieu` = `mention` hoặc `question`) | `ma_tin`, `ngay_hoc`, `vi_tri_trong_video_giay`, `agent_duoc_goi`, `agent_tra_loi`, `cau_hoc_vien_viet`, `cau_ai_tra_loi`, `do_tre_ms` | **Nói được:** nội dung câu hỏi, mốc thời gian video, câu Snoop trả lời và độ trễ. **Dễ nói sai:** (1) Cụm *"giải thích giúp mình đoạn này trong bài giảng: ..."* là câu mẫu do app tự điền khi bấm gợi ý — nếu không tách riêng sẽ đếm nhầm thành câu người học tự gõ chủ động; (2) Có dòng `cau_ai_tra_loi` không chứng minh người học đã đọc hay hiểu câu trả lời đó. |
| **5. Bạn học AI (Ducky, Naveen, Cụt, Dino) lên tiếng & người học đáp lại** | `06_ai_classmate_messages.csv` (lời AI hiện ra) + `05_tutor_chat.csv` (`kenh` = `video_discussion_reply`, `kieu` = `reply` / `mention`) | `agent`, `loi_ai_ma`, `vi_tri_trong_video_giay` (file 06); `dang_tra_loi_loi_ai_ma`, `loi_ai_dang_duoc_tra_loi` (file 05) | **Nói được:** lời bạn học AI hiện ở mốc nào và người học có gửi tin đáp lại không. **Không nói được:** nếu người học chỉ đọc lời bạn học AI mà không trả lời thì không biết họ có chú ý hay bỏ qua; cùng một lời sẽ ghi lặp lại nếu người học tua xem lại đoạn đó. |
| **6. Mở Sổ hiểu bài (0/3 ý chính), viết lại ý & nhờ Snoop nhận xét** | `07_notebook_entries.csv` (bản viết cuối) + `08_notebook_events.csv` (`so_hieu_bai_opened`, `so_hieu_bai_reviewed`, `so_hieu_bai_nghe_lai`, `so_hieu_bai_closed`) | `module`, `y_chinh`, `hoc_vien_viet`, `snoop_nhan_xet`, `so_lan_nho_nhan_xet` (file 07); `so_giay`, `lan_nho_nhan_xet` (file 08) | **Nói được:** bản viết cuối cùng, số lần nhờ Snoop nhận xét, thời gian mở tab sổ và hành vi bấm nghe lại đoạn giảng. **Không nói được:** không lưu các bản nháp trước đó, nên không trực tiếp thấy người học đã sửa tiến bộ thế nào giữa các lần viết. |
| **7. Tính năng mới trên app: Chuỗi ngày học** *(biểu tượng ngọn lửa góc trên phải)* | **Không có trong data** (bản xuất data ngày 30/11/2026 cũ hơn bản app hiện tại) | — | **Phát hiện lệch phiên bản:** Tính năng gamification giữ nhịp học đã xuất hiện trên app nhưng chưa có sự kiện tracking trong bộ log 30/11, nên không đo được tác động của chuỗi ngày học tới retention từ bộ data này. |

**Câu hỏi Snoop và câu trả lời** (ảnh chụp): ![](./img/snoop-1.png)

**Câu trả lời đó có giúp bạn hiểu không, vì sao:**
Câu trả lời của Snoop **có giúp mình hiểu bài hơn**, vì Snoop giải thích rõ ràng, dễ hiểu thuật ngữ **LLM (Large Language Model — mô hình ngôn ngữ lớn)**, phân biệt được LLM chỉ là một họ mô hình cụ thể chứ không đồng nghĩa với toàn bộ AI / AI tạo sinh / chatbot, nêu ví dụ công dụng (viết, tóm tắt, dịch, phân loại văn bản) và còn gắn luôn mốc thời gian trong bài giảng (*Phần 1 · 02:45, 03:05, 03:12*) để mình xem tiếp đúng chỗ. *(Lưu ý thêm: câu hỏi trên có cụm mẫu `"giải thích giúp mình đoạn này trong bài giảng: ..."` — đây là dấu hiệu câu gợi ý có sẵn của app, cần lưu ý tách riêng khi đo mức độ chủ động ở Chặng 2–3.)*

---

## Core Action Card (Bước 2)

**Core job của người học:** Nắm được kiến thức nền tảng và tháo gỡ các điểm chưa hiểu **trước khi bước vào buổi học trực tiếp trên lớp**, để lên lớp theo kịp bài và thực hành hiệu quả.

| | Core action (ai · làm gì · với cái gì · thế nào là xong) | Core value event | Vì sao không phải chỉ là thao tác |
|---|---|---|---|
| **Cả Preclass** | **Người học** hoàn thành việc chuẩn bị **một bài học trước buổi lớp** bằng cách xem đủ nội dung cốt lõi của bài giảng và chủ động kiểm tra/làm rõ ít nhất một điểm vướng hoặc tự tóm tắt lại ý chính. **Xong khi:** hoàn thành phần lớn video bài giảng kèm dấu hiệu tiếp thu chủ động (hỏi sâu/tự giải thích). | Người học hiểu được ý chính của bài trước giờ lên lớp (dấu vết gần nhất trong data: xem thực sự phần lớn video + có tương tác học tập có chiều sâu hoặc hoàn tất ý trong Sổ hiểu bài). | Chỉ mở app (`session_started`) hay mở màn Lớp học AI (`view_opened`) mới là bước vào cửa, chưa hề tạo ra giá trị hiểu bài. |
| **Xem video** | **Người học** xem liền mạch và phủ được phần lớn **một video bài giảng** (ví dụ ≥ 80% thời lượng video, **không tính trùng** các đoạn tua xem lại). **Xong khi:** tổng thời lượng các đoạn duy nhất đã xem đạt ngưỡng hoàn thành. | Người học tiếp nhận trọn vẹn mạch kiến thức của video bài giảng. | Bấm `video_opened` có thể thoát sau vài giây; ngay cả `video_ended` cũng có thể do người học tua thẳng tới cuối hoặc mở treo máy. |
| **Trợ giảng AI** | **Người học** đặt câu hỏi thật về chỗ chưa hiểu (hoặc phản hồi có suy nghĩ với bạn học AI) trong **khung trao đổi** và nhận giải thích giúp gỡ vướng. **Xong khi:** người học thực sự giải quyết được thắc mắc (thể hiện gián tiếp qua việc hỏi nối tiếp để đào sâu, tự diễn đạt lại, hoặc quay lại xem tiếp bài — không phải chỉ bấm nút rồi rời đi). | Thắc mắc của người học được tháo gỡ, giúp hiểu đúng khái niệm/bài tập. | Một dòng trong `05_tutor_chat.csv` chỉ chứng minh **AI đã tạo output** (trả lời), chưa chứng minh câu hỏi có nghiêm túc không (có thể là bấm nút, chào "hi", nói ngoài lề) hay người học đã đọc và hiểu câu trả lời chưa. |
| **Sổ hiểu bài** | **Người học** tự diễn đạt lại **ý chính của bài** bằng lời của mình trong Sổ hiểu bài, gửi Snoop nhận xét và chỉnh sửa/ôn lại phần còn thiếu. **Xong khi:** hoàn tất bản viết bằng lời mình được Snoop nhận xét đạt (hoặc có sửa lại sau nhận xét / trả lời câu ôn tập). | Người học tự hệ thống hóa và kiểm chứng được rằng mình thật sự hiểu bài bằng ngôn từ riêng. | Chỉ mở tab sổ (`so_hieu_bai_opened`) hay chép nguyên văn bài giảng rồi đóng không giúp củng cố kiến thức. |

---

## Kết luận nhịp (Bước 3)

> Với người học Preclass, core action **chuẩn bị bài giảng trước buổi học** thường xảy ra **theo đợt gắn với lịch buổi học trong tuần (khoảng 2–3 lần/tuần)**, vì người học chỉ cần vào Preclass khi có bài mới cần chuẩn bị trước buổi lớp tương ứng, không có nhu cầu mở app hằng ngày như mạng xã hội. Vì vậy nhịp đo hợp là **theo tuần (WAU) hoặc theo từng buổi học / ngày học (`ngay_hoc`)**, không phải **theo ngày (DAU)**.

**Quan sát từ `02_app_sessions.csv` và `04_video_events.csv`:**
1. **Phân bố theo thứ trong tuần (`02_app_sessions.csv`, 5.560 dòng):** Lượng truy cập tập trung cao nhất vào **Thứ 2 (1.175)**, **Thứ 6 (988)** và **Thứ 3 (933)**; giảm mạnh vào cuối tuần — **Thứ 7 (427)** và **Chủ nhật (619)**.
2. **Phân bố theo ngày không rải đều mà tạo đỉnh theo đợt (`02_app_sessions.csv`):** Các ngày cao điểm gấp nhiều lần ngày thường, ví dụ `2026-11-09` (Thứ 2: 553 dòng), `2026-11-27` (Thứ 6: 465 dòng), `2026-11-10` (Thứ 3: 458 dòng), `2026-11-12` (Thứ 5: 325 dòng).
3. **Phân bố theo khung giờ (`02_app_sessions.csv`):** Đỉnh rất rõ ở **09h sáng (956)** và **14h chiều (533)** (sát giờ/ngay trước ca học sáng và chiều), kèm nhịp phụ vào **16h–18h (308–349/giờ)** và tối muộn **22h–23h (274–346/giờ)** (học chuẩn bị tối hôm trước).
4. **Nội dung từng ngày học được xem tập trung vào vài ngày cụ thể (`04_video_events.csv`, 10.082 lượt `video_opened`):**
   - `ngay_hoc = 1` (2.614 lượt mở) dồn mạnh vào `09/11` (391), `10/11` (288), `27/11` (284).
   - `ngay_hoc = 3` (841 lượt mở) dồn vào `11/11` (230) và `10/11` (174).
   - `ngay_hoc = 4` (1.069 lượt mở) có 2 đợt khóa học rõ rệt: đợt tháng 10 (`13/10`: 73, `14/10`: 65) và đợt tháng 11 (`10/11`: 189, `09/11`: 129).
   - **Kết luận đối chiếu:** Nhịp thật trong data **khớp hoàn toàn** với giả thuyết — người học vào Preclass theo từng đợt bài/buổi học (và sát giờ lên lớp), nên một người chỉ vào app 2–3 lần/tuần đúng lịch bài mới vẫn là người dùng tốt, đo bằng DAU sẽ đánh giá sai sức khỏe sản phẩm.
