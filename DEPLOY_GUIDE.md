# 📝 Hướng Dẫn Upload Lên GitHub

## Bước 1: Tạo Repository Trên GitHub

1. Đăng nhập vào GitHub (https://github.com)
2. Click vào dấu `+` ở góc phải trên cùng
3. Chọn "New repository"
4. Đặt tên repository (ví dụ: `christmas-gift`)
5. Chọn "Public" để mọi người có thể xem
6. **Không cần** chọn "Initialize with README" (vì ta đã có)
7. Click "Create repository"

## Bước 2: Push Code Lên GitHub

### Nếu bạn chưa có Git:

**Windows:**
- Download từ: https://git-scm.com/download/win
- Cài đặt và khởi động lại máy

**Mac/Linux:**
```bash
# Mac (với Homebrew)
brew install git

# Linux (Ubuntu/Debian)
sudo apt-get install git
```

### Các Lệnh Git:

```bash
# 1. Mở Terminal/CMD tại thư mục project
cd /path/to/2010

# 2. Khởi tạo Git repository
git init

# 3. Thêm tất cả file
git add .

# 4. Tạo commit đầu tiên
git commit -m "Initial commit: Christmas gift website"

# 5. Thay tên branch thành main (nếu cần)
git branch -M main

# 6. Thêm remote URL (thay YOUR_USERNAME và REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# 7. Push code lên GitHub (thay YOUR_GITHUB_TOKEN)
git push -u origin main
```

**Lưu ý:**
- Thay `YOUR_USERNAME` bằng tên GitHub của bạn
- Thay `REPO_NAME` bằng tên repository bạn vừa tạo
- Khi được hỏi mật khẩu, sử dụng Personal Access Token (không phải mật khẩu GitHub)

## Bước 3: Tạo Personal Access Token

1. Vào https://github.com/settings/tokens
2. Click "Generate new token"
3. Đặt tên (ví dụ: "Christmas Gift Website")
4. Chọn scopes: `repo`
5. Click "Generate token"
6. **Copy token này và lưu an toàn** (chỉ hiển thị 1 lần!)
7. Dùng token này làm mật khẩu khi push

## Bước 4: Deploy Lên GitHub Pages (Tùy Chọn)

Nếu bạn muốn trang web có thể truy cập trực tiếp qua URL:

1. Vào Repository → Settings → Pages
2. Chọn Source: "Deploy from a branch"
3. Chọn Branch: `main`
4. Chọn Folder: `/ (root)`
5. Click "Save"
6. Đợi vài phút để deploy
7. Truy cập URL: `https://YOUR_USERNAME.github.io/REPO_NAME/christmas.html`

## Bước 5: Cập Nhật Code (Lần Sau)

Khi bạn thay đổi code:

```bash
# 1. Mở Terminal tại thư mục project
cd /path/to/2010

# 2. Thêm file đã thay đổi
git add .

# 3. Tạo commit mới
git commit -m "Update: Mô tả các thay đổi"

# 4. Push lên GitHub
git push
```

## 🐛 Troubleshooting

### Lỗi: "fatal: not a git repository"
```bash
git init
```

### Lỗi: "Authentication failed"
- Kiểm tra lại username/password (token)
- Hoặc tạo Personal Access Token mới

### Lỗi: "Permission denied"
- Kiểm tra quyền truy cập repository
- Hoặc thêm SSH key

## 📚 Hữu Ích

- GitHub Docs: https://docs.github.com
- Git Cheat Sheet: https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf
- GitHub Pages: https://pages.github.com/

---

**Chúc bạn thành công! 🎄💚**
