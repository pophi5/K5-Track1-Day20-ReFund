# Độ khớp (Chặng 3)

*(Phần so sánh trên 30 tin gắn tay đang chờ hai thành viên tự hoàn thành `data/hand_label_sheet.csv` không dùng AI, sau đó chốt `nhan_chot` để chấm Prompt v1, xem lỗi trên 15 tin đầu → sửa thành Prompt v2 → chấm lại trên 15 tin sau.)*

| So sánh | Khớp / 30 | % |
|---|---|---|
| Người 1 với người 2 (trước khi chốt) | *(chờ gắn tay)* | |
| Model (prompt v1) với nhãn chốt | *(chờ nhãn chốt)* | |
| Model (prompt v2) với nhãn chốt *(đo trên 15 tin sau)* | *(chờ prompt v2)* | |

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---|---|---|---|---|---|---|
| coc_loc | | | | | | | |
| ngoai_bai | | | | | | | |
| bam_nut | | | | | | | |
| dap_ngan | | | | | | | |
| tu_hoi | | | | | | | |
| hoi_sau | | | | | | | |
| neu_y_rieng | | | | | | | |

## Ba tin model gắn sai
| Mã tin | Nhãn chốt | Model gắn | Vì sao sai (định nghĩa mơ hồ, thiếu ngữ cảnh, bị câu trong tin lái…) |
|---|---|---|---|
| *(chờ đối chiếu)* | | | |
| | | | |
| | | | |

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
