<img width="542" alt="image" src="https://github.com/taint3110/bookshare/assets/95479371/0a9049d7-ab1f-451e-9dcd-1f5bd5a71b7f">
<img width="212" alt="image" src="https://github.com/taint3110/bookshare/assets/95479371/fae78233-01b1-4882-8a04-052784bfa508">

## Các case cần xử lý;
### Quá trình thuê sách như thế nào? (Ở trang cart)
* Cung cấp thông tin
* Chọn thời hạn thuê
* Nhấn thuê xong rồi sao nữa
* Sau khi khách đến lấy sách thì sao
* Sau khi trả sách thì sao
* Sách quá hạn nhưng chưa được trả thì sao

### Xử lí các quyển sách giống nhau như thế nào:
* Xem như sách khác nhau luôn
* Dễ cập nhật tình trạng sách cũ/mới
* Dễ quản lí trạng thái

### Xử lí 1 quyển sách trong cùng series như thế nào
* Có một Model gọi là Series, để lưu các bộ sách 
* Series có một field là một mảng lưu ID các sách cùng bộ 

### Các tác vụ quản lí sách
* Sách vừa nhập về, cập nhật thông tin như thế nào.
* Sách cũ bị hỏng, cập nhật thông tin để biết sách bị hỏng.
* Sách hỏng khi khách trả, làm cách nào biết được khách hàng nào làm hỏng sách.
