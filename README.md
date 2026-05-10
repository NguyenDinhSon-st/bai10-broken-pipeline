# Bài 7: Automated Code Review via Pull Request

## 1. Cấu hình workflow GitHub Actions

File `.github/workflows/ci.yml` được kích hoạt khi có sự kiện `pull_request` vào nhánh `main`.  
Các bước trong workflow:
- Kiểm tra code với Checkstyle (dùng cấu hình Google Java Style).
- Chạy unit tests.
- Sử dụng action `dbe1yaev/action-checkstyle` để tự động đăng bình luận lỗi Checkstyle (nếu có) trực tiếp trên pull request.

## 2. Cấu hình Branch Protection Rule (trên GitHub)
Để ngăn merge khi có lỗi, cần thiết lập branch protection rule cho nhánh `main`:

1. Vào Setting → Branches → Add branch protection rule.
2. Nhập tên nhánh: `main`.
3. Tích chọn Require status checks to pass before merging**.
4. Chọn các status check cần thiết (sau khi workflow đã chạy lần đầu, sẽ xuất hiện các mục như: `build`, `Run Checkstyle`, `Run Tests`).
5. Nhấn **Create**.
=>Sau đó, bất kỳ pull request nào có lỗi Checkstyle hoặc test thất bại sẽ bị chặn merge, nút "Merge" bị vô hiệu hóa.

## 3. Kiểm thử với pull request có lỗi cố ý
- Tạo một nhánh mới, sửa file `Calculator.java` vi phạm Checkstyle 
- Push nhánh lên GitHub và mở pull request vào `main`.
- Quan sát: workflow tự động chạy, xác định lỗi Checkstyle, action `dbe1yaev/action-checkstyle` sẽ comment lỗi ngay trong pull request.
- Nút **Merge** bị khóa cho đến khi lỗi được sửa.

