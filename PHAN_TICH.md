# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi chèn: `_size = 3`, `_capacity = 4`, `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`, chèn vào `index = 1`.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| `j = 1` | `self._data[2] = self._data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', None]` |
| `j = 2` | `self._data[3] = self._data[2]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']` |

Sau vòng lặp, mã gán `self._data[1] = "Chợ Lớn"` và tăng `_size = 4`, nên `_data` trở thành `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']`.

**Vòng làm mất "Sân bay":** Vòng `j = 1` đã ghi đè `"Bến Thành"` lên ô `2` (đang chứa `"Sân bay"`), làm mất điểm dừng cuối cùng.

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng dịch phải đi từ cuối về đầu (`j` từ `self._size` xuống `index + 1`):

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay lại trên `['Đón khách', 'Bến Thành', 'Sân bay', None]` (`_size = 3`, chèn `"Chợ Lớn"` vào `index = 1`):
- `j = 3`: `_data[3] = _data[2]` ("Sân bay") $\rightarrow$ `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']`, `moves = 1`.
- `j = 2`: `_data[2] = _data[1]` ("Bến Thành") $\rightarrow$ `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']`, `moves = 2`.
- Gán `_data[1] = "Chợ Lớn"` và tăng `_size = 4` $\rightarrow$ `_data = ['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`.
- **Số lần dịch:** `2` lần (`self.moves` tăng thêm `2`).

## 3. Vì sao lần chèn thứ hai báo IndexError

- Sau lần chèn đầu tiên ("Chợ Lớn" vào chỉ số 1), mảng có `_size = 4` và `_capacity = 4` (mảng đã đầy, không còn ô trống `None`).
- Ở lần chèn thứ hai (`route.insert(-1, "Quận 3")`), mã hiện tại không kiểm tra `_size == _capacity` để gọi `_resize`, mà chạy thẳng vòng dịch với `j` chạy tới `self._size - 1 = 3`, nên thực hiện phép gán `self._data[j + 1] = self._data[4]`.
- Vì `len(self._data) == 4` (chỉ số hợp lệ chỉ từ `0` đến `3`), việc gán vào chỉ số `4` gây ra `IndexError: list assignment index out of range`.

## 4. Chỉ số âm

- Mã hiện tại không xử lý chỉ số âm (`index < 0` giữ nguyên âm). Khi gọi `route.insert(-1, "Quận 3")` với `_size = 4`, vòng `for j in range(-1, 4)` chạy các giá trị `j = -1, 0, 1, 2, 3`; ở `j = -1`, `self._data[0] = self._data[-1]` lấy nhầm phần tử cuối `_data[-1]` thay vì dịch các phần tử từ cuối lên.
- Theo đặc tả giống `list.insert`: với độ dài hiện tại $n = \text{self.\_size}$, chỉ số âm tính từ cuối bằng cách cộng thêm `self._size` (`index += self._size`); ví dụ `index = -1` trên lộ trình dài `4` thành `-1 + 4 = 3` (chèn ngay trước phần tử cuối cùng ở chỉ số `3`).
- Nếu sau khi cộng `self._size` mà `index < 0` (ví dụ `index = -99`, nhỏ hơn `-len`), ta kẹp về `index = 0` để chèn vào đầu danh sách.

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có 6 điểm dừng (`_size = 6`):

| Chèn vào | Số tham chiếu dịch |
|---|---|
| `0` | `6` (`6 - 0`) |
| `2` | `4` (`6 - 2`) |
| `len` | `0` (`6 - 6`) |

- **Trường hợp tốt nhất:** $O(1)$ (khi chèn vào cuối danh sách `index >= _size` và vùng lưu trữ còn chỗ trống, không phải dịch phần tử nào; nếu phải `_resize` thì chi phí mở rộng là $O(n)$).
- **Trường hợp xấu nhất:** $O(n)$ (khi chèn vào đầu danh sách `index == 0` phải dịch cả $n$ phần tử, và/hoặc phải cấp phát sao chép mảng mới khi đầy).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng (`len = 0`), `insert(0, "Điểm đầu")` | `stops() == ["Điểm đầu"]`, `len == 1`, `moves == 0` | Đạt: `["Điểm đầu"]`, `len == 1`, `moves == 0` |
| Chèn khi đầy (`_size == 4, _capacity == 4`), `insert(2, "Giữa")` | Tự động `_resize(8)`, dịch `2` phần tử, đủ `5` điểm | Đạt: `_capacity == 8`, đủ `5` điểm, `moves == 2` |
| Chỉ số âm (`insert(-1, "Quận 3")` khi `len = 4`; `insert(-99, "Đầu")`) | `insert(-1, ...)` chèn trước điểm cuối; `insert(-99, ...)` chèn đầu | Đạt: chèn đúng vị trí trước cuối và đầu lộ trình |
| Chỉ số vượt (`insert(99, "Về nhà")` khi `len = 6`) | Kẹp `index` về `len` (`6`), chèn vào cuối, `moves` không đổi | Đạt: chèn vào cuối, `len == 7`, `moves` giữ nguyên |