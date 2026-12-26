# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|1. Quét vé |Mã vé (str) |Mời vào, ghế FXX |Vé không thuộc suất chiếu |
|2. Hoàn vé |Mã vé (str) |Hoàn vé thành công |Vé không thuộc suất chiếu |
|3. Thống kê |lựa chọn ( 1 hoặc 2) |1: Đã vào k/n khách. 2: Danh sách vé chưa vào theo thứ tự bán. |không còn vé |
|4. Thoát |Lựa chọn 4 |In số khách đã vào rạp. |Nhập sai lựa chọn ngoài 1-4 |

## 2. Luồng chương trình
Bước 1: Khởi tạo
- Tạo suất chiếu bằng make_show().
- Tạo scanned = set() để lưu mã vé đã quét.
Bước 2: Hiển thị menu chính
- 1: Quét vé.
- 2: Hoàn vé.
- 3: Thống kê suất chiếu.
- 4: Thoát.
Bước 3: Xử lý chức năng

- Quét vé:
1. Nhập mã vé và chuẩn hóa.
2. Kiểm tra mã vé có trong dict suất chiếu không.
3. Nếu không có → báo vé không thuộc suất chiếu.
4. Nếu đã có trong set → báo vé đã quét và ghế.
5. Nếu hợp lệ → thêm mã vé vào set và in lời mời vào.
- Hoàn vé:
1. Nhập mã vé và chuẩn hóa.
2. Kiểm tra vé có trong dict không.
3. Nếu không có → báo vé không thuộc suất chiếu.
4. Nếu đã quét → từ chối hoàn vé.
5. Nếu hợp lệ → xóa vé khỏi dict, mở lại ghế.
- Thống kê:
1. Hiển thị menu thống kê.
2. Nếu chọn 1 → in số khách đã vào / tổng số vé hiện tại.
3. Nếu chọn 2 → duyệt dict để lấy vé chưa quét theo thứ tự bán.
4. Nếu danh sách rỗng → in không có.
- Thoát: In tổng số khách đã vào và kết thúc chương trình.

Bước 4: Nếu chưa thoát, quay lại menu chính.
## 3. Sau từng thao tác

| Thao tác | scanned | Số vé của suất | Kết quả |
|---|---|---|---|
|Ban đầu|{} |8 |Chưa có khách  |
|Quét LT1001 |{LT1001} |8 |Mời vào, ghế F07 |
|Quét lt1003 |{LT1001, LT1003} |8|Mời vào, ghế G01 |


## 4. Dict, set và Big-O

Độ phức tạp
- scan() – O(1) vì tra cứu mã vé bằng khóa dict và kiểm tra vé đã quét trong set.
- refund() – O(1) vì tra cứu và xóa vé khỏi dict bằng mã vé.
- not_arrived() – O(n) vì phải duyệt toàn bộ dict để tìm các vé chưa được quét.
