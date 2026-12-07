# C3. Bảng trường hợp cho bộ lọc sắp đến hạn

## Bảng trường hợp

| Tên hàng | Thời điểm | Mong đợi |
|---|---|---|
| A 09:00 07/12 | `new Date(2026, 11, 7, 9, 0)` | `'T2,T4,T6'` |
| B 02:00 07/12 | `new Date(2026, 11, 7, 2, 0)` | `'T2,T4,T6'` |
| C 10:00 31/12 | `new Date(2026, 11, 31, 10, 0)` | `'T7'` |
| D 09:00 06/12 | `new Date(2026, 11, 6, 9, 0)` | `'T1,T2'` |
| E 10:00 09/12 | `new Date(2026, 11, 9, 10, 0)` | `''` |
| F 23:30 07/12 | `new Date(2026, 11, 7, 23, 30)` | `'T2,T4,T6'` |

## Lý do chọn từng hàng

- **A 09:00 07/12:** Kiểm tra ca cơ bản giữa ngày có cả việc hạn hôm nay (`T2`) lẫn ngày mai (`T4`, `T6`) để bắt các bản sai quên lọc việc đã xong (`T5`), chỉ lấy hạn hôm nay hoặc chỉ lấy hạn ngày mai, hay lấy nhầm việc quá hạn (`T1`).
- **B 02:00 07/12:** Chọn lúc sáng sớm trước 07:00 giờ máy để bắt bản sai lấy ngày theo giờ UTC (chậm 7 tiếng so với giờ Việt Nam nên bị lùi về ngày 06/12 và trả sai thành `'T1,T2'`).
- **C 10:00 31/12:** Chọn ngày cuối tháng 12 và cuối năm để bắt bản sai tính ngày mai bằng cách cộng 1 thẳng vào số ngày (tạo thành `'2026-12-32'` nên bỏ sót `T7` có hạn `'2027-01-01'`) cũng như bản chỉ lấy hạn hôm nay.
- **D 09:00 06/12:** Chọn ngày 06/12 để bắt bản sai cộng dư thành 2 ngày tới (lấy nhầm `T4`, `T6` hạn 08/12) và kiểm tra việc loại bỏ việc đã xong ở cả hôm nay (`T3`) lẫn ngày mai (`T5`).
- **E 10:00 09/12:** Kiểm tra trường hợp không có việc nào sắp đến hạn (kết quả `''`) để bắt bản sai quên chặn mốc quá hạn, quên chặn mốc ngày mai hoặc xử lý sai việc không có hạn (`T8`).
- **F 23:30 07/12:** Chọn thời điểm sát nửa đêm cuối ngày để bắt bản sai so sánh theo giờ/mili-giây (bỏ sót `T2` vì đã qua mốc 00:00) hoặc bị nhảy nhầm sang ngày hôm sau ở múi giờ âm khi dùng UTC.
