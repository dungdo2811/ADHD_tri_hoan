# CLAUDE.md

Quy chuẩn chung của dự án nằm trong AGENTS.md (dùng chung cho mọi agent):

@AGENTS.md

## Riêng cho Claude Code

- Mỗi giai đoạn trong `docs/quy-trinh.md`: dùng plan mode, trình kế hoạch và chờ duyệt trước khi sửa code.
- Harness (`.claude/settings.json`: permissions + hooks) **chưa được tạo** — sẽ thêm ở Giai đoạn 0. Khi đã có: nếu hook chặn hoặc báo lỗi, sửa nguyên nhân, không tìm cách lách.
- Khi tôi phải sửa cùng một lỗi lần thứ hai, đề xuất thêm một dòng quy tắc vào AGENTS.md.
