
# Phân tích lỗi: số cách đi trò chơi "Lì xì"

## 1. Liệt kê tay; giá trị đúng của cơ sở

| Số ô | Các cách đi | Số cách |
|---|---|---|
| 2 | 1-1, 2 | 2 |
| 3 | 1-1-1, 1-2, 2-1 | 3 |
| 4 | 1-1-1-1, 1-1-2, 1-2-1, 2-1-1, 2-2 | 5 |

Cơ sở đúng:

- route_count(0) = 1 vì người chơi đã ở đích, không cần đi lượt nào.
- route_count(1) = 1 vì chỉ có một cách tiến 1 ô.
- Nếu cells < 0 thì trả về 0 vì số ô âm không có ý nghĩa.

Trường hợp cơ sở return cells sai vì khi cells = 0 thì hàm trả về 0 thay vì 1. Ngoài ra, khi cells âm thì hàm trả về chính số âm thay vì 0.

## 2. Ba câu hỏi kiểm tra (mã hiện tại); cells âm

Câu 1: Trường hợp cơ sở trả đúng chưa?

Chưa đúng. Điều kiện if cells <= 1 và return cells làm cho:
- cells = 1 trả về 1 (đúng).
- cells = 0 trả về 0 (sai, phải là 1).
- cells âm trả về số âm (sai, phải là 0).

Câu 2: Từ kết quả bài toán nhỏ hơn, phần ghép ra kết quả đúng chưa?

Đúng. Công thức return route_count(cells - 1) + route_count(cells - 2) đúng vì mỗi lượt người chơi chỉ có thể tiến 1 ô hoặc 2 ô.

Câu 3: Mỗi lần gọi có tiến về trường hợp cơ sở không?

Có. Mỗi lần gọi tiếp theo đều giảm cells đi 1 hoặc 2 nên sẽ tiến đến trường hợp cơ sở.

Với cells âm, mã hiện tại trả về chính giá trị cells. Ví dụ route_count(-3) trả về -3, không đúng yêu cầu.

## 3. Cây lời gọi route_count(5)

Cây lời gọi của mã hiện tại:

```text
route_count(5)
├── route_count(4)
│   ├── route_count(3)
│   │   ├── route_count(2)
│   │   │   ├── route_count(1)
│   │   │   └── route_count(0)
│   │   └── route_count(1)
│   └── route_count(2)
│       ├── route_count(1)
│       └── route_count(0)
└── route_count(3)
    ├── route_count(2)
    │   ├── route_count(1)
    │   └── route_count(0)
    └── route_count(1)
```

Nhận xét:

- route_count(3) xuất hiện 2 lần.
- route_count(2) xuất hiện 3 lần.

Các bài toán con bị tính đi tính lại nhiều lần, gây lãng phí thời gian.

## 4. Số lời gọi đo được

Sử dụng một biến đếm toàn cục để đếm số lần hàm được gọi.

| n | Số lời gọi |
|---|---|
| 10 | 177 |
| 20 | 21891 |
| 25 | 242785 |

Vì sao bản đồ 40 ô đứng yên:

Vì hàm đệ quy gọi chính nó hai lần với hai bài toán con chồng lấn nhau. Nhiều giá trị bị tính đi tính lại, làm số lời gọi tăng theo hàm mũ, có độ phức tạp thời gian O(2^n).

Khi n tăng lên 40 hoặc 80, số lần gọi hàm tăng rất lớn khiến chương trình mất nhiều thời gian xử lý và màn hình bị đứng.

## 5. Cách cải thiện đã chọn; số lần tính với 80 ô; Big-O

Chọn phương pháp ghi nhớ kết quả bằng @lru_cache(maxsize=None) từ thư viện functools.

Cách hoạt động:

- Khi tính một giá trị cells lần đầu, hàm lưu kết quả vào bộ nhớ đệm.
- Khi gặp lại giá trị cells đó, hàm lấy kết quả đã lưu thay vì tính lại.
- Nhờ vậy, mỗi giá trị chỉ cần tính một lần.

Với bản đồ 80 ô:

- Các giá trị cần tính là từ 0 đến 80.
- Có tổng cộng 81 giá trị khác nhau.
- Số lần tính thật sự: 81 lần.
- Độ phức tạp thời gian: O(n).
- Độ phức tạp bộ nhớ: O(n).

Kết quả route_count(80) = 37889062373143906.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| route_count(0) | 1 | 1 |
| route_count(4) | 5 | 5 |
| route_count(-3) | 0 | 0 |
