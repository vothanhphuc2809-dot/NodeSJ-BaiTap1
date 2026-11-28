# BÀI THỰC HÀNH: CÀI ĐẶT VÀ LÀM QUEN VỚI NODE.JS

## 1. Mục tiêu bài tập

- Cài đặt môi trường Node.js phiên bản LTS.
- Kiểm tra phiên bản Node.js và npm sau khi cài đặt.
- Làm quen với cách sử dụng Terminal (CMD).
- Tạo và thực thi chương trình JavaScript đầu tiên bằng Node.js.

## 2. Cài đặt Node.js

**Bước 1:** Truy cập trang web chính thức của Node.js:

https://nodejs.org/

**Bước 2:** Tải xuống phiên bản Node.js LTS (Long Term Support).

**Bước 3:** Tiến hành cài đặt theo hướng dẫn trên màn hình. Giữ các thiết lập mặc định và hoàn tất quá trình cài đặt.

**Bước 4:** Mở Terminal (CMD hoặc PowerShell) để kiểm tra quá trình cài đặt.

## 3. Kiểm tra phiên bản Node.js và npm

Sau khi cài đặt, mở Terminal và thực hiện lần lượt các lệnh sau:

```bash
node -v
npm -v
```

**Kết quả hiển thị:**

```text
v22.14.0
10.9.2
```

**Giải thích:**

- `node -v`: Kiểm tra phiên bản Node.js hiện đang được cài đặt.
- `npm -v`: Kiểm tra phiên bản npm (Node Package Manager).

Kết quả trên cho thấy Node.js và npm đã được cài đặt thành công và có thể sử dụng trên máy tính.

## 4. Tạo và chạy chương trình JavaScript đầu tiên

### 4.1. Tạo tập tin hello.js

Tạo một thư mục để lưu bài thực hành, sau đó tạo tập tin có tên `hello.js`.

Mở tập tin `hello.js` bằng Visual Studio Code và nhập nội dung sau:

```javascript
console.log("Hello, World!");
console.log("Xin chào, Node.js!");
```

### 4.2. Chạy chương trình

Mở Terminal tại thư mục chứa tập tin `hello.js` và thực hiện lệnh:

```bash
node hello.js
```

**Kết quả hiển thị trên Terminal:**

```text
Hello, World!
Xin chào, Node.js!
```

Chương trình đã thực thi thành công và hiển thị đúng nội dung được khai báo trong tập tin JavaScript.

## 5. Mô tả kết quả thực hiện

Sau khi hoàn thành bài thực hành, em đã đạt được các kết quả sau:

- Cài đặt thành công Node.js phiên bản LTS.
- Kiểm tra được phiên bản Node.js thông qua lệnh `node -v`.
- Kiểm tra được phiên bản npm thông qua lệnh `npm -v`.
- Tạo thành công tập tin JavaScript đầu tiên có tên `hello.js`.
- Thực thi chương trình bằng lệnh `node hello.js`.
- Hiển thị thành công nội dung chương trình trên Terminal.

## 6. Kết luận

Qua bài thực hành, em đã nắm được quy trình cài đặt Node.js, cách kiểm tra phiên bản Node.js và npm, cũng như cách tạo và chạy một chương trình JavaScript cơ bản bằng môi trường Node.js.

Đây là những kiến thức nền tảng quan trọng, giúp em chuẩn bị cho các bài thực hành tiếp theo về lập trình JavaScript phía máy chủ với Node.js và Express.js.
