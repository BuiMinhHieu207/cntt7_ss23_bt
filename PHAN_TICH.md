# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với `nightly = [800, 800, 950, 1200, 1200, 800, 750]`, hàm `build_prefix()` cũ bắt đầu bằng `prefix = []`, nên kết quả hiện tại là:

```python
[800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Mảng đúng phải có thêm số `0` ở đầu, đại diện cho tổng của 0 đêm:

```python
[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Hai mảng lệch nhau ở toàn bộ vị trí đang có: mảng cũ thiếu phần tử đầu `0`, ngắn hơn mảng đúng một phần tử và mọi tổng cộng dồn bị lệch chỉ số một vị trí. Vì vậy `prefix[k]` của mảng cũ không phải tổng của đúng `k` đêm đầu.

Cách sửa là khởi tạo `prefix = [0]`, sau đó lần lượt cộng giá từng đêm và thêm tổng mới vào mảng.

## 2. `stay_total(prefix, 2, 5)` đang cộng những đêm nào

Với mảng cộng dồn cũ:

- `prefix[5] = 5750` là tổng giá các đêm 0 đến 5.
- `prefix[2] = 2550` là tổng giá các đêm 0 đến 2.
- Hiệu là `5750 - 2550 = 3200`.

Do đó, kết quả thực chất là giá các đêm 3, 4 và 5:

```text
1200 + 1200 + 800 = 3200 nghìn đồng
```

Đây là đoạn bị lệch một đêm so với yêu cầu. Khách nhận ngày 2, trả ngày 5 phải ở các đêm 2, 3 và 4:

```text
950 + 1200 + 1200 = 3350 nghìn đồng
```

Bản thân phép trừ `prefix[checkout] - prefix[checkin]` là đúng; nguyên nhân là mảng cộng dồn cũ không có phần tử `0` ở đầu.

## 3. `IndexError` khi đặt cả tuần; ví dụ đúng do may mắn

Mảng cộng dồn cũ chỉ có 7 phần tử nên chỉ có chỉ số từ `0` đến `6`. Khi đặt cả tuần, `checkout = 7`, câu lệnh truy cập `prefix[7]` vượt phạm vi và gây `IndexError`.

Trường hợp nhận `0`, trả `1` không gây lỗi chỉ số vì chương trình truy cập `prefix[1]` và `prefix[0]`. Tuy nhiên, theo mảng cũ, hiệu này là:

```text
prefix[1] - prefix[0] = 1600 - 800 = 800
```

Nó đang lấy giá đêm 1, không phải đêm 0. Kết quả 800 nghìn đồng trùng với đáp án chỉ vì đêm 0 và đêm 1 đều có giá 800 nghìn đồng.

Nếu giá đêm 1 đổi thành 950 nghìn đồng (đêm 0 vẫn là 800), hiệu của mảng cũ sẽ là `1750 - 800 = 950`. Do dòng tính số đêm cũ vẫn cộng thêm 1, chương trình sẽ in:

```text
Nhận 0, trả 1: 2 đêm, 950 nghìn đồng
```

Kết quả đó sai cả số đêm lẫn cách diễn giải đoạn giá.

## 4. Lỗi số đêm

Dòng gây lỗi là:

```python
nights = checkout - checkin + 1
```

Vì đêm trả phòng không được tính, số đêm lưu trú phải là `checkout - checkin`, không cộng thêm 1.

Với khách nhận ngày 2, trả ngày 5, các đêm được tính là đêm 2, đêm 3 và đêm 4. Có `5 - 2 = 3` đêm; đêm 5 là ngày trả phòng nên không tính.

## 5. Chạy tay sau khi sửa

Mảng cộng dồn sau khi sửa:

```python
[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

- `stay_total(prefix, 5, 6) = prefix[6] - prefix[5] = 5750 - 4950 = 800` nghìn đồng.
- `stay_total(prefix, 0, 7) = prefix[7] - prefix[0] = 6500 - 0 = 6500` nghìn đồng.

## 6. 10.000 lượt báo giá trên 365 đêm

Trong trường hợp xấu nhất, mỗi lượt cộng trực tiếp toàn bộ 365 đêm cần tối đa 365 phép cộng. Với 10.000 lượt:

```text
365 × 10.000 = 3.650.000 phép cộng
```

Nếu dựng mảng cộng dồn một lần, cần 365 phép cộng để tạo mảng. Sau đó, 10.000 lượt báo giá chỉ cần 10.000 phép trừ:

```text
365 phép cộng để dựng prefix + 10.000 phép trừ để báo giá
```

Lưu ý về cách tổ chức chương trình: hàm `report(nightly, checkin, checkout)` theo chữ ký đề bài hiện tự gọi `build_prefix()` mỗi lần được gọi. Vì vậy, nếu gọi `report()` 10.000 lần riêng rẽ thì mảng vẫn bị dựng lại 10.000 lần. Để đạt đúng hiệu năng “dựng một lần, báo giá nhiều lần” trong luồng xử lý thực tế, cần gọi `build_prefix(nightly)` một lần rồi dùng lại mảng `prefix` để gọi `stay_total(prefix, checkin, checkout)` cho từng cặp ngày. Chữ ký ba hàm trong bài được giữ nguyên theo yêu cầu.

## 7. Độ phức tạp

Gọi `n` là số đêm trong danh sách:

- `build_prefix(nightly)`: duyệt qua `n` giá đúng một lần nên có thời gian `O(n)`; mảng `prefix` chứa `n + 1` phần tử nên cần bộ nhớ phụ `O(n)`.
- `stay_total(prefix, checkin, checkout)`: chỉ thực hiện một phép trừ và hai lần truy cập phần tử nên có thời gian `O(1)`; không cần bộ nhớ phụ đáng kể, tức `O(1)`.
- `report(...)`: theo cách cài đặt hiện tại, hàm dựng `prefix` rồi tính tổng nên có thời gian `O(n)` cho mỗi lần gọi và dùng `O(n)` bộ nhớ phụ. Nếu tái sử dụng mảng cộng dồn đã dựng sẵn, phần tính tổng của mỗi lượt chỉ còn `O(1)`.

## 8. Bộ dữ liệu thử

Dùng tuần mẫu:

```python
nightly = [800, 800, 950, 1200, 1200, 800, 750]
```

| Trường hợp | Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả chạy thật sau khi sửa |
|---|---:|---|---|
| Một đêm đầu tuần | (0, 1) | Đêm 0: `800` → 1 đêm, 800 nghìn đồng | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| Một đêm cuối tuần | (3, 4) | Đêm 3: `1200` → 1 đêm, 1200 nghìn đồng | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| Cả tuần | (0, 7) | `800 + 800 + 950 + 1200 + 1200 + 800 + 750 = 6500` → 7 đêm, 6500 nghìn đồng | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| Đêm cuối cùng | (6, 7) | Đêm 6: `750` → 1 đêm, 750 nghìn đồng | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| Hai đêm khác giá | (1, 3) | Đêm 1 và 2: `800 + 950 = 1750` → 2 đêm, 1750 nghìn đồng | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` |

Các kết quả chạy thật trong bảng được đối chiếu lại bằng chương trình sau khi sửa.
