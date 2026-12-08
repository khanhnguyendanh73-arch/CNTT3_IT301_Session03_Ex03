# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi             | Gọi tiếp | Giá trị trả về |
|---                  |---       |---             |
| reverse_code("ABC") | A+BC     |ABC             |
| reverse_code("BC")  | B+C      |ABC             |
| reverse_code("C")   | C        | ABC            |
| reverse_code("")    |          |                |
Cách sửa phần ghép:
Đặt code[0] vào cuối khi cần đảo ngược
## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú |
|---      |---    |---|
| 1       | "7887"|len là 4, '7'=='7', gọi tiếp is_symmetric("88") |
| 1       | "88"  |len là 2, '8' == '8', gọi tiếp is_symmetric("") |
| 1       | "7887"|len là 0, bỏ qua nhánh cơ sở, thực thi code[0] != code[-1] và gây lỗi |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm
- Vì mỗi bước đệ quy cắt đi 2 ký tự ở hai đầu. Khi cắt thì len(code)=1 => true. Không chạy xuống "" 
- 12341:
    + ("12431"): '1' == '1' -> gọi is_symmetric("243")
    + ("243"): '2' != '3' -> trả về False
## 4. Cơ sở mới; kiểm tra với "", "11", "12"
- Cơ sở mới: if len(code) == 1: thành if len(code) <= 1: bao phủ cả len==0
- 
    +"": len("") == 0 <= 1 -> trả về True ngay ở trường hợp cơ sở, không truy cập chỉ số.
    +"11": '1' == '1' -> gọi is_symmetric("") -> chạm cơ sở len("") <= 1 -> trả về True
    +"12": '1' != '2' -> trả về False ngay ở lần kiểm tra đầu tiên
## 5. Ba câu hỏi kiểm tra sau khi sửa
- Trường hợp cơ sở trả đúng chưa?
+ reverse_code: Chuỗi rỗng "" đảo ngược là "".
+ is_symmetric: Chuỗi rỗng (len == 0) và chuỗi 1 ký tự (len == 1) đều đối xứng và trả về True .
- Từ kết quả của bài toán nhỏ hơn, phần ghép ra kết quả lớn đúng chưa?
+ reverse_code: Đảo phần đuôi code[1:] rồi nối code[0] vào cuối sẽ tạo thành chuỗi đảo ngược hoàn chỉnh .
+ is_symmetric: Khi hai ký tự hai đầu đã bằng nhau (code[0] == code[-1]), tính đối xứng của cả chuỗi chính là tính đối xứng của phần lõi code[1:-1] .
- Mỗi lần gọi có tiến về trường hợp cơ sở không?
+ reverse_code: Mỗi lần gọi độ dài chuỗi giảm đi 1 (code[1:]), tiến dần về 0 .
+ is_symmetric: Mỗi lần gọi độ dài chuỗi giảm đi 2 (code[1:-1]), tiến dần về 1 (nếu độ dài lẻ) hoặc 0 (nếu độ dài chẵn), đều thỏa mãn <= 1 .
## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự
- Với mã dài k ký tự:
+ reverse_code(code): Thực hiện tổng cộng k + 1 lời gọi .
+ is_symmetric(code) (trường hợp xấu nhất là mã đối xứng): Thực hiện tổng cộng  (k / 2) + 1 lời gọi 
- Với mã dài 5.000 ký tự :
+ reverse_code cần 5.001 khung ngăn xếp (stack frames) và is_symmetric cần 2.501 khung ngăn xếp.
+ Vì giới hạn độ sâu đệ quy mặc định của Python  là 1.000, cả hai hàm đều sẽ bị tràn ngăn xếp và văng lỗi RecursionError: maximum recursion depth exceeded. 