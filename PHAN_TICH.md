# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm                | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ              | Trả về trong các bẫy                              |
| ------------------ | ---------------------- | ------------------------------ | ------------------------------------------------- |
| `find_transaction` | list[str], str, int    | Vị trí giao dịch đầu tiên      | Bẫy 1<br />Bẫy 2<br />Bẫy 3<br />Bẫy 4<br />Bẫy 5 |
| `count_matches`    | list[str], str, int    | Trả về số giao dịch            | Bẫy 1<br />Bẫy 2<br />Bẫy 3<br />Bẫy 4<br />Bẫy 5 |
| `search_message`   | list[str], str         | Trả về thông báo cho nhân viên | Bẫy 1<br />Bẫy 2<br />Bẫy 3<br />Bẫy 4<br />Bẫy 5 |

## 2. Ba câu hỏi kiểm tra

| Câu hỏi       | find_transaction                                                                                                        | count_matches                                              |
| ------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Cơ sở         | normalize(target) == "" => -1<br />index >= len(codes) => -1<br />normalize(codes[index]) == normalize(target) => index | normalize(target) == "" => 0<br />index >= len(codes) => 0 |
| Phần ghép     | find_transaction(codes, target, index + 1)                                                                              | count_matches(codes, target, index + 1)                    |
| Tiến về cơ sở | Tăng thêm 1 sau mỗi bước, tiến dần tới hoặc gặp phần tử khớp                                                            | Tăng thêm sau mỗi bước, tiến dần tới                       |

## 3. Cắt list và truyền vị trí

| Cách        | Số phần tử bị sao chép với n giao dịch                         |
| ----------- | -------------------------------------------------------------- |
| `codes[1:]` | (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2} phần tử |
| `index`     | phần tử bị sao chép                                            |

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")

Gọi find_transaction(["A", "B", "C"], "C", index=0): "A" != "C" -> gọi tiếp index=1

Gọi find_transaction(["A", "B", "C"], "C", index=1): "B" != "C" -> gọi tiếp index=2

Gọi find_transaction(["A", "B", "C"], "C", index=2): "C" == "C" (trường hợp cơ sở) -> trả về 2

Quay lên index=1: nhận 2 -> trả về 2 - Quay lên index=0: nhận 2 -> trả về 2

Kết quả cuối cùng: 2

## 5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch

Call stack sâu nhất khi tìm mã ở dòng 600 (index = 599): gồm khoảng 600 khung gọi xếp chồng từ đáy lên đỉnh: index=0 -> index=1 -> ... -> index=598 -> index=599

Khi có 5.000 giao dịch: Độ sâu đệ quy có thể chạm ~5.000 khung gọi, vượt quá sys.getrecursionlimit() (mặc định ~1000) và gây RecursionError: maximum recursion depth exceeded.

Cách xử lý: Chuyển sang cài đặt vòng lặp (dùng biến chỉ số index) để đạt độ phức tạp thời gian O(n) và không gian phụ O(1), tránh tràn call stack với dữ liệu lớn

## 6. Độ phức tạp

| Hàm              | Thời gian | Bộ nhớ phụ |
| ---------------- | --------- | ---------- |
| find_transaction | O(n)      | call stack |
| count_matches    | O(n)      | call stack |
| search_message   | O(n)      | call stack |
