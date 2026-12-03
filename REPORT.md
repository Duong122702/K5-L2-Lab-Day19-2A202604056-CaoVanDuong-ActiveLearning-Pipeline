# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`, dùng cho mọi vòng.
- **Số ảnh test và số box theo từng lớp:** 30 ảnh, gồm 83 `car`, 7 `truck` và 11 `pedestrian`. Có 3 ảnh không có box: `d19_068`, `d19_139`, `d19_267`.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** Tôi dùng `init --seed 42`, xem 20 ảnh được gợi ý và giữ nguyên danh sách vì có nhiều cảnh khác nhau. Danh sách có 2–3 ảnh từ mỗi đoạn trong 7 đoạn ghi. Sau khi gán có 31 `car`, 7 `truck`, 5 `pedestrian` và 4 ảnh không có box.
- **Quy ước tôi tự thêm khi gán nhãn:** Không có, tôi theo guideline. Ở `d19_068`, tôi cố ý bỏ chiếc xe ở xa vì đánh giá nó thấp hơn 16 px. Đây là trường hợp sát ngưỡng: box model dự đoán cao khoảng 16 px và bị tính là nhận nhầm. Tôi giữ nguyên nhãn test.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.658 | 0.796 | 0.772 | 0.784 | 0.867 | 0.314 | 0.794 |
| round0 | 20 | 0.741 | 0.862 | 0.802 | 0.831 | 0.915 | 0.609 | 0.699 |
| round1 | 35 | 0.699 | 0.820 | 0.812 | 0.816 | 0.904 | 0.439 | 0.752 |
| round2 | 50 | 0.692 | 0.812 | 0.812 | 0.812 | 0.887 | 0.424 | 0.763 |

mAP50 cao nhất ở vòng 0 (0,741), rồi giảm ở vòng 1 và vòng 2. Model cuối (0,692) vẫn cao hơn baseline (0,658).

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 62 / 1 / 1 / 9 / 9 | `d19_060` (0,934): ảnh tối, ngược sáng và có rơ-moóc che phía trước |
| round2 | 15/15 | 45 / 0 / 1 / 3 / 4 | `d19_117` (0,832): các xe ở xa nằm sát nhau. Tôi thêm 1 `car`, 1 `pedestrian` và xóa 1 `truck` |

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** Ở vòng 2, AP50 của `car` tăng từ 0,867 lên 0,887 và của `truck` tăng từ 0,314 lên 0,424. AP50 của `pedestrian` giảm từ 0,794 xuống 0,763.
- **Lớp cải thiện nhiều nhất và kém nhất:** So với baseline, `truck` tăng nhiều nhất (+0,110), còn `pedestrian` là lớp duy nhất giảm (−0,031). `truck` vẫn có AP50 thấp nhất (0,424). Lớp này đạt 0,609 ở vòng 0 rồi giảm. Theo tôi, có hai lý do: test chỉ có 7 xe tải nên điểm dễ dao động, và tập train lệch về xe con (136 box `car`, 18 box `truck`). Với `pedestrian`, tập train chỉ có 11 box nên model có ít ví dụ để học.
- **Lỗi theo ID ảnh:**
  - **Bỏ sót:** `d19_042`, model vòng 2 bỏ sót cả 2 người ở bên phải. Giả thuyết: người quá nhỏ (rộng khoảng 11–12 px) và có ít người trong tập train.
  - **Nhận nhầm:** `d19_184`, model vòng 2 đoán một xe pickup là `truck` với độ tin cậy 0,78, trong khi nhãn là `car`. Giả thuyết: thân xe to nên trông giống xe tải.
- **Ảnh model chọn khác gì so với ảnh vòng 0:** Ảnh model chọn có nhiều vật hơn. Trung bình mỗi ảnh có 2,2 box ở vòng 0, 4,9 ở vòng 1 và 3,3 ở vòng 2. Vòng 0 có 4 ảnh không có box, vòng 1 không có ảnh nào, vòng 2 có 1. Ảnh vòng 0 trải đều 7 đoạn ghi, còn mỗi vòng sau lấy từ 6 đoạn với số ảnh không đều.
- **Nhận xét về active learning:** Trong bài này, chọn ảnh bất định không làm mAP50 tăng sau vòng 0. Recall tăng nhẹ (0,802 lên 0,812), nhưng precision giảm (0,862 xuống 0,812). Hai vòng sau chỉ thêm 6 box `pedestrian` và 11 box `truck`, so với 105 box `car`. Tôi chưa thử chọn ngẫu nhiên cùng số ảnh nên không thể kết luận cách nào tốt hơn.

## 5. Giới hạn

- **Bộ test 30 ảnh từ ba đoạn ghi:** Bộ test nhỏ và chỉ có R04, R05, R06 (mỗi đoạn 10 ảnh), nên chưa đại diện cho nhiều loại đường, thời tiết và ánh sáng. Với 7 `truck` và 11 `pedestrian`, đúng hay sai thêm một vật cũng có thể làm AP50 đổi nhiều. Chênh lệch nhỏ giữa vòng 1 (0,699) và vòng 2 (0,692) chưa đủ để kết luận model kém đi. Mỗi vòng chỉ train một lần với một seed.
- **Điểm dừng và việc tiếp theo:** Tôi dừng ở vòng 2 vì đã xong các vòng bắt buộc, còn vòng 3 là tự chọn. Nếu có thêm hai giờ, tôi sẽ làm vòng 3 và tạo một bộ test mới, lớn hơn, đồng thời giữ nguyên bộ test hiện tại để so sánh các vòng.
