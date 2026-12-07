# Day 21 · DMS · G03 · Nhãn và QC

Bài làm dùng gói đề G03. Nhãn chính bao gồm state/event cho c1–c3 và 50 ID landmark trên mỗi ảnh. Các ZIP chỉ chứa nhãn XML 1.1. Gói có thêm hai ZIP c1-r2, kết quả đối chiếu và sổ issue đã điền. Quyết định QC hiện tại là **Release** theo mẫu QC đã rà. Theo xác nhận của nhóm, Coach chấp nhận lượt bổ sung c1.

## Phiên bản và dữ liệu

- Toolkit `dms_lab 1.1.0`, commit `b5a03cf`, guideline `dms-lab-v1.1`.
- Python 3.11.9, OpenCV 5.1.0, MediaPipe 1.2.3 và BiSeNet ResNet18 v2. Toạ độ LaPa là kết quả tổng hợp nhiều lần chạy cục bộ. Điểm 9, 30, 42 của c1r đã được hiệu chỉnh theo biên phân vùng nhất quán ở ba vùng cắt. Các điểm bị kính che trên c2r đã được phân loại riêng. Đã rà trực quan nhãn LaPa trên máy bằng ảnh ở từng vùng và mô hình thị giác chạy cục bộ. [MediaPipe](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker?tab=Python) · [BiSeNet ResNet18 v2](https://github.com/yakhyo/face-parsing)
- CVAT Community 2.74.1 chạy trên máy. Đã nhập và xuất lại hai lượt bản chính và lượt c1 bổ sung. Kiểm tra nguồn ảnh LaPa qua CVAT khớp với tệp gốc trên máy. Sau khi rà trực quan, các nhãn điều chỉnh được xuất lại từ CVAT.
- Gói chứa manifest và tệp nhãn. Thư mục `data/` của nhóm vẫn ở máy lưu gói đề. Tất cả SHA-256 của ba video và ba ảnh LaPa khớp manifest. Cả ba video có 480 frame, 30 fps, khoảng cách giữa các frame là 33,333 ms.

## Chạy lại kết quả

Giải nén thư mục `submission/` vào gốc bản clone của repo Day 21. Từ gốc repo, cài `requirements.txt` rồi chạy các lệnh dưới đây.

```powershell
$env:PYTHONUTF8 = '1'
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/before
python -m dms_lab check --input work/before --out submission/qc/before
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out submission/normalized
python -m dms_lab check --input submission/normalized --out submission/qc/after
python -m dms_lab qc --before submission/qc/qc_input_before.yaml --input submission/qc/qc_input_after.yaml --out submission/qc/qc_summary.json
```

## Lượt bổ sung c1 và sổ issue

Vì thành viên thứ hai không thể thực hiện lượt gán trên máy của mình, trợ lý đã làm lượt bổ sung c1 và ba ảnh tổng hợp từ gói đề gốc. Hai ZIP `-r2` có trong `exports/overlap/`. `qc/agreement.json` ghi kết quả đối chiếu kỹ thuật của hai lượt và ghi rõ nguồn gán.

Sổ `qc/review_log.csv` có 8 issue với quyết định và bằng chứng. Hai lượt đều giữ đoạn c1 466–479 ở `pending`; sổ dùng chung mã issue của đoạn này. Để tái lập kết quả từ gốc repo, dùng hai lệnh dưới đây.

```powershell
python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/overlap
python -m dms_lab compare --ref submission/normalized --pred work/overlap --intersect --out submission/qc/agreement.json
```

## Trước khi nộp

1. Tám task đã được tạo và nhập nhãn trong CVAT cục bộ. ZIP trong gói này đã được xuất từ các task, có loại metadata tài khoản và ID cục bộ.
2. Kết quả rà ảnh LaPa và quyết định xử lý che khuất nằm trong báo cáo và sổ issue.
3. Thành viên thứ hai tự điền mã học viên và phần việc thực tế trước khi nộp.

## Đóng góp

| Thành viên | Mã học viên | Tỷ lệ đóng góp | Đóng góp |
|---|---|---:|---|
| Thành viên 1 | 2A202603291 | 50% | Phụ trách bản nhãn chính c1–c3, landmark, QC và báo cáo với công cụ hỗ trợ. |
| Thành viên 2 (tự điền mã) | Tự điền | 50% | Tự điền phần việc thực tế. |

Tỷ lệ 50/50 là phân bổ của nhóm. Nguồn gán lượt c1 bổ sung được ghi ở mục trên.

[Đề bài Day 21](https://github.com/VinUni-AI20k/K5-Track2-Day21-DMS/blob/main/STUDENT_LAB.md) · [Tệp cần nộp](https://github.com/VinUni-AI20k/K5-Track2-Day21-DMS/blob/main/SUBMISSION.md)
