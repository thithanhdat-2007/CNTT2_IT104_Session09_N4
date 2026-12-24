# Trả lời bài N4

Họ tên: Thi Thành Đạt
Lớp: D26TXCN03-N

## Số đo ba thẻ số liệu (chế độ thiết bị, ngăn Computed)

| Bề rộng màn hình | Thẻ 1 (rộng x cao) | Thẻ 2 (rộng x cao) | Thẻ 3 (rộng x cao) |
|---|---|---|---|
| 390 px | 171 px x 109.2 px | 171 px x 109.2 px | 358 px x 86.8 px |
| 1280 px | 405.3 px x 86.8 px | 405.3 px x 86.8 px | 405.3 px x 86.8 px |

Ở 390 px, hai thẻ đầu nằm cùng một hàng, thẻ thứ ba xuống dòng dưới và giãn hết bề ngang. Ở 1280 px, cả ba thẻ nằm trên một hàng và rộng bằng nhau.

## Vì sao hai thẻ cùng hàng cao bằng nhau mà không cần đặt height?

Vì `.stats` là hộp linh hoạt và em không đổi `align-items`, nên `align-items` vẫn giữ giá trị mặc định `stretch`. Khi đó các thẻ nằm trên cùng một hàng được kéo giãn theo chiều dọc cho cao bằng nhau, bằng chiều cao của thẻ cao nhất trong hàng đó. Vì vậy ở 390 px, nhãn "lần cho cá ăn mỗi ngày" xuống hai dòng làm cả hàng cao 109.2 px, còn thẻ thứ ba nằm ở hàng dưới chỉ cao theo nội dung của nó là 86.8 px.
