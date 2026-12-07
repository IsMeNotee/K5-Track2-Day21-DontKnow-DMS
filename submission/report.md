# Báo cáo Day 21 · DMS · G03 · Nhãn và QC

## Kết quả trước và sau khi đối chiếu

Ba clip G03 có 1.440 frame, trong đó 1.429 frame có mặt quan sát được. Bản chuẩn hóa có 12 ảnh và 600 điểm landmark. Chín ảnh tổng hợp được gán theo guideline. Với mỗi ảnh LaPa, lấy trung vị vị trí từ 10 lượt chạy MediaPipe trên các vùng cắt và ảnh lật, rồi dùng BiSeNet để kiểm tra vùng tóc hoặc kính che lên các điểm. Clip c2 có modality `simulated_gray`.

| Kết quả kiểm tra tự động | Trước | Sau |
|---|---:|---:|
| Blocker | 0 | 0 |
| Cờ mức lỗi | 3 | 0 |
| Cờ cần review | 3 | 4 |
| Sự kiện trong file chuẩn hóa | 8 | 5 |

| Clip | Sự kiện giữ lại | Frame, tính cả hai đầu | Trạng thái |
|---|---|---:|---|
| c1 | `eyes_closed` | 18–33 (16 frame) | Đủ ngưỡng |
| c1 | `eyes_closed` | 466–479 (14 frame) | `pending` |
| c2 | `phone` | 99–128 (30 frame) | Đủ ngưỡng |
| c3 | `yawn` | 55–84 (30 frame) | Đủ ngưỡng |
| c3 | `eyes_closed` | 472–479 (8 frame) | `pending` |

## Ca khó và quyết định

- **c1, frame 71–85 và 126–154.** Hai mắt nhắm 15 frame liên tiếp. Frame 70 và 86 còn hé, nên chỉ giữ nhãn state `closed` trong đoạn và đặt `eyes_closed_event=false`. Miệng ngáp 29 frame rồi đóng ở 155. Giữ `mouth=yawn`, đặt `yawn_event=false`. Đoạn 188–193 chỉ nhắm mắt trái theo ảnh, dùng `eye=unknown` và `asymmetric`.
- **c2, frame 10–29 và 99–128.** Điện thoại xuất hiện ở cả hai đoạn. Ở đoạn đầu, mắt vẫn nhìn thẳng, nên sửa thành `gaze=road` và `phone_event=false`. Ở đoạn sau, ánh mắt hướng xuống phía điện thoại đủ 30 frame, rồi trở lại nhìn đường ở frame 129. Frame 53–63 không thấy mặt, nên dùng `outside`. Đoạn 155–177 có mắt liếc xuống nhẹ và đích nhìn chưa rõ, nên dùng `unknown` với `ambiguous_target`.
- **c3, ảnh ở frame 178, 233 và 319.** Tay che hoàn toàn mi trái ở 178. Điểm 14–21 được ước lượng từ các frame liền kề, dùng `occluded` với lý do `hand` và giữ cờ để người review xác nhận. Kính râm ở 233 làm mất căn cứ đặt các điểm mắt, nên hai cụm dùng `outside` với lý do `sunglasses`. Khẩu trang ở 319 che cả hai cụm môi và phần dưới sống mũi, nên dùng `outside` với lý do `mask`.
- **Đoạn cuối c1 và c3.** Video kết thúc khi mắt còn nhắm. Giữ `partial_event`; hai đoạn dưới 16 frame vẫn ở trạng thái `pending` và nằm ngoài số sự kiện đủ ngưỡng.

- **Ảnh LaPa c1r.** Đánh dấu điểm 17–19 của mắt trái theo ảnh là occluded với lý do pose. Phần thấy được của mắt và hình dáng sống mũi vẫn đủ để giữ tọa độ ước lượng.
- **Ảnh LaPa c2r.** Đổi điểm 9 sang occluded, dùng hair cho cụm lông mày phải vì tóc che phần lớn các điểm 6–9. Chỉ còn một điểm visible, nên cờ số điểm thấy thấp là hợp lý. Giữ ngoài phạm vi quan sát cho 16 điểm mắt sau kính tối.
- **Ảnh LaPa c3r.** Giữ cả 50 điểm. Rà vị trí theo vùng lông mày, mí mắt và môi trên ảnh cục bộ, không thấy cụm nào lệch hẳn sang đặc trưng khác.

Rà trực quan dùng các vùng cắt và mô hình chạy cục bộ. Vị trí điểm được đối chiếu với vùng mắt, lông mày và môi trên ảnh gốc. Các bảng vẫn dùng mẫu kiểm trước/sau của bài lab.

## Quyết định QC

**Rework (batch) trước khi sửa, Release sau khi sửa.** Đã rà cả ba ảnh LaPa trên máy, xuất lại các ZIP có thay đổi từ CVAT Community 2.74.1 và chạy lại QC. Theo xác nhận của nhóm, Coach chấp nhận lượt c1 có hỗ trợ. Các đoạn chạm biên đúng quy tắc vẫn là pending.

| Tầng | Mẫu kiểm cục bộ | Lỗi trước | Lỗi sau |
|---|---:|---:|---:|
| State | 37 frame trọng điểm | 20/37 (54,1%) | 0/37 |
| Landmark | 54 trạng thái hiển thị điểm tổng hợp | 0/54 | 0/54 |
| Event | 8 đoạn gồm các ca đủ ngưỡng, dưới ngưỡng và chạm biên | 3/8 (37,5%) | 0/8 |

Mẫu state gồm c1 188–193, c2 10–29 và c2 53–63. Mẫu landmark gồm 16 điểm mắt c1 ở ảnh frame 28, 16 điểm mắt c3 ở ảnh frame 233 và 22 điểm bị che c3 ở ảnh frame 319. Tám đoạn event là tám ứng viên trong bản trước, gồm cả hai đoạn chạm biên. Các tỉ lệ là kết quả đối chiếu các ca đã chọn, với cùng mẫu số cho mỗi tầng trước và sau. Độ chính xác vị trí landmark so với nhãn chuẩn của lớp chưa được đo.

Khi tự kiểm, đếm lại các chuỗi `closed`, `yawn` và `phone` liên tiếp từ `states.csv` cho đủ 1.440 frame. Cả năm khoảng suy ra đều khớp `events.csv`, gồm ba đoạn đủ ngưỡng và hai đoạn chạm biên. Trên cả 12 ảnh, mỗi mặt có đúng 50 ID, đủ bảy cụm và dùng chung group với box. Bước này xác minh tính nhất quán của lượt gán chính.

## Đối chiếu c1

- **State:** 480 frame được so, 0 frame bất đồng. Sáu frame có `eye=unknown` giống nhau ở hai lượt và được ghi riêng theo cách tính của toolkit.
- **Event:** cả hai lượt khớp một đoạn đủ ngưỡng ở 18–33, F1 bằng 1,00 trên đúng một sự kiện đủ ngưỡng. Đoạn 466–479 giữ `pending` ở cả hai lượt.
- **Landmark:** 150/150 điểm nằm trong dung sai 5 px theo từng trục, NME khoảng 0,36%. Hai lượt sử dụng cùng công cụ hỗ trợ, nên đây là kết quả đối chiếu kỹ thuật.
- **Sổ issue:** có 8 mục ghi quyết định và bằng chứng trong `qc/review_log.csv`, gồm cả rà soát ảnh LaPa. Đoạn 466–479 dùng chung mã issue ở cả hai lượt.

[Guideline Day 21](https://github.com/VinUni-AI20k/K5-Track2-Day21-DMS/blob/main/STUDENT_LAB.md) · [MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker?tab=Python) · [BiSeNet](https://github.com/yakhyo/face-parsing)
