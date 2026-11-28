# 🎉 Tìm Hình Giống Nhau — Co-play cho 2 người

Game tìm hình giống nhau dành cho **2 bé chơi cùng lúc** trên 1 màn hình (điện thoại / máy tính bảng) — một sản phẩm của **[Hỗ Trợ Giải Pháp Số (Hotroso)](https://hotroso.github.io/)**.

Chơi trực tiếp tại **[coplay-game.github.io](https://coplay-game.github.io/)** (hỗ trợ cài đặt **PWA** để chơi offline).

Màn hình chia đôi theo chiều dọc, mỗi bé một nửa. Trong mỗi vòng tròn có nhiều icon dễ thương — **có đúng 1 icon xuất hiện ở cả 2 bên**. Bé nào bấm trúng icon giống nhau trước thì thắng vòng đó!

## ✨ Tính năng

- **Chia đôi màn hình đối diện**: chia đôi theo chiều dọc, nửa trên xoay 180° để 2 bé ngồi đối diện nhau trên cùng một điện thoại hoặc máy tính bảng.
- **Độ khó tăng dần (18 vòng)**: bắt đầu từ 3 icon ở vòng 1 và tăng dần đến 20 icon; kích thước icon tự động co gọn trong vòng tròn.
- **Chọn vòng bắt đầu & Chế độ cho bé nhỏ**: chọn nhanh vòng bắt đầu bằng nút `−/+`, hoặc bật **chế độ giữ nguyên độ khó** (ai đạt **5 điểm** trước sẽ thắng chung cuộc).
- **Luật phạt bấm sai công bằng**: bấm nhầm chỉ khóa tạm nửa màn hình của người bấm sai kèm đồng hồ đếm ngược (2s, 3s, 4s… = số lần sai + 1), reset mỗi vòng mới; người còn lại vẫn chơi bình thường.
- **Nhân vật con vật dễ thương & hiệu ứng**: mỗi lượt chơi gán ngẫu nhiên nhân vật con vật kèm tên ở góc màn hình, hiệu ứng âm thanh và pháo giấy (confetti) khi thắng.
- **Lưu điểm & lịch sử cục bộ**: lưu điểm số và 20 ván gần nhất (con vật thắng, tỉ số, thời lượng ván, chế độ chơi) bằng `localStorage`, không cần tài khoản hay máy chủ.
- **PWA hỗ trợ offline**: có `manifest.json` và Service Worker (`public/sw.js`) để thêm ra màn hình chính.

## 🎮 Cách chơi

1. Mở [coplay-game.github.io](https://coplay-game.github.io/), bấm **Chơi Ngay**.
2. Sau đếm ngược 3-2-1, mỗi bé tìm icon xuất hiện ở **cả hai** vòng tròn.
3. Bé nào bấm trúng trước được **+1 điểm** và sang vòng tiếp theo.
4. Bấm nút **dừng** ở vạch chia giữa để tạm dừng, tiếp tục, hoặc kết thúc & lưu điểm ngay.

## 🛠️ Công nghệ & Phát triển

Dự án được xây dựng bằng **React 19**, **TypeScript**, **Vite** và **Tailwind CSS v4**, tự động deploy lên GitHub Pages qua [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

```sh
# Cài dependencies
npm install

# Chạy dev server (http://localhost:3000)
npm run dev

# Kiểm tra TypeScript & build bản production
npm run lint
npm run build
```

## 📁 Cấu trúc thư mục chính

```text
src/
├── App.tsx                # Điều phối trạng thái game, điểm số & lịch sử
├── components/            # HomeScreen, GameScreen, CountdownOverlay, Pause/GameOver/HowToPlay modals
├── data/                  # Danh sách nhân vật con vật & bộ icon
└── utils/                 # Âm thanh, bố cục vòng tròn icon & lưu trữ localStorage
public/                    # PWA manifest, Service Worker, icon & SEO files
```
