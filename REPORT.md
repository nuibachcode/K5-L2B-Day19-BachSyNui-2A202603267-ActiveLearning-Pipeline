# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Trọng số khởi tạo.** Baseline dùng YOLO26n với trọng số COCO `yolo26n.pt`. Các vòng huấn luyện dùng cùng trọng số khởi tạo, 50 epoch, kích thước đầu vào 640 và `freeze=23`.
- **Bộ test.** 30 ảnh có tổng cộng 103 box, gồm 77 `car`, 14 `truck` và 12 `pedestrian`.
- **Chọn 20 ảnh vòng 0.** Danh sách phủ bảy đoạn ghi trong pool. R01, R02, R03, R07, R08 và R09 mỗi đoạn có ba ảnh, R10 có hai ảnh. Lấy ít ảnh từ mỗi đoạn và cách nhau ít nhất ba giây trong cùng đoạn giúp tập khởi đầu có nhiều bối cảnh, hạn chế việc gán lặp các khung hình liền nhau.
- **Quy ước tự thêm.** N/A vì repo không ghi nhận quyết định gán nhãn riêng ngoài [hướng dẫn gán nhãn](docs/GUIDELINE.md).

## 2. Kết quả từng phase

Bốn phase được đo trên cùng bộ test. AP50 đo chất lượng phát hiện từng lớp ở ngưỡng IoU 0,50. mAP50 là trung bình AP50 của ba lớp. [Bảng kết quả gốc](results/summary.md)

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.854 | 0.857 | 0.816 | 0.836 | 0.918 | 0.737 | 0.906 |
| round0 | 20 | 0.747 | 0.827 | 0.786 | 0.806 | 0.910 | 0.504 | 0.827 |
| round1 | 35 | 0.716 | 0.832 | 0.816 | 0.824 | 0.880 | 0.430 | 0.837 |
| round2 | 50 | 0.686 | 0.814 | 0.806 | 0.810 | 0.894 | 0.299 | 0.867 |

## 3. Từng vòng active learning

| Vòng | Ảnh đã duyệt / được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | Ảnh bất định tiêu biểu |
|---|---:|---|---|
| round1 | 15/15 | 65 / 2 / 1 / 3 / 6 | `d19_086.jpg` có 10 dự đoán ở ngưỡng 0,05. Điểm bất định 0,9339 cho thấy ba box phân vân nhất có độ tin cậy tập trung gần 0,5. |
| round2 | 15/15 | 36 / 0 / 0 / 8 / 3 | `d19_172.jpg` có 8 dự đoán ở cùng ngưỡng. Ba box phân vân nhất đưa điểm ảnh lên 0,8004. |

Cả hai vòng đều duyệt hết danh sách. Riêng vòng 2 phải vẽ thêm tám box, dù chỉ xóa ba box gợi ý. Vì vậy, khi duyệt ảnh, việc tìm vật thể nằm ngoài các box gợi ý vẫn quan trọng. [Chỉnh sửa vòng 1](labels/round1.edits.json) · [Chỉnh sửa vòng 2](labels/round2.edits.json)

## 4. Phân tích

**So với baseline COCO**, mAP50 giảm từ 0,854 xuống 0,686 ở vòng 2. AP50 giảm ở cả ba lớp. Mức giảm nhỏ nhất thuộc về `car` (0,918 xuống 0,894), tiếp theo là `pedestrian` (0,906 xuống 0,867). Lớp `truck` giảm nhiều nhất (0,737 xuống 0,299). Ở vòng 2, model chỉ phát hiện đúng 5 trong 14 box `truck` tại ngưỡng tin cậy 0,25.

**Riêng hai vòng active learning**, từ vòng 0 đến vòng 2, `pedestrian` cải thiện nhiều nhất (+0,040 AP50), trong khi `car` giảm 0,016 và `truck` giảm 0,205. Trong 50 ảnh train tích lũy có 135 box `car`, 17 `truck` và 10 `pedestrian`. Số ví dụ xe tải ít và khả năng nhầm với xe con là hai giả thuyết cho kết quả của lớp `truck`. Bộ test chỉ có 12 người đi bộ nên mức tăng AP50 của lớp này cần được kiểm chứng trên nhiều ảnh hơn.

**Hai lỗi ở vòng 2**, đối chiếu tại ngưỡng tin cậy 0,25 trên ảnh `d19_024.jpg`. [Nhãn test](labels/test.xml) · [Dự đoán vòng 2](results/round2/test_predictions.csv)

- **Bỏ sót người đi bộ.** Nhãn `pedestrian` ở mép trái có tọa độ xấp xỉ (5, 153)–(15, 176). Model không trả về box người nào ở ngưỡng này. Người chỉ rộng khoảng 10 px, nên có thể model thiếu chi tiết để nhận ra dáng người.
- **Nhận nhầm xe tải thành xe con.** Model dự đoán `car` với độ tin cậy 0,748 ở (39, 146)–(84, 173). Nhãn tại vị trí này là `truck` ở (39, 146)–(83, 173). Hai box gần như trùng nhau. Lỗi nằm ở phân lớp và tạo ra một FP cho `car` cùng một FN cho `truck`. Chiếc xe chỉ cao khoảng 27 px nên các chi tiết phân biệt loại xe có thể khó thấy.

**Cách chọn ảnh thay đổi sau vòng 0.** Vòng 0 phân bổ ảnh theo đoạn ghi. Từ vòng 1, model ưu tiên ảnh có tối đa ba box mang độ tin cậy gần 0,5 nhất, đồng thời lọc các khung hình quá gần hoặc gần trùng. Tiêu chí này tìm được ảnh cần sửa, nhưng không bảo đảm tăng ví dụ cho lớp yếu. Chẳng hạn, 15 ảnh bổ sung ở vòng 2 chỉ có ba box `truck` sau duyệt. [Điểm chọn vòng 1](results/round0/scores.csv) · [Điểm chọn vòng 2](results/round1/scores.csv)

## 5. Giới hạn

Bộ test gồm 30 ảnh từ ba đoạn ghi. Nhiều ảnh trong cùng đoạn có thể lặp lại góc nhìn, phương tiện và điều kiện ánh sáng. Chỉ một box `truck` được phát hiện thêm hoặc bị bỏ sót đã làm recall lớp này thay đổi khoảng 7 điểm phần trăm (1/14). Vì vậy, kết quả mô tả ba đoạn ghi này và chưa đủ để suy rộng sang tuyến đường hay điều kiện quay khác.

Báo cáo dừng ở **vòng 2**, vòng cuối có kết quả huấn luyện và cũng là vòng cuối bắt buộc. Vòng 3 đã có danh sách ảnh và nhãn gợi ý. Nếu có thêm hai giờ, tôi sẽ rà lại các trường hợp dễ nhầm `car`/`truck` trong tập train theo cùng guideline, duyệt ảnh vòng 3 rồi huấn luyện với cấu hình cũ. Giữ nguyên bộ test đã chốt để so sánh AP50 và số lỗi theo lớp.
