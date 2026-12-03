# Độ khớp (Chặng 3)

| So sánh | Khớp / 30 | % | Ghi chú chia tập (chống học tủ) |
|---|---:|---:|---|
| Người 1 với người 2 (trước khi chốt) | **22 / 30** | **73,3%** | Lệch 8 tin ở ranh giới Luật 3, 6, 8, 9, 10; đã thảo luận chốt `nhan_chot` |
| Model (prompt v1) với nhãn chốt | **26 / 30** | **86,7%** | 15 tin đầu (tập xem lỗi): **14/15 (93,3%)** · 15 tin sau (tập kiểm): **12/15 (80,0%)** |
| Model (prompt v2) với nhãn chốt | **30 / 30** | **100,0%** | Trên **15 tin sau** (tập kiểm độc lập): tăng từ **12/15 (80,0%) → 15/15 (100,0%)** |

> **Nhận xét độ khớp:** Model (v1: 86,7%, v2: 100%) khớp với `nhan_chot` cao hơn mức hai người khớp nhau ban đầu (73,3%). Điều này cho thấy trước khi chốt luật, hai người còn lệch nhau ở các ranh giới tinh tế (ví dụ câu hỏi về lớp học `T00421` hay câu nghi chép slide `T01075`, `T02188`); sau khi chuẩn hóa đầy đủ 11 luật phân xử vào Prompt v2, model áp dụng nhất quán hơn con người.

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---:|---:|---:|---:|---:|---:|---:|
| **coc_loc** | **1** | | | | | | |
| **ngoai_bai** | | **3** | | | | | |
| **bam_nut** | | | **5** | | 2 | | |
| **dap_ngan** | | | | **3** | | | |
| **tu_hoi** | | 1 | | | **7** | 1 | |
| **hoi_sau** | | | | | | **5** | |
| **neu_y_rieng** | | | | | | | **2** |

## Ba tin model gắn sai (ở Prompt v1)

| Mã tin | Nhãn chốt | Model v1 gắn | Vì sao sai (định nghĩa mơ hồ, thiếu ngữ cảnh, bị câu trong tin lái…) |
|---|---|---|---|
| **`T00399`** *(15 tin đầu)* | `tu_hoi` | `hoi_sau` | **Bị từ nối đánh lừa:** Tin bắt đầu bằng chữ *"thế"* nhưng thực chất đã chuyển sang chủ đề mới (từ *task/format/role/context* sang *pipeline tuần tự*). Prompt v1 chưa nhấn mạnh rõ *"có từ nối nhưng sang ý khác vẫn là `tu_hoi`"*. |
| **`T00421`** *(15 tin sau)* | `tu_hoi` | `ngoai_bai` | **Thiếu Luật 9 trong Prompt v1:** Tin hỏi thông tin lớp học (*sĩ số lớp*). Prompt v1 chỉ nêu `tu_hoi` là hỏi bài/khái niệm nên model đẩy câu hỏi về lớp học sang `ngoai_bai`. |
| **`T01075`** *(15 tin sau; tương tự `T02188`)* | `bam_nut` | `tu_hoi` | **Thiếu dấu hiệu nhận diện Luật 10 (nghi chép câu gợi ý slide):** Câu hỏi có văn phong chỉn chu như đề mục slide (ngoặc kép chuẩn, cấu trúc học thuật, đặc biệt ở `T02188` đối lập hẳn với `tin_truoc` gõ sai chính tả) nhưng Prompt v1 chưa mô tả rõ cách nhận biết câu chép slide. |

*(Lưu ý: Khi sửa Prompt v1 → v2, nhóm chỉ xem lỗi ở 15 tin đầu và đối chiếu lại đủ 11 luật phân xử trong codebook, không nhìn 15 tin sau để tránh học tủ. Kết quả trên 15 tin sau tăng thực chất từ 12/15 lên 15/15.)*

## Phân bố nhãn trên mẫu 300 tin (Prompt v1 · `labels.csv`)

*Phạm vi: mẫu ngẫu nhiên **300 tin** từ 2.049 tin hợp lệ (sau lọc N1: bỏ `dev`, `labcoach-k3`, `(không ghi)`; `mulberry32`, `seed = 20261130`), chạy bằng Gemini (Antigravity).*

### 1. Phân bố Bộ nhãn A (mức độ chủ động)
| Mức | Nhãn | Số tin | Tỷ lệ |
|---|---|---:|---:|
| 0 · Không về bài | `coc_loc` | 25 | 8,3% |
| 0 · Không về bài | `ngoai_bai` | 38 | 12,7% |
| 1 · Bị động | `bam_nut` | 67 | 22,3% |
| 1 · Bị động | `dap_ngan` | 24 | 8,0% |
| 2 · Chủ động | `tu_hoi` | 97 | 32,3% |
| 3 · Đào sâu | `hoi_sau` | 36 | 12,0% |
| 4 · Kiến tạo | `neu_y_rieng` | 13 | 4,3% |
| **Tổng** | | **300** | **100,0%** |

- **Nhận xét nhanh:** Hơn một nửa số tin nhắn AI (**51,3%**) thuộc nhóm không về bài (`21,0%`) hoặc bị động (`30,3%`: bấm nút / đáp ngắn). Nhóm **chủ động đặt câu hỏi trở lên (Mức 2–4)** chiếm **48,7%** (146/300), trong đó nhóm **đào sâu & kiến tạo (Mức 3–4)** chỉ đạt **16,3%** (49/300).
- **Quyết định cho thẻ "Dùng trợ giảng AI" trên dashboard:** **Không tính** tin `bam_nut` (22,3%) và tin `coc_loc` / `ngoai_bai` (21,0%) là tương tác học tập chủ động với AI (khớp với lựa chọn ở Chặng 2 tách tin bấm nút khỏi tỷ lệ tự hỏi AI).

### 2. Phân bố Bộ nhãn B (nhu cầu người học)
| Nhãn | Số tin | Tỷ lệ |
|---|---:|---:|
| `giai_thich_khai_niem` | 110 | 36,7% |
| `ngoai_hoc_tap` | 60 | 20,0% |
| `giai_bai_lab` | 37 | 12,3% |
| `ap_dung_thuc_te` | 30 | 10,0% |
| `thao_luan_cung_ai` | 25 | 8,3% |
| `tom_tat_dinh_huong` | 21 | 7,0% |
| `khac` | 17 | 5,7% |
| **Tổng** | **300** | **100,0%** |

- **Nhận xét nhanh:** Nhu cầu lớn nhất là **giải thích khái niệm/thuật ngữ (`36,7%`)**, tiếp đến là **gỡ vướng bài tập/lab (`12,3%`)** và **áp dụng thực tế (`10,0%`)**. Nhãn `khac` chỉ chiếm **5,7%** (đạt chuẩn < 10%). Tuy nhiên, có tới **20,0%** tin nhắn là `ngoai_hoc_tap` (chào hỏi, đùa cợt, dò hệ thống/prompt injection).
- **Liên hệ Giả thuyết 1 (Chặng 2):** Dù nhóm chat AI có tỷ lệ xem hết video cao hơn nhiều (55,0% vs 15,2%), kết quả gắn nhãn cho thấy **chỉ 16,3% tin nhắn đạt mức đào sâu/kiến tạo** và tới 21% không liên quan đến bài học — cần đọc kỹ 4 Pro users ở Chặng 4 để xem nhóm dùng AI nhiều nhất có thật sự học sâu hay không.
