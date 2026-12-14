# Phân tích và thiết kế: phát hiện danh sách phát bị lặp vòng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `has_loop_v1(head)` | `head`: `Node` hoặc `None` | `False` nếu đi tới `None`; `True` nếu gặp lại đúng node đã duyệt | Bẫy 1, 2 và 5: `True`; bẫy 3: `False`; bẫy 4: `False` |
| `has_loop_v2(head)` | `head`: `Node` hoặc `None` | Giống `has_loop_v1`, nhưng dùng hai con trỏ tốc độ khác nhau | Bẫy 1, 2 và 5: `True`; bẫy 3: `False`; bẫy 4: `False` |
| `count_message(head)` | `head`: `Node` hoặc `None` | Chuỗi `Danh sách phát có N bài.` nếu danh sách kết thúc ở `None` | Bẫy 3: `Danh sách phát đang trống.` khi `head=None`; bẫy 1, 2, 5: `Danh sách phát bị lặp vòng, không thể đếm.`; bẫy 4: vẫn đếm đủ số node |

**Lưu ý:** Lặp vòng là quay lại cùng một đối tượng `Node`, không phải gặp lại cùng chuỗi `value`. Hai hàm phát hiện chỉ đọc `next`, không sửa node và không dựa vào `size`/`tail`.

## 2. Giải pháp 1 – Tập hợp node đã thăm (visited set)

**Ý tưởng:** Duyệt lần lượt từ `head` và lưu mỗi node đã đi qua vào một tập hợp. Trước khi lưu node hiện tại, kiểm tra node đó đã nằm trong tập hợp chưa; nếu có thì danh sách có vòng, nếu gặp `None` thì không có vòng.

**Hình minh họa trên danh sách bị vòng về ZM003:**

```text
ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005
                     ^                 |
                     +-----------------+

Lượt duyệt: ZM001, ZM002, ZM003, ZM004, ZM005, ZM003
Tại lần gặp ZM003 thứ hai: node đã có trong visited => True.
```

**Mã giả:**

```text
visited = tập rỗng
current = head

while current khác None:
    nếu current thuộc visited:
        trả về True
    thêm current vào visited
    current = current.next

trả về False
```

**Vì sao giải pháp này luôn dừng:** Mỗi node mới chỉ được duyệt một lần. Nếu không có vòng, danh sách hữu hạn sẽ dẫn tới `None`; nếu có vòng, lần quay lại node đầu tiên trong chu trình sẽ được phát hiện và hàm trả về `True`. Không cần đặt giới hạn số bước.

## 3. Giải pháp 2 – Hai con trỏ Floyd (slow/fast)

**Ý tưởng:** Đặt hai con trỏ cùng ở `head`; mỗi vòng lặp, `slow` đi một node còn `fast` đi hai node. Nếu có chu trình, con trỏ nhanh sẽ đuổi kịp con trỏ chậm; nếu không có chu trình, `fast` hoặc `fast.next` sẽ là `None`.

**Hình minh họa trên danh sách bị vòng về ZM003:**

```text
ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005
                     ^                 |
                     +-----------------+

Ban đầu:       slow, fast cùng ở ZM001
Sau bước 1:    slow ở ZM002; fast ở ZM003
Sau bước 2:    slow ở ZM003; fast ở ZM005
Sau bước 3:    slow ở ZM004; fast ở ZM004
Hai con trỏ gặp nhau => True.
```

**Mã giả:**

```text
slow = head
fast = head

while fast khác None và fast.next khác None:
    slow = slow.next
    fast = fast.next.next
    nếu slow chính là fast:
        trả về True

trả về False
```

**Vì sao giải pháp này luôn dừng:** Nếu danh sách không có vòng, `fast` tiến về cuối và điều kiện vòng lặp không còn đúng. Nếu có vòng, sau khi hai con trỏ vào chu trình, khoảng cách giữa chúng giảm theo modulo độ dài chu trình; cuối cùng chúng gặp nhau. Vì vậy thuật toán trả kết quả sau hữu hạn bước.

## 4. So sánh

| Tiêu chí | Giải pháp 1 – visited set | Giải pháp 2 – Floyd |
|---|---|---|
| Thời gian (Big-O) | `O(n)` | `O(n)` |
| Bộ nhớ dùng thêm (Big-O) | `O(n)` – lưu các node đã thăm | `O(1)` – chỉ dùng hai con trỏ |
| Luôn dừng? | Có. Node đã gặp được phát hiện ngay; danh sách không vòng sẽ tới `None`. | Có. Không vòng thì con trỏ nhanh tới `None`; có vòng thì hai con trỏ gặp nhau. |
| Dễ đọc, dễ bảo trì | Trực quan, dễ hiểu; cần hiểu rằng tập hợp lưu danh tính node. | Ít bộ nhớ nhưng ý tưởng hai tốc độ và chứng minh gặp nhau khó hiểu hơn một chút. |
| Phù hợp với bối cảnh | Dễ kiểm tra, nhưng lưu tới 10.000 tham chiếu node, tốn bộ nhớ hơn trên điện thoại. | Phù hợp nhất: thời gian tuyến tính, bộ nhớ phụ hằng số, không sửa danh sách. |

**Ước lượng với danh sách 10.000 bài không lặp vòng:**

- Giải pháp 1: tập `visited` phải ghi nhớ **10.000 node** trước khi gặp `None`.
- Giải pháp 2: chỉ ghi nhớ **2 tham chiếu node** (`slow`, `fast`), không tăng theo số bài.

**Giải pháp chọn cho `count_message`:** Chọn `has_loop_v2` (Floyd). Cả hai cách đều có thời gian `O(n)`, nhưng Floyd chỉ dùng `O(1)` bộ nhớ phụ thay vì phải lưu 10.000 node. Đây là lựa chọn phù hợp hơn cho chức năng chạy mỗi lần mở danh sách phát trên điện thoại. Sau khi xác nhận không có vòng, `count_message` mới duyệt lần nữa để đếm; tổng thời gian vẫn là `O(n)`.

## 5. Chạy tay

Ký hiệu: `A=ZM001`, `B=ZM002`, `C=ZM003`, `D=ZM004`, `E=ZM005`. Danh sách vòng có `E.next = C`.

### Giải pháp 1, danh sách bình thường

| Bước | `current` | `visited` sau bước | Kết quả |
|---|---|---|---|
| 0 | A | `{}` | Chưa kết luận |
| 1 | A | `{A}` | Sang B |
| 2 | B | `{A, B}` | Sang C |
| 3 | C | `{A, B, C}` | Sang D |
| 4 | D | `{A, B, C, D}` | Sang E |
| 5 | E | `{A, B, C, D, E}` | Sang `None` |
| 6 | `None` | `{A, B, C, D, E}` | Trả về `False` |

### Giải pháp 1, danh sách bị lặp vòng về ZM003

| Bước | `current` | `visited` sau bước | Kết quả |
|---|---|---|---|
| 0 | A | `{}` | Chưa kết luận |
| 1 | A | `{A}` | Sang B |
| 2 | B | `{A, B}` | Sang C |
| 3 | C | `{A, B, C}` | Sang D |
| 4 | D | `{A, B, C, D}` | Sang E |
| 5 | E | `{A, B, C, D, E}` | `E.next` là C |
| 6 | C | Không đổi | C đã có trong `visited`, trả về `True` |

### Giải pháp 2, danh sách bình thường

| Bước | `slow` sau bước | `fast` sau bước | Kết quả |
|---|---|---|---|
| 0 | A | A | Khởi tạo |
| 1 | B | C | Chưa gặp nhau |
| 2 | C | E | Chưa gặp nhau |
| 3 | D | `None` | `fast` đã tới cuối; vòng lặp dừng, trả về `False` |

### Giải pháp 2, danh sách bị lặp vòng về ZM003

| Bước | `slow` sau bước | `fast` sau bước | Kết quả |
|---|---|---|---|
| 0 | A | A | Khởi tạo |
| 1 | B | C | Chưa gặp nhau |
| 2 | C | E | Chưa gặp nhau |
| 3 | D | D | `slow is fast`, trả về `True` |

**Kết luận:** Hai giải pháp cho cùng kết quả và đều không thay đổi liên kết của danh sách. `has_loop_v2` được dùng trong `count_message` để tiết kiệm bộ nhớ phụ.
