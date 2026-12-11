
# PHÂN TÍCH BÀI 4: LỖI NÚT QUAY LẠI, TIẾN TỚI TRÊN TIKI

## 1. Phân tích lỗi mã nguồn hiện tại

Ban đầu:
- Trang đang xem: Trang chủ
- Ngăn quay lại: []
- Ngăn tiến tới: []

Sau khi mở Điện thoại:
- Trang đang xem: Điện thoại
- Ngăn quay lại: [Trang chủ]
- Ngăn tiến tới: []

Sau khi mở iPhone 15:
- Trang đang xem: iPhone 15
- Ngăn quay lại: [Trang chủ, Điện thoại]
- Ngăn tiến tới: []

Sau khi mở Ốp lưng:
- Trang đang xem: Ốp lưng
- Ngăn quay lại: [Trang chủ, Điện thoại, iPhone 15]
- Ngăn tiến tới: []

Sau khi quay lại lần 1:
- Trang đang xem: iPhone 15
- Ngăn quay lại: [Trang chủ, Điện thoại]
- Ngăn tiến tới: [Ốp lưng]

Sau khi quay lại lần 2:
- Trang đang xem: Điện thoại
- Ngăn quay lại: [Trang chủ]
- Ngăn tiến tới: [Ốp lưng, iPhone 15]

Sau khi tiến tới:
- Trang đang xem: iPhone 15
- Ngăn quay lại: [Trang chủ]
- Ngăn tiến tới: [Ốp lưng]

Sau khi quay lại:
- Trang đang xem: Trang chủ
- Ngăn quay lại: []
- Ngăn tiến tới: [Ốp lưng, iPhone 15]

Lỗi 1: Phương thức forward() chỉ lấy trang từ ngăn tiến tới mà không đưa trang đang xem vào ngăn quay lại. Vì vậy khi bấm Quay lại, chương trình lấy nhầm Trang chủ.

Lỗi 2: Phương thức visit() không xóa ngăn tiến tới. Khi khách mở trang mới, vẫn có thể tiến tới trang cũ.

Lỗi 3: Phương thức back() gọi pop() trực tiếp mà không kiểm tra ngăn quay lại có rỗng hay không. Điều này gây lỗi IndexError khi khách quay lại quá số trang đã mở.

## 2. Cách sửa lỗi

### Sửa forward()

Trước khi lấy trang từ ngăn tiến tới, cần đưa trang đang xem vào ngăn quay lại.

```python
def forward(self):
    if self._forward:
        self._back.append(self._current)
        self._current = self._forward.pop()
    return self._current
```

Sau khi sửa, chạy lại kịch bản:
- Trang đang xem: iPhone 15
- Ngăn quay lại: [Trang chủ, Điện thoại]
- Ngăn tiến tới: [Ốp lưng]

### Sửa visit()

Khi mở trang mới, cần xóa toàn bộ ngăn tiến tới vì khách đã chuyển sang hướng mới.

```python
def visit(self, page):
    self._forward.clear()
    self._back.append(self._current)
    self._current = page
```

### Sửa back()

Cần kiểm tra ngăn quay lại trước khi gọi pop(). Nếu ngăn rỗng thì giữ nguyên trang đang xem.

```python
def back(self):
    if self._back:
        self._forward.append(self._current)
        self._current = self._back.pop()
    return self._current
```

## 3. So sánh với DescriptionEditor

Hai lớp đều sử dụng hai ngăn xếp để quản lý thao tác.

- ProductBrowser: back() tương ứng với undo(), forward() tương ứng với redo().
- ProductBrowser: visit() tương ứng với thao tác chỉnh sửa nội dung mới.
- Khi có thao tác mới, ngăn tiến tới phải được xóa.
- Khi thực hiện quay lại hoặc tiến tới, trạng thái hiện tại phải được lưu vào ngăn xếp còn lại.

Cả hai đều tuân theo nguyên tắc LIFO (Last In, First Out).

## 4. Bốn bộ dữ liệu kiểm thử

### Test 1: Quay lại khi chưa mở trang nào

Dữ liệu:
- Trang ban đầu: Trang chủ
- Gọi back()

Kết quả mong đợi:
- Trang đang xem: Trang chủ
- Không xảy ra lỗi.

### Test 2: Tiến tới khi chưa quay lại

Dữ liệu:
- Trang ban đầu: Trang chủ
- Gọi forward()

Kết quả mong đợi:
- Trang đang xem: Trang chủ
- Không xảy ra lỗi.

### Test 3: Quay lại hết rồi tiến tới hết

Dữ liệu:
- Mở A, B, C
- Quay lại 3 lần
- Tiến tới 3 lần

Kết quả mong đợi:
- Sau khi quay lại: Trang chủ
- Sau khi tiến tới: C
- Không xảy ra lỗi khi hết trang.

### Test 4: Mở trang mới xen giữa

Dữ liệu:
- Mở A, B, C
- Quay lại 2 lần
- Mở trang D
- Gọi forward()

Kết quả mong đợi:
- Trang đang xem: D
- Ngăn tiến tới rỗng.
- Không thể tiến tới trang cũ.

## 5. Phân tích độ phức tạp Big-O

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| visit() | O(n) | clear() xóa ngăn tiến tới có n phần tử |
| back() | O(1) trung bình | append() và pop() |
| forward() | O(1) trung bình | append() và pop() |

Lưu ý:
- list.clear() có độ phức tạp O(n) theo số phần tử cần xóa.
- append() có độ phức tạp O(1) trung bình.
- pop() ở cuối list có độ phức tạp O(1).

## 6. Kết luận

Đã sửa ba lỗi trong ProductBrowser:
- forward() lưu trang hiện tại vào ngăn quay lại.
- visit() xóa ngăn tiến tới khi mở trang mới.
- back() kiểm tra ngăn quay lại trước khi lấy phần tử.

Chương trình đảm bảo hoạt động đúng theo nguyên tắc hai ngăn xếp và không phát sinh IndexError khi hết trang.
