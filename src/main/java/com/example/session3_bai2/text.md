# Phân tích HTTP Request và HTTP Response

## Đề bài

Request:

```http
POST /api/sanpham HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 48

{"ten":"Laptop","gia":15000000,"tonkho":10}
```

Response:

```http
HTTP/1.1 201 Created
Date: Mon, 10 Apr 2025 07:30:00 GMT
Content-Type: application/json
Location: /api/sanpham/101

{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}
```

## 1. Các thành phần trong HTTP Request

### Request line

```http
POST /api/sanpham HTTP/1.1
```

- Method: `POST`
  - Dùng để gửi dữ liệu lên server.
  - Trong ví dụ này, client gửi thông tin sản phẩm mới để server tạo sản phẩm.

- URL/path: `/api/sanpham`
  - Là đường dẫn tài nguyên API mà client muốn thao tác.
  - Ở đây, endpoint `/api/sanpham` đại diện cho danh sách hoặc chức năng quản lý sản phẩm.

- HTTP version: `HTTP/1.1`
  - Cho biết request sử dụng phiên bản HTTP 1.1.

### Headers

```http
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 48
```

- `Host: example.com`
  - Cho biết tên miền hoặc host mà client muốn gửi request tới.
  - Header này bắt buộc trong HTTP/1.1.

- `Content-Type: application/json`
  - Cho server biết định dạng dữ liệu trong body là JSON.
  - Nhờ header này, server biết cách đọc và parse nội dung request body.

- `Authorization: Bearer abc123`
  - Chứa thông tin xác thực của client.
  - `Bearer abc123` thường là token truy cập. Server dùng token này để kiểm tra client có quyền gọi API hay không.

- `Content-Length: 48`
  - Cho biết độ dài của phần body, tính theo byte.
  - Server dựa vào giá trị này để biết cần đọc bao nhiêu dữ liệu từ request body.

### Body

```json
{"ten":"Laptop","gia":15000000,"tonkho":10}
```

Body chứa dữ liệu client gửi lên server. Trong ví dụ này, body là một đối tượng JSON mô tả sản phẩm cần tạo:

- `ten`: tên sản phẩm, giá trị là `Laptop`.
- `gia`: giá sản phẩm, giá trị là `15000000`.
- `tonkho`: số lượng tồn kho, giá trị là `10`.

## 2. Các thành phần trong HTTP Response

### Status line

```http
HTTP/1.1 201 Created
```

- HTTP version: `HTTP/1.1`
  - Cho biết response dùng phiên bản HTTP 1.1.

- Status code: `201`
  - Đây là mã trạng thái HTTP.

- Reason phrase: `Created`
  - Mô tả ngắn gọn ý nghĩa của status code.

### Headers

```http
Date: Mon, 10 Apr 2025 07:30:00 GMT
Content-Type: application/json
Location: /api/sanpham/101
```

- `Date: Mon, 10 Apr 2025 07:30:00 GMT`
  - Cho biết thời điểm server tạo response.

- `Content-Type: application/json`
  - Cho client biết dữ liệu trong response body có định dạng JSON.

- `Location: /api/sanpham/101`
  - Cho biết URL/path của tài nguyên mới được tạo.
  - Trong ví dụ này, sản phẩm mới có id là `101`, nên tài nguyên mới nằm tại `/api/sanpham/101`.

### Body

```json
{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}
```

Body chứa dữ liệu server trả về cho client. Trong ví dụ này, server trả về thông tin sản phẩm vừa được tạo, bao gồm:

- `id`: mã sản phẩm mới, giá trị là `101`.
- `ten`: tên sản phẩm, giá trị là `Laptop`.
- `gia`: giá sản phẩm, giá trị là `15000000`.
- `tonkho`: số lượng tồn kho, giá trị là `10`.

### Nhóm của mã trạng thái 201 Created

`201 Created` thuộc nhóm `2xx Success`.

Ý nghĩa:

- Request đã được xử lý thành công.
- Server đã tạo một tài nguyên mới.
- Thường dùng sau các request `POST` tạo dữ liệu mới.
- Header `Location` thường được dùng kèm để chỉ ra đường dẫn của tài nguyên vừa tạo.

## 3. Request GET /api/sanpham/999 nhưng sản phẩm không tồn tại

Nếu client gửi request:

```http
GET /api/sanpham/999 HTTP/1.1
```

nhưng sản phẩm có id `999` không tồn tại, server nên trả về:

```http
404 Not Found
```

Giải thích:

- `404 Not Found` thuộc nhóm `4xx Client Error`.
- Mã này cho biết server đã nhận được request, nhưng không tìm thấy tài nguyên tương ứng.
- Trong trường hợp này, endpoint hợp lệ nhưng sản phẩm `/api/sanpham/999` không tồn tại.

## 4. Server gặp lỗi xử lý không xác định

Khi server gặp lỗi xử lý không xác định, mã trạng thái thường dùng là:

```http
500 Internal Server Error
```

Giải thích:

- `500 Internal Server Error` thuộc nhóm `5xx Server Error`.
- Mã này cho biết lỗi xảy ra ở phía server.
- Client có thể gửi request hợp lệ, nhưng server không thể xử lý do lỗi nội bộ không xác định.

