<img width="542" alt="image" src="https://github.com/taint3110/bookshare/assets/95479371/0a9049d7-ab1f-451e-9dcd-1f5bd5a71b7f">
<img width="212" alt="image" src="https://github.com/taint3110/bookshare/assets/95479371/fae78233-01b1-4882-8a04-052784bfa508">

## User Stories
* Là một Cusstomer, tôi muốn biết một quyển sách có là một phần của một bộ sách nhiều tập hay không, để tôi có thể tìm thuê các phần khác. (1)
* Là một Customer, tôi muốn tìm kiếm sách theo tên, tác giả, hoặc thể loại, để tôi có thể dễ dàng tìm kiếm những gì tôi muốn. (2)
* Là một Customer, tôi muốn xem thông tin chi tiết của từng quyển sách, bao gồm ảnh bìa, mô tả và giá thuê, để tôi có thể quyết định nên thuê quyển nào. (3)
* Là một Customer, tôi muốn biết tôi có thể thuê một quyển sách miễn phí với bao nhiêu điểm thưởng để tôi có thể dành dụm một cách hợp lí. (4)
* Là một Customer, tôi muốn biết một quyển sách đã bị thuê sẽ bị thuê đến bao giờ để tôi có thể quay lại thuê khi sách được trả. (5)
* Là một nhân viên, tôi muốn đánh dấu các quyển sách đã bị thuê để khách hàng biết những quyển không thuê được. (6)
* Là một Staff, tôi muốn đánh dấu các quyển sách đã bị thuê để khách hàng biết những quyển không thuê được. (7)
* Là một Staff, tôi muốn đánh dấu trạng thái các quyển sách (mới, hỏng,...) để tôi có thể thay mới khi cần thiết. (8)
* Là một Staff, tôi muốn xem được các quyển sách có thể thuê được trong kho, để tôi có thể đảm bảo rằng cửa hàng có đủ các bản copy của sách trong kho. (9)
* Là một Staff, tôi muốn áp dụng điểm thưởng để khách hàng có thể thuê sách một cách miễn phí. (10)
* Là một Admin, tôi muốn xem, thêm, chỉnh sửa, xoá các quyển sách. (11)
* Là một Admin, tôi muốn ai là người thực hiển những thay đổi trên các đối tượng như tạo, xóa, sửa và thời điểm thực hiện để tôi có thể truy vấn trách nhiệm khi cần thiết (12)
* Là một Admin, tôi muốn xem báo cáo hoạt động của cửa hàng ví dụ: sách nào phổ biến nhất, khách hàng nào thuê nhiều sách nhất. (13)
* Là một Admin, tôi muốn có chương trình giảm giá thuê sách để có thể thu hút khách hàng. (14)

## Các case cần xử lý;
### Quá trình thuê sách như thế nào? (Ở trang cart)
* Cung cấp thông tin
* Chọn thời hạn thuê
* Nhấn thuê xong rồi sao nữa
* Sau khi khách đến lấy sách thì sao
* Sau khi trả sách thì sao
* Sách quá hạn nhưng chưa được trả thì sao

| Case | Entities | Solution | User Stories |
|-------| :--: |-------------|     :---:    |
| Cung cấp thông tin | Order(id, rentLength), User(email, firstName, lastName, phoneNumber) | Người dùng sẽ nhập (hoặc để mặc định theo tên tài khoản User) các thông tin như email (để xác nhận đơn thuê), họ và tên, số điện thoại (không bắt buộc), thời gian thuê sách. | 9 |
| Xác nhận thuê | Books(id, price, availableStartDate, bookStatus), Order(*), User(email, firstName, lastName, phoneNumber) | Sau khi người dùng nhấn thuê sách, một đối tượng Order sẽ được khởi tạo với status là NEW, có các khóa ngoại userID tham chiếu đến User và BooksList chứa các id tham chiếu các Books. Tính tổng giá đơn thuê - totalPrice dựa trên price. Lưu thời hạn thuê sách vào rentLength; cập nhật trường availableStartDate và bookStatus của các sách trong BooksList. Sau khi tạo xong, gửi mail thông báo đến người dùng, nếu họ phản hồi không phải họ đặt họăc muốn hủy đơn thì chuyển status sang | 5, 7 |


### Xử lí các quyển sách giống nhau như thế nào:
### Xử lí 1 quyển sách trong cùng series như thế nào
| Case | Entities | Solution | User Stories |
|-------| :--: |-------------|     :---:    |
| Xử lí các quyển sách giống nhau như thế nào: | Book (id, title) | Mỗi cuốn sách là 1 document trong collection Book. Khi cần tính số lượng của các cuốn sách giống nhau, ta sẽ mapping để lấy ra các cuốn sách có title và author giống nhau | 2 (Book) |
| Xử lí 1 quyển sách trong cùng series như thế nào | Book (id, title, seriesId), Series (id, title) | Mỗi book nếu thuộc về series sẽ lưu seriesId đó vào document book đó. Khi cần filter theo seríies, dùng field id của series để lookup tới bảng book để map ra các book có seriesId trùng với id của series | 1 (Book)|


### Các tác vụ quản lí sách
| Case | Entities | Solution | User Stories |
|-------| :--: |-------------|     :---:    |
| Filter các sách bị cũ, bị hỏng, mới, bị mất | Book (id, bookConditio, updatedAt) | get ra bookCondition match với condition muốn filter | 8 (Book) |
| Sách hỏng khi khách trả, làm cách nào biết được khách hàng nào làm hỏng sách. | Order (id, bookList, userId), Book (id, title, seriesId, userId), User (id, title) | Từ userId map tới bảng Order để get ra bookList của order, từ các bookId trong bookList sẽ cập nhật được bookCondition, updatedAt của các quyển scsh theo id | 8 (Book)|
