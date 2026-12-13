# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái sang phải) | Trả về |
|---|---|---|
| Khởi tạo | [] | |
| add(YC01) | [YC01] | |
| add(YC02) | [YC01, YC02] | |
| add(YC03) | [YC01, YC02, YC03] | |
| add_urgent(GAP1) | [YC01, YC02, YC03, GAP1] | |
| serve() lần 1 | [YC01, YC02, YC03] | GAP1 |
| serve() lần 2 | [YC01, YC02] | YC03 |
| serve() lần 3 | [YC01] | YC02 |
| add(YC04) | [YC01, YC04] | |
| serve() lần 4 | [YC01] | YC04 |
| serve() lần 5 | [] | YC01 |
| serve() lần 6 | [] | Lỗi IndexError |

ADT đang hoạt động: Ngăn xếp (Stack - vào sau ra trước).

## 2. Vì sao GAP1 vẫn ra đầu tiên
- GAP1 ra đầu tiên chỉ là ngẫu nhiên vì nó được thêm vào sau cùng ngay trước khi serve() gọi pop() ở cuối phải.
- Nếu thêm một yêu cầu thường ngay sau GAP1, yêu cầu thường đó sẽ nằm sau GAP1 và bị lấy ra trước GAP1.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp
- add_urgent dùng appendleft để đưa lên đầu hàng; serve dùng popleft để lấy ở đầu hàng.
- Với hai yêu cầu gấp G1 rồi G2: G2 được thêm vào đầu sau nên đứng trước G1, do đó G2 được phục vụ trước. Điều này đúng với đặc tả.

## 4. Hàng rỗng
- Kiểm tra if not self.waiting: return None trước khi popleft() để không bị lỗi khi hàng rỗng.
- Không ghi None vào recent vì None không phải yêu cầu đã phục vụ, tránh làm trôi các mã thật gần nhất.

## 5. recent với maxlen
- Khi đã đủ 3 mã và gọi appendleft, mã cũ nhất ở cuối bên phải sẽ tự động bị bỏ.
- Nếu đổi sang append (mới nhất ở bên phải), recent_list cần đảo ngược lại: return list(reversed(self.recent)).

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: serve(), recent_list() | None, [] | None, [] |
| Chỉ yêu cầu gấp: add_urgent(G1), add_urgent(G2), serve() 2 lần | [G2, G1] | [G2, G1] |
| Thêm A..E, serve() 5 lần, recent_list() | [E, D, C] | [E, D, C] |
| Xen kẽ: add(YC01), add(YC02), serve(), add_urgent(GAP1), add(YC03), serve() 3 lần | YC01, [GAP1, YC02, YC03] | YC01, [GAP1, YC02, YC03] |

## 7. Big-O sau khi sửa
- add: O(1)
- add_urgent: O(1)
- serve: O(1)
- recent_list: O(1) (vì maxlen=3, tối đa 3 phần tử)
