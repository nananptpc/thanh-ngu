# 成语学堂 – Học thành ngữ tiếng Trung

Trang học thành ngữ qua truyện ngắn có pinyin, podcast Spotify và bài tập kéo thả. Mỗi bài là một thư mục.

## Cấu trúc

```
index.html          Mục lục các bài
bai01/index.html    Bài 1: truyện 爷爷的小店 (16 thành ngữ), từ vựng, bài tập tương tác
bai01/anki.csv      Bộ thẻ Anki trắc nghiệm ABCD của bài 1 (87 thẻ)
bai02/index.html    Bài 2: truyện 老书店的故事 (15 thành ngữ), từ vựng, bài tập tương tác
bai02/anki.csv      Bộ thẻ Anki của bài 2 (84 thẻ)
bai03/index.html    Bài 3: truyện 春节庙会 (14 thành ngữ), bài tập tương tác
bai03/anki.csv      Bộ thẻ Anki của bài 3 (80 thẻ)
.nojekyll           Cho GitHub Pages phục vụ file nguyên trạng
```

## Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub (public), ví dụ `thanh-ngu`.
2. Trong thư mục này chạy:
   ```bash
   git init
   git add .
   git commit -m "Bài 1: 爷爷的小店"
   git branch -M main
   git remote add origin https://github.com/<tên-tài-khoản>/thanh-ngu.git
   git push -u origin main
   ```
3. Vào Settings > Pages, chọn Source là branch `main`, thư mục `/ (root)`, bấm Save.
4. Sau ít phút trang mở tại `https://<tên-tài-khoản>.github.io/thanh-ngu/`.

## Gắn podcast Spotify

Trong `bai01/index.html`, tìm thẻ `<iframe id="sp" ...>`  và đổi mã tập sau `/embed/episode/` thành mã tập của bạn
(mã 22 ký tự trong link `open.spotify.com/episode/...`). Tập phải đã xuất bản thì mới phát được.

## Import Anki

File > Import, chọn `bai01/anki.csv`. Phân tách bằng dấu phẩy, không bật bỏ qua dòng đầu, ánh xạ cột theo thứ tự
(序号, 题目, A, B, C, D, 答案, audio, 理解), cột cuối vào Tags. Cột audio để trống.

## Thêm bài mới

Tạo thư mục `bai02/` với `index.html` và thêm một thẻ `<a class="card">` vào `index.html` ở gốc.

## Lưu ý nội dung

Truyện, ví dụ và bài tập là nội dung tự soạn. Danh sách thành ngữ và nghĩa bám theo giáo trình học tập; không đưa
ảnh scan, PDF hay đoạn văn nguyên văn của sách vào repo này.
