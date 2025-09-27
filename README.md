# Token Authentication API - Hướng dẫn Test với Postman

## Tổng quan

Dự án này là một API đơn giản sử dụng Node.js, Express, MongoDB và JWT để thực hiện xác thực người dùng với token.

## Yêu cầu hệ thống

- Node.js
- MongoDB
- Postman

## Cài đặt và chạy ứng dụng

1. Cài đặt dependencies:
```bash
npm install
```

2. Khởi động MongoDB (đảm bảo MongoDB đang chạy trên localhost:27017)

3. Chạy ứng dụng:
```bash
node app.js
```

Server sẽ chạy trên: `http://localhost:3000`

## API Endpoints

### 1. Đăng ký người dùng (Register)
- **Endpoint**: `POST /api/auth/register`
- **Mô tả**: Tạo tài khoản người dùng mới

### 2. Đăng nhập (Login)
- **Endpoint**: `POST /api/auth/login`
- **Mô tả**: Đăng nhập và nhận JWT token

### 3. Xem thông tin cá nhân (Profile)
- **Endpoint**: `GET /api/auth/profile`
- **Mô tả**: Lấy thông tin người dùng (yêu cầu xác thực)

## Hướng dẫn Test với Postman

### 1. Test API Đăng ký (Register)

- **Method**: POST
- **URL**: `http://localhost:3000/api/auth/register`
- **Headers**: 
  ```
  Content-Type: application/json
  ```
- **Body (JSON)**:
```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "123456"
}
```
- [Demo](./public/results/register.png)
### 2. Test API Đăng nhập (Login)

- **Method**: POST
- **URL**: `http://localhost:3000/api/auth/login`
- **Headers**: 
  ```
  Content-Type: application/json
  ```
- **Body (JSON)**:
```json
{
  "email": "test@example.com",
  "password": "123456"
}
```
- [Demo](./public/results/login.png)

**Lưu ý**: Sao chép token từ response để sử dụng cho request tiếp theo.

### 3. Test API Profile (Protected Route)

- **Method**: GET
- **URL**: `http://localhost:3000/api/auth/profile`
- **Headers**:
```
Authorization: Bearer YOUR_JWT_TOKEN_HERE
```
- [Demo](./public/results/profile.png)

**Lưu ý**: Thay `YOUR_JWT_TOKEN_HERE` bằng token nhận được từ bước đăng nhập.

## Kịch bản Test

1. **Đăng ký tài khoản mới** → Nhận thông báo thành công
2. **Đăng nhập** → Nhận JWT token
3. **Truy cập Profile** → Sử dụng token để xem thông tin cá nhân