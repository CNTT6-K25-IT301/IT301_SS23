# Phân tích lỗi: hàm đo hiệu năng

## 1. Tính tay thời gian thật ở n = 1.000

Theo hàm `scan_catalog`, thời gian quét danh mục gồm thời gian xử lý và thời gian máy làm chậm:

```python
0.002 * len(catalog) / 1000 + NOISE[RUNS[0] % 5]
```

Với n = 1.000:

- Thời gian quét cơ bản: `0.002 * 1000 / 1000 = 0.002 giây`.
- Đổi ra mili giây: `0.002 * 1000 = 2 ms`.
- Nhiễu của 5 lần chạy lần lượt: 4 ms, 0 ms, 1 ms, 0.5 ms, 2 ms.

Thời gian từng lần chạy:

| Lần chạy | Thời gian cơ bản | Nhiễu | Tổng thời gian |
|---|---:|---:|---:|
| 1 | 2 ms | 4 ms | 6 ms |
| 2 | 2 ms | 0 ms | 2 ms |
| 3 | 2 ms | 1 ms | 3 ms |
| 4 | 2 ms | 0.5 ms | 2.5 ms |
| 5 | 2 ms | 2 ms | 4 ms |

Thời gian nhỏ nhất là 2 ms.

## 2. Lỗi bấm giờ cả phần tạo dữ liệu

Trong mã cũ:

```python
start = clock()
data = make_input(n)
func(data)
elapsed = clock() - start
```

Lệnh `make_input(n)` nằm giữa hai lần đọc đồng hồ nên thời gian tạo dữ liệu cũng bị tính vào kết quả đo.

Theo hàm `load_catalog`, tạo 1.000 mã hàng mất 0.05 giây, tương đương 50 ms.

Như vậy, kết quả đo bị cộng thêm thời gian tạo dữ liệu, không phản ánh riêng thời gian thực hiện hàm cần kiểm tra.

Cách sửa: Đưa `data = make_input(n)` ra ngoài vòng lặp đo thời gian và đặt trước lệnh `start = clock()`.

## 3. Lỗi giữ sai lần chạy

Mã cũ:

```python
best = 0

if elapsed > best:
    best = elapsed
```

Điều kiện `elapsed > best` khiến chương trình giữ thời gian lớn nhất.

Trong khi đó, yêu cầu là giữ lần chạy có thời gian nhỏ nhất để giảm ảnh hưởng của việc máy bị chậm.

Cách sửa:

```python
best = None

if best is None or elapsed < best:
    best = elapsed
```

Như vậy, chương trình sẽ lưu kết quả nhỏ nhất trong các lần chạy.

## 4. Lỗi đơn vị

Đồng hồ `clock()` trả về thời gian theo giây, nhưng yêu cầu của bài là mili giây.

Mã cũ:

```python
elapsed = clock() - start
```

Cách sửa:

```python
elapsed = (clock() - start) * 1000
```

Nhân với 1.000 để chuyển đổi từ giây sang mili giây.

## 5. Bảng số đo sau khi sửa

Với dữ liệu mẫu, mỗi kích thước được tạo một lần và hàm `scan_catalog` chạy 5 lần.

| n | Thời gian từng lần chạy (ms) | Lần được giữ | Tỉ lệ |
|---|---|---|---|
| 1.000 | 6; 2; 3; 2.5; 4 | Lần 2: 2 ms | — |
| 2.000 | 8; 4; 5; 4.5; 6 | Lần 2: 4 ms | x2.0 |
| 4.000 | 12; 8; 9; 8.5; 10 | Lần 2: 8 ms | x2.0 |
| 8.000 | 20; 16; 17; 16.5; 18 | Lần 2: 16 ms | x2.0 |

Nhận xét:

- Thời gian nhỏ nhất được chọn ở mỗi kích thước.
- Khi kích thước dữ liệu tăng gấp đôi, thời gian quét cơ bản cũng tăng gấp đôi.
- Tỉ lệ thời gian giữa các dòng liên tiếp là x2.0.

## 6. Vì sao truyền đồng hồ vào hàm

Tham số `clock` cho phép truyền một hàm đọc thời gian vào `measure`.

Có hai trường hợp:

- Nếu không truyền `clock`, chương trình sử dụng `time.perf_counter` để đo thời gian thực tế.
- Nếu truyền `CLOCK.now`, chương trình sử dụng đồng hồ giả lập để kiểm tra kết quả một cách ổn định và có thể dự đoán.

Việc truyền đồng hồ giúp kiểm thử không phụ thuộc vào tốc độ máy tính, hạn chế sai lệch do môi trường chạy và dễ kiểm tra các trường hợp thời gian cụ thể.

## 7. Bộ dữ liệu thử

| Tình huống | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Không truyền đồng hồ | Sử dụng `time.perf_counter` | Đạt |
| Tạo dữ liệu một lần cho mỗi kích thước | `make_input` chỉ được gọi một lần với mỗi n | Đạt |
| Chạy hàm nhiều lần | Hàm được gọi đúng `repeat` lần cho mỗi n | Đạt |
| Giữ lần chạy nhỏ nhất | Chọn thời gian nhỏ nhất trong các lần đo | Đạt |
| Đổi giây sang mili giây | Nhân thời gian với 1.000 | Đạt |
| Truyền đồng hồ giả lập | Kết quả đo theo giá trị đồng hồ giả lập | Đạt |

## 8. Kết luận

Hàm `measure` ban đầu có ba lỗi chính:

1. Tính cả thời gian tạo dữ liệu vào thời gian đo.
2. Giữ thời gian lớn nhất thay vì thời gian nhỏ nhất.
3. Chưa chuyển đổi đơn vị từ giây sang mili giây.

Sau khi sửa, dữ liệu được tạo một lần cho mỗi kích thước, hàm được chạy đúng số lần yêu cầu và kết quả đo được chuyển sang mili giây, giữ lần chạy nhanh nhất.