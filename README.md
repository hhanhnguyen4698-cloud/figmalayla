# Figma Vui Vẻ 🎨

Web app tĩnh (HTML + JS thuần, không cần build) để học Figma từ cơ bản đến nâng cao:
12 "đảo" bài học, giao diện Figma mô phỏng có khoanh nút, quiz, bài tập, dự án cuối.

## Chạy thử trên máy
Mở `index.html` bằng trình duyệt (hoặc `npx serve .`).

## Đẩy lên GitHub
```bash
git init
git add .
git commit -m "Figma Vui Ve"
git branch -M main
git remote add origin https://github.com/<ten-ban>/figma-vui-ve.git
git push -u origin main
```

## Deploy Vercel
1. vercel.com → Add New → Project → chọn repo này.
2. Framework Preset: **Other**. Build Command: để trống. Output Directory: để trống (hoặc `.`).
3. Bấm Deploy.

Hoặc dùng CLI: `npx vercel --prod`.

## Cấu trúc
- `index.html` – giao diện và logic app
- `lessons.js` – toàn bộ nội dung bài học (sửa/ thêm bài ở đây)
