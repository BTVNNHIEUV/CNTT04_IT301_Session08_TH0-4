# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử | bấm `1` rồi bấm `1` (mới nhất trước) hoặc `2` (cũ nhất trước), đều là chuỗi | bấm `1` thì in `to_text_backward()` và `<size> mục`, bấm `2` thì in `to_text()` và `<size> mục`. Bẫy 1: đi xuôi và đi ngược ra cùng các phim, `head.prev` và `tail.next` là `None`. Rỗng thì in `None` và `0 mục` | bấm khác `1`, `2` (bẫy 5) thì in `Lựa chọn không hợp lệ.` rồi quay lại menu |
| 2. Xem một phim | bấm `2` rồi nhập tên phim (chuỗi) | cắt khoảng trắng hai đầu rồi thêm vào cuối, in `Đã ghi <tên> vào lịch sử.`. Bẫy 3: đang có 6 mục mà xem thêm thì tự bỏ mục ở `head` và in thêm `Đã bỏ mục cũ nhất: <tên>.` | tên rỗng hoặc dài hơn 40 ký tự (bẫy 5) thì in `Lỗi: Tên phim phải có từ 1 đến 40 ký tự`, lịch sử giữ nguyên |
| 3. Xóa mục vừa xem | bấm `3` (chuỗi) | bỏ node `tail`, giảm `size` đi 1, in `Đã xóa <tên> khỏi lịch sử.`. Bẫy 2: còn 1 node thì xóa xong `head` và `tail` về `None`, `size` về 0 | danh sách rỗng (bẫy 4): `remove_last` báo `IndexError("danh sách rỗng, không có phần tử để xóa")`, chương trình in `Lỗi: Lịch sử xem đang trống` |
| 4. Nhập mục cũ | bấm `4` rồi nhập tên phim (chuỗi) | kiểm tra tên trước, thêm vào đầu (`head`), tăng `size` lên 1, in `Đã nhập <tên> vào đầu lịch sử.` | tên sai (bẫy 5) thì in `Lỗi: Tên phim phải có từ 1 đến 40 ký tự`. Đủ 6 mục (bẫy 3) thì in `Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ` |
| 5. Thoát | bấm `5` (chuỗi) | in `Hẹn gặp lại trên Galaxy Play!` rồi dừng | không có |
| Menu chính | bấm phím khác `1`..`5` (bẫy 5) | không có | in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện lại menu |

## 2. Luồng chương trình

1. Gọi `make_history()` để tạo sẵn 4 phim mẫu, `size` bằng 4
2. Lặp lại việc in menu chính và đọc lựa chọn, bỏ khoảng trắng hai đầu
3. Chọn `1` thì in `1. Mới nhất trước  2. Cũ nhất trước` và đọc tiếp lựa chọn thứ tự: `1` in `to_text_backward()`, `2` in `to_text()`, kèm dòng `<size> mục`, còn lại in `Lựa chọn không hợp lệ.`
4. Chọn `2` thì đọc tên phim, gọi `watch`: in `Đã ghi <tên> vào lịch sử.`, nếu có mục bị đẩy ra thì in thêm `Đã bỏ mục cũ nhất: <tên>.`, gặp `ValueError` thì in `Lỗi: <thông báo>`
5. Chọn `3` thì gọi `undo_last`: in `Đã xóa <tên> khỏi lịch sử.`, nếu rỗng gặp `ValueError` thì in `Lỗi: <thông báo>`
6. Chọn `4` thì đọc tên phim, gọi `import_old`: in `Đã nhập <tên> vào đầu lịch sử.`, gặp `ValueError` thì in `Lỗi: <thông báo>`
7. Chọn `5` thì in `Hẹn gặp lại trên Galaxy Play!` rồi thoát vòng lặp
8. Nhập khác `1`..`5` thì in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi quay lại bước 2

## 3. Sơ đồ prev, next

### Khi có 3 node (`A <-> B <-> C`)

Trước khi xóa (`size = 3`):

```text
head                              tail
  |                                 |
  v                                 v
None <- [A] <---> [B] <---> [C] -> None
```

Sau `remove_first()` (trả về `"A"`, `size = 2`, đẩy `head = head.next` rồi cho `head.prev = None`):

```text
head                tail
  |                   |
  v                   v
None <- [B] <---> [C] -> None
```

Sau `remove_last()` từ 3 node ban đầu (trả về `"C"`, `size = 2`, lùi `tail = tail.prev` rồi cho `tail.next = None`):

```text
head                tail
  |                   |
  v                   v
None <- [A] <---> [B] -> None
```

### Khi có 1 node (`A`)

Trước khi xóa (`size = 1`):

```text
head, tail
    |
    v
None <- [A] -> None
```

Sau `remove_first()` hoặc `remove_last()` (trả về `"A"`, `size = 0`, vì `head` và `tail` là cùng một node nên đưa cả hai về `None`):

```text
head = None
tail = None
size = 0
```

## 4. Danh sách đơn và danh sách đôi

| Thao tác | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú |
|---|---|---|---|
| `add_first` | `O(1)` | `O(1)` | chỉ đổi `head`, nếu rỗng thì gán thêm `tail` |
| `add_last` | `O(1)` nếu có `tail`, `O(n)` nếu không | `O(1)` | nối thẳng vào sau `tail` rồi dời `tail` |
| `remove_first` | `O(1)` | `O(1)` | dời `head` sang node kế, danh sách đôi gán thêm `head.prev = None` |
| `remove_last` | `O(n)` | `O(1)` | danh sách đơn phải chạy từ `head` để tìm node trước `tail`, danh sách đôi lùi thẳng qua `tail.prev` |
| In mới nhất trước | `O(n)` (phải đảo hoặc đi lùi lại) | `O(n)` | danh sách đôi đi ngược từ `tail` theo `prev` luôn, không cần đảo |

Bộ nhớ thêm mỗi node: danh sách đơn giữ 1 liên kết (`next`), còn danh sách đôi giữ 2 liên kết (`prev` và `next`) nên mỗi node tốn thêm 1 con trỏ
