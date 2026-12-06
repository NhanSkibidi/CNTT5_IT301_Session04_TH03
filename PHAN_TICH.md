Phân tích và thiết kế: mã vận đơn J&T

1. Input / Output của từng chức năng

Chức năng 1 (Kiểm tra mã vận đơn):
- Nhập lựa chọn menu phụ (chuỗi 1 hoặc 2).
- Nếu chọn 1: nhập mã vận đơn (chuỗi, cho phép chữ thường, khoảng trắng, dấu gạch ngang như jt 8402-1937-52). Khi hợp lệ và đúng chữ số kiểm tra in Mã <mã> hợp lệ.; nếu sai chữ số kiểm tra in Mã <mã> sai chữ số kiểm tra.; nếu sai định dạng (thiếu/thừa số, không bắt đầu bằng JT, có chữ trong phần số) in Lỗi: Mã vận đơn phải gồm JT và 10 chữ số.
- Nếu chọn 2: nhập 9 chữ số đầu (chuỗi đúng 9 ký tự số). Khi hợp lệ in Mã đầy đủ: JT<9 chữ số><chữ số kiểm tra>; nếu không đủ hoặc không phải 9 chữ số in Lỗi: Cần đúng 9 chữ số.
- Menu phụ nhập khác 1, 2 in Lựa chọn không hợp lệ.

Chức năng 2 (Nhận đơn):
- Nhập mã vận đơn (chuỗi) và tên người nhận (chuỗi khác rỗng).
- Khi hợp lệ: thêm [mã đã làm sạch, tên đã bỏ khoảng trắng hai đầu] vào cuối danh sách và in Đã nhận <mã> cho <tên>. Có <n> đơn.
- Trong các bẫy: mã sai dạng in Lỗi: Mã vận đơn phải gồm JT và 10 chữ số; mã sai chữ số kiểm tra in Lỗi: Mã vận đơn sai chữ số kiểm tra; mã đã có trong danh sách in Lỗi: Mã <MÃ> đã được nhận; tên bỏ trống in Lỗi: Người nhận không được để trống. Danh sách giữ nguyên khi có lỗi.

Chức năng 3 (Kiểm tra lô mã của đối tác):
- Nhập chuỗi các mã cách nhau bởi dấu phẩy.
- Khi hợp lệ: tách thành danh sách mã đã bỏ khoảng trắng hai đầu và lọc ra các mã sai (sai dạng hoặc sai chữ số kiểm tra) bằng đệ quy, giữ nguyên thứ tự và cách viết người dùng gõ. In Hợp lệ <a>/<n> mã. Nếu có mã sai thì in thêm dòng Mã sai: <mã1>, <mã2>, ...; nếu không có mã sai hoặc lô rỗng thì không in dòng Mã sai.

Chức năng 4 (Xem đơn đã nhận):
- Không cần nhập thêm dữ liệu, in từng đơn dạng stt. <mã> | <tên người nhận>.

Chức năng 5 và menu chính:
- Chọn 5 in Đã đóng ca nhận hàng. Tạm biệt! rồi dừng. Nhập ngoài 1-5 in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và lặp lại hỏi tiếp.

2. Luồng chương trình

Bước 1: Khởi tạo danh sách đơn đã nhận từ make_parcels() gồm 3 đơn mẫu.
Bước 2: Lặp in menu chính 5 chức năng và đọc lựa chọn.
Bước 3: Chọn 1 thì mở menu phụ để kiểm tra một mã (làm sạch rồi kiểm tra dạng và tổng Luhn) hoặc tính chữ số kiểm tra cho 9 chữ số đầu.
Bước 4: Chọn 2 thì đọc mã và tên người nhận, gọi receive kiểm tra lần lượt dạng mã, Luhn, trùng mã, tên rỗng; nếu ổn thì thêm vào danh sách.
Bước 5: Chọn 3 thì tách chuỗi nhập theo dấu phẩy thành list mã, gọi invalid_codes lọc mã sai bằng đệ quy và in tỷ lệ hợp lệ kèm danh sách mã sai nếu có.
Bước 6: Chọn 4 thì duyệt in toàn bộ danh sách đơn hiện có.
Bước 7: Chọn 5 thì in câu chào kết thúc và thoát; chọn sai thì báo lỗi rồi quay lại Bước 2.

3. Ba hàm đệ quy

- Hàm clean(text):
  + Trường hợp cơ sở: text rỗng ("") thì trả về "".
  + Bước đệ quy: lấy ký tự đầu text[0] và gọi clean(text[1:]) cho phần còn lại; nếu text[0] là dấu cách hoặc gạch ngang thì bỏ qua và trả về kết quả phần còn lại, ngược lại ghép text[0].upper() vào trước.
  + Vì sao dừng: mỗi lần gọi cắt bỏ 1 ký tự đầu nên độ dài chuỗi giảm đúng 1, chắc chắn về 0 (chuỗi rỗng).

- Hàm luhn_sum(digits, double):
  + Trường hợp cơ sở: digits rỗng ("") thì trả về 0.
  + Bước đệ quy: lấy chữ số cuối int(digits[-1]), nếu double là True thì nhân 2 (lớn hơn 9 thì trừ 9), rồi cộng với luhn_sum(digits[:-1], not double).
  + Vì sao dừng: mỗi lần gọi cắt bỏ 1 chữ số cuối nên độ dài chuỗi chữ số giảm đúng 1, chắc chắn về 0.

- Hàm invalid_codes(codes):
  + Trường hợp cơ sở: danh sách codes rỗng ([]) thì trả về [].
  + Bước đệ quy: lấy phần tử đầu codes[0].strip(), gọi invalid_codes(codes[1:]) cho phần đuôi; nếu phần tử đầu không hợp lệ (normalize báo lỗi hoặc is_valid trả False) thì ghép [raw] vào đầu kết quả phần đuôi, ngược lại trả về nguyên phần đuôi.
  + Vì sao dừng: mỗi lần gọi bỏ 1 phần tử ở đầu nên số phần tử giảm dần về 0.

Chạy tay luhn_sum("8402193752", False):
- Tầng 1: digits = "8402193752", chữ số cuối = 2, gấp đôi = Không, giá trị cộng = 2.
- Tầng 2: digits = "840219375", chữ số cuối = 5, gấp đôi = Có (5*2 = 10 > 9 nên 10 - 9 = 1), giá trị cộng = 1.
- Tầng 3: digits = "84021937", chữ số cuối = 7, gấp đôi = Không, giá trị cộng = 7.
- Tầng 4: digits = "8402193", chữ số cuối = 3, gấp đôi = Có (3*2 = 6), giá trị cộng = 6.
- Tầng 5: digits = "840219", chữ số cuối = 9, gấp đôi = Không, giá trị cộng = 9.
- Tầng 6: digits = "84021", chữ số cuối = 1, gấp đôi = Có (1*2 = 2), giá trị cộng = 2.
- Tầng 7: digits = "8402", chữ số cuối = 2, gấp đôi = Không, giá trị cộng = 2.
- Tầng 8: digits = "840", chữ số cuối = 0, gấp đôi = Có (0*2 = 0), giá trị cộng = 0.
- Tầng 9: digits = "84", chữ số cuối = 4, gấp đôi = Không, giá trị cộng = 4.
- Tầng 10: digits = "8", chữ số cuối = 8, gấp đôi = Có (8*2 = 16 > 9 nên 16 - 9 = 7), giá trị cộng = 7.
- Tầng 11: digits = "", trường hợp cơ sở trả về 0.
Tổng cộng lại khi quay lên: 2 + 1 + 7 + 6 + 9 + 2 + 2 + 0 + 4 + 7 + 0 = 40 (chia hết cho 10 nên mã hợp lệ).

4. Chi phí chép chuỗi khi cắt text[1:]

- Trong Python chuỗi là kiểu bất biến nên mỗi lần viết text[1:] trên một chuỗi đang dài k ký tự, Python phải cấp phát chuỗi mới và chép lại k - 1 ký tự còn lại.
- Với chuỗi ban đầu dài n ký tự, lời gọi thứ 1 chép n - 1 ký tự, lời gọi thứ 2 chép n - 2 ký tự, ..., lời gọi thứ n - 1 chép 1 ký tự, lời gọi cuối chép 0 ký tự.
- Tổng số ký tự phải chép là: (n - 1) + (n - 2) + ... + 1 + 0 = n * (n - 1) / 2 ký tự.
- Độ phức tạp thời gian theo Big-O của cách cắt text[1:] này là O(n^2) (với mã vận đơn ngắn khoảng 12-20 ký tự thì rất nhanh, nhưng với chuỗi dài hàng chục nghìn ký tự sẽ chậm đi theo bình phương độ dài).
