# PHÂN TÍCH LỖI: KIỂM TRA TÁC DỤNG PHỤ

## 1. Phân tích lỗi sao chép dữ liệu

Chạy tay với:

```python
check_input(ai_cheapest, ([30, 10, 20], 2))
```

Mã cũ:

```python
before = list(args)
```

Sau khi thực hiện lệnh:

- `before` là một tuple được chuyển thành list mới.
- `before[0]` và `args[0]` cùng tham chiếu đến một danh sách.
- Ban đầu cả hai cùng có giá trị `[30, 10, 20]`.

Khi gọi `ai_cheapest`, lệnh `prices.sort()` sắp xếp trực tiếp danh sách ban đầu.

Sau lời gọi:

```python
before[0] = [10, 20, 30]
args[0] = [10, 20, 30]
```

Hai giá trị vẫn bằng nhau vì cùng tham chiếu đến một danh sách. Do đó phép so sánh `old != new` trả về `False`, mặc dù dữ liệu của người gọi đã bị sửa.

**Cách sửa:** Chụp riêng từng tham số. Nếu là list thì dùng `list(value)`, nếu là dict thì dùng `dict(value)`, kiểu khác giữ nguyên.

## 2. Lỗi vị trí return

Trong mã cũ:

```python
for position, (old, new) in enumerate(zip(before, args)):
    if old != new:
        return f"sửa tham số thứ {position}: {old} → {new}"
    return "giữ nguyên dữ liệu"
```

Lệnh `return "giữ nguyên dữ liệu"` đang nằm bên trong vòng lặp `for`, cùng mức thụt lề với câu lệnh `if`.

Hậu quả: Sau khi kiểm tra tham số đầu tiên và thấy không thay đổi, hàm lập tức trả về "giữ nguyên dữ liệu", không kiểm tra các tham số tiếp theo.

**Cách sửa:** Đưa lệnh trả về "giữ nguyên dữ liệu" ra ngoài vòng lặp. Chỉ trả kết quả này sau khi đã kiểm tra hết các tham số.

## 3. Lỗi số thứ tự tham số

Mã cũ sử dụng:

```python
enumerate(zip(before, args))
```

Mặc định `enumerate` bắt đầu từ 0, trong khi yêu cầu đánh số tham số từ 1.

**Cách sửa:**

```python
enumerate(zip(before, args), start=1)
```

Như vậy tham số đầu tiên được đánh số 1, tham số thứ hai được đánh số 2.

## 4. Lỗi khi hàm báo ngoại lệ

Mã cũ gọi trực tiếp:

```python
func(*args)
```

Khi chạy `ai_first([])`, câu lệnh `prices[0]` gây ra `IndexError`. Ngoại lệ không được xử lý nên chương trình dừng và không in được kết quả.

**Cách sửa:** Dùng `try/except Exception` để ghi nhận tên loại lỗi, sau đó vẫn tiếp tục so sánh các tham số.

Với `ai_first([])`, kết quả mong đợi:

```text
giữ nguyên dữ liệu (hàm báo IndexError)
```

Một trường hợp vừa sửa dữ liệu vừa báo lỗi:

```python
def change_then_error(items):
    items.append(100)
    raise ValueError("Lỗi thử nghiệm")
```

Khi gọi:

```python
check_input(change_then_error, ([1, 2],))
```

Kết quả mong đợi:

```text
sửa tham số thứ 1: [1, 2] → [1, 2, 100] (hàm báo ValueError)
```

Điều này cho thấy dù hàm báo lỗi, công cụ vẫn phải kiểm tra tác dụng phụ.

## 5. Phân tích tác dụng phụ của bốn hàm AI

### 5.1. Hàm ai_cheapest

Mã hiện tại:

```python
prices.sort()
return prices[:k]
```

Hàm gọi `sort()` nên làm thay đổi danh sách giá ban đầu.

Cách viết không sửa dữ liệu người gọi:

```python
return sorted(prices)[:k]
```

### 5.2. Hàm ai_merge

Mã hiện tại:

```python
for order in night_orders:
    day_orders.append(order)
return day_orders
```

Hàm thêm từng đơn ca đêm trực tiếp vào danh sách ca ngày.

Cách viết không sửa dữ liệu người gọi:

```python
return day_orders + night_orders
```

### 5.3. Hàm ai_restock

Mã hiện tại:

```python
stock[code] = stock.get(code, 0) + quantity
return stock
```

Hàm cập nhật trực tiếp từ điển tồn kho ban đầu.

Cách viết không sửa dữ liệu người gọi:

```python
new_stock = dict(stock)
new_stock[code] = new_stock.get(code, 0) + quantity
return new_stock
```

### 5.4. Hàm ai_first

Mã hiện tại:

```python
return prices[0]
```

Hàm chỉ đọc phần tử đầu tiên, không sửa danh sách nên không có tác dụng phụ.

Tuy nhiên, nếu danh sách rỗng thì hàm báo `IndexError`. Đây là lỗi truy cập phần tử, không phải lỗi sửa dữ liệu.

## 6. Vì sao ai_merge với danh sách ca đêm rỗng được báo giữ nguyên dữ liệu?

Khi gọi:

```python
ai_merge([101, 102], [])
```

Vòng lặp:

```python
for order in night_orders:
    day_orders.append(order)
```

không chạy lần nào vì `night_orders` rỗng.

Danh sách `day_orders` vẫn giữ nguyên `[101, 102]`.

Vì vậy công cụ báo:

```text
giữ nguyên dữ liệu
```

Kết quả này đúng với lần chạy thử đó. Tuy nhiên, nó không chứng minh hàm luôn không có tác dụng phụ.

Điều này cho thấy cần chọn dữ liệu thử có khả năng kích hoạt hành vi cần kiểm tra. Với `ai_merge`, cần thử danh sách ca đêm có ít nhất một phần tử để phát hiện việc sửa danh sách ca ngày.

## 7. Năm bộ thử bổ sung cho check_input

### Bộ thử 1: Hàm sửa tham số thứ hai

```python
def change_second(first, second):
    second.append(3)

check_input(change_second, ([1], [2]))
```

Kết quả mong đợi:

```text
sửa tham số thứ 2: [2] → [2, 3]
```

### Bộ thử 2: Hàm sửa cả hai tham số

```python
def change_both(first, second):
    first.append(10)
    second.append(20)

check_input(change_both, ([1], [2]))
```

Kết quả mong đợi:

```text
sửa tham số thứ 1: [1] → [1, 10]
```

Công cụ phải trả về tham số đầu tiên bị sửa theo thứ tự.

### Bộ thử 3: Tham số không phải list

```python
def do_nothing(number):
    return number * 2

check_input(do_nothing, (10,))
```

Kết quả mong đợi:

```text
giữ nguyên dữ liệu
```

Tham số kiểu số nguyên được giữ nguyên giá trị khi chụp dữ liệu.

### Bộ thử 4: Hàm không có tham số

```python
def no_argument():
    return "OK"

check_input(no_argument, ())
```

Kết quả mong đợi:

```text
giữ nguyên dữ liệu
```

Không có tham số nên vòng lặp kiểm tra không chạy. Công cụ vẫn trả về kết quả bình thường.

### Bộ thử 5: Hàm sửa rồi trả lại như cũ

```python
def change_then_restore(items):
    items.append(3)
    items.pop()

check_input(change_then_restore, ([1, 2],))
```

Kết quả mong đợi:

```text
giữ nguyên dữ liệu
```

Sau khi hàm chạy xong, danh sách trở lại giá trị ban đầu. Công cụ chỉ so sánh trạng thái trước và sau lời gọi nên không phát hiện thay đổi tạm thời ở giữa.

## 8. Kết luận

Lỗi chính nằm trong hàm `check_input`, không nằm ở năm hàm dùng làm dữ liệu thử.

Các lỗi gồm:

1. Chụp dữ liệu chưa đúng vì chỉ sao chép tuple chứa tham số, không sao chép từng list và dict.
2. Lệnh trả về "giữ nguyên dữ liệu" đặt sai vị trí, khiến công cụ chỉ kiểm tra tham số đầu tiên.
3. Số thứ tự tham số bắt đầu từ 0 thay vì 1.
4. Không xử lý ngoại lệ nên chương trình dừng khi hàm được kiểm tra báo lỗi.

Sau khi sửa, công cụ có thể kiểm tra từng tham số, phát hiện tác dụng phụ và vẫn trả kết quả khi hàm được kiểm tra báo ngoại lệ.