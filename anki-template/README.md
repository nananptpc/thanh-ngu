# Template Anki cho bộ thẻ trắc nghiệm thành ngữ

Tạo kiểu thẻ (Note Type) mới: Tools > Manage Note Types > Add > "Add: Basic" > đặt tên `Thanh ngu MCQ`.

Fields (đúng thứ tự, đúng tên): 序号, 题目, A, B, C, D, 答案, audio, 理解

Cards > Front Template: dán `front.html`; Back Template: dán `back.html`; Styling: dán `style.css`.

Import file .csv: Note Type = `Thanh ngu MCQ`; dấu phân tách = dấu phẩy; không bỏ qua dòng đầu; ánh xạ 10 cột theo thứ tự: 序号, 题目, A, B, C, D, 答案, audio, 理解, Tags (cột cuối vào Tags).
