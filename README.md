# noel.js

Cây thông Noel bằng hạt ánh sáng, điều khiển bằng cử chỉ tay qua camera. Toàn bộ dự án nằm trong `noel-camera.html`, không cần cài thư viện hay build.

## Preview

<video src="./preview.mp4" controls width="100%">
  Trình duyệt của bạn không hỗ trợ video HTML5.
</video>

## Yêu cầu

- Chrome hoặc Edge bản mới
- Camera (không bắt buộc, có thể dùng chuột hoặc cảm ứng)
- Mạng Internet (tải font và bộ nhận diện tay MediaPipe)
- [Git](https://git-scm.com/downloads) và [Python 3](https://www.python.org/downloads/)

## Tải về bằng git

```bash
git clone https://github.com/NgLoi666/ChristmasTree.git
cd ChristmasTree
```

## Chạy

```bash
python -m http.server 8000     # macOS/Linux có thể cần python3
```

Mở http://localhost:8000/noel-camera.html, bấm **Bật camera và bắt đầu** rồi cho phép dùng camera. Nhấn `Ctrl + C` trong terminal để dừng.

## Điều khiển

| Cử chỉ tay | Chuột / phím | Hiệu ứng |
|---|---|---|
| Xoè bàn tay | Giữ chuột, hoặc `Space` | Cây vỡ thành pha lê |
| Nắm tay | Thả chuột, hoặc `Space` | Kết lại thành cây |
| Dấu OK | `W` | Hiện lời chúc |
| Hai ngón | Nhấp đúp, hoặc `R` | Chiếu lại từ đầu |
| Đưa tay trái, phải | Kéo chuột | Xoay cây |

## Cập nhật khi có bản mới

Trong thư mục dự án:

```bash
git pull
```

Sau đó tải lại trang bằng `Ctrl + F5` (macOS: `Cmd + Shift + R`).

### Nếu bạn đã sửa code và `git pull` bị từ chối

```bash
git stash        # cất tạm phần bạn sửa
git pull
git stash pop    # áp lại phần bạn sửa
```

Nếu báo xung đột (conflict), mở file, giữ lại đoạn muốn dùng, xoá các dòng `<<<<<<<`, `=======`, `>>>>>>>` rồi lưu.

## Dành cho chủ dự án: đưa code lên GitHub

Lần đầu: tạo một repo trống trên GitHub, rồi chạy trong thư mục chứa `noel-camera.html` và `README.md`:

```bash
git init
git add noel-camera.html README.md
git commit -m "Phiên bản đầu tiên"
git branch -M main
git remote add origin https://github.com/NgLoi666/ChristmasTree.git
git push -u origin main
```

Mỗi khi có bản mới:

```bash
git add noel-camera.html README.md
git commit -m "Mô tả thay đổi"
git push
```

## Lỗi thường gặp

- **Camera không bật:** mở qua `http://localhost`, kiểm tra quyền camera của trình duyệt và đóng ứng dụng khác đang dùng camera.
- **Không nhận diện được tay:** kiểm tra mạng, đứng nơi đủ sáng, đưa cả bàn tay vào khung hình.
- **Giật, chậm:** đóng bớt tab, hoặc giảm số hạt `N` trong file (mặc định `5200`).
