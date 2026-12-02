# AGENTS.md — Quy chuẩn cho mọi AI coding agent trong dự án

<!--
Chuẩn mở AGENTS.md — đọc bởi Codex, Cursor, Copilot, Claude Code (qua CLAUDE.md)...
Giữ < ~200 dòng. Chỉ ghi điều agent không tự suy ra được từ code.
Nguồn & lý do các quy tắc: docs/ai-workflow-research.md
-->

## 1. Dự án

**Project_ADHD — Body Double cá nhân.** Trợ lý "ngồi làm cùng" cho đúng 1 người dùng: giúp bắt đầu, giữ nhịp bằng check-in đúng giờ, tổng kết sau phiên, giữ lịch cam kết. Kênh chính: Telegram bot + Mini App; web dashboard là phụ.

Tài liệu gốc (nguồn sự thật — khi mâu thuẫn, tài liệu này thắng code):
- `docs/mo-ta-du-an.md` — thiết kế, luật nghiệp vụ, schema, cấu trúc thư mục
- `docs/quy-trinh.md` — 9 giai đoạn (0–8), việc cần làm và tiêu chí xong từng giai đoạn
- `docs/phuong-huong-phat-trien.md` — ý tưởng **ngoài phạm vi bản 1**

## 2. Stack

| Phần | Công nghệ |
|---|---|
| Backend | Python 3.12, FastAPI (async), pydantic-settings |
| Bot | aiogram 3 (webhook `/tg/webhook`; polling được phép ở GĐ 4 đầu) |
| DB | PostgreSQL 16 + SQLModel + asyncpg, migration bằng Alembic |
| Hẹn giờ | APScheduler **3.x** (`AsyncIOScheduler`) — không dùng 4.x |
| AI | `google-genai` (Gemini), structured output bằng Pydantic |
| Mini App | React + Vite + Tailwind + `@telegram-apps/sdk`, biểu đồ Recharts (Node 20+) |
| Test | pytest + pytest-asyncio (DB test: `adhd_test`) |
| Hạ tầng | Máy local Windows + Cloudflare Tunnel, tên miền riêng |

## 3. Lệnh chuẩn

| Việc | Lệnh (chạy trong thư mục tương ứng) |
|---|---|
| Kích hoạt venv | `backend\.venv\Scripts\activate` |
| Chạy backend | `uvicorn app.main:app --reload` (trong `backend/`) |
| Health check | `GET /health` → `{"ok": true}` |
| Test toàn bộ | `pytest` (trong `backend/`) |
| Test 1 file | `pytest tests/test_domain.py -q` |
| Lint / format | `ruff check .` · `ruff format .` |
| Migration | `alembic revision --autogenerate -m "..."` · `alembic upgrade head` |
| Bộ test ý định AI | script chạy `tests/data/intents_vi.jsonl` (GĐ 5, mục tiêu ≥ 90%) |
| Mini App | `npm run dev` · `npm run build` · `npm run lint` (trong `miniapp/`) |

Ưu tiên chạy test cho phần đang sửa trước, toàn bộ trước khi báo xong.

## 4. Nguyên tắc thiết kế (không được vi phạm)

1. **Backend là nguồn sự thật về giờ giấc.** AI không bao giờ tính giờ; client chỉ hiển thị và bù lệch bằng `server_now`.
2. **Code quyết định, AI chỉ diễn đạt.** Luật trì hoãn, mức giọng (`tone_level`), giờ nhắc đều nằm trong `domain/`. AI chỉ nhận dữ kiện và viết lời.
3. **0 token cho việc lặp lại.** Xử lý theo tầng T0 nút → T1 regex → T2 model nhẹ → T3 model chính; chỉ xuống tầng dưới khi tầng trên không xử lý được.
4. **Không bao giờ kẹt vì AI.** Mọi lỗi API (429/5xx/timeout/validate fail) → câu mẫu trong `ai/templates.py`, phiên vẫn chạy.
5. **Ít gõ.** Mọi lựa chọn có nút; ô tự gõ chỉ là phụ.

## 5. Quy trình làm việc

Làm **đúng thứ tự giai đoạn trong `docs/quy-trinh.md`**; không nhảy giai đoạn, không làm trước việc của giai đoạn sau.

Mỗi giai đoạn: **Đọc → Chốt luật → Plan → Code → Verify → Chạy thử thật → Ghi kết quả**
1. **Đọc** mục giai đoạn trong `quy-trinh.md` + mục liên quan trong `mo-ta-du-an.md`.
2. **Chốt luật:** liệt kê điểm mơ hồ/mâu thuẫn và hỏi tôi trước khi code. Không tự đoán luật nghiệp vụ.
3. **Plan:** trình kế hoạch ngắn (file sẽ tạo/sửa, thứ tự, test sẽ viết) → chờ duyệt.
4. **Code** theo từng thay đổi nhỏ (mục tiêu < ~200 dòng diff mỗi bước). Logic domain: viết test trước (bảng test trong `quy-trinh.md` là bắt buộc).
5. **Verify:** `ruff check`, `pytest`; Mini App thì `npm run build` + mở trình duyệt.
6. **Đối chiếu tiêu chí xong** của giai đoạn; nêu rõ tiêu chí nào cần tôi tự chạy thử thật.
7. **Ghi kết quả** (đạt / chưa đạt / lỗi). Khó chịu khi dùng thử → `docs/nhat-ky-dung-thu.md`.

Việc nhỏ (sửa lỗi, chỉnh câu mẫu, chỉnh ngưỡng config) thì làm luôn → verify → báo cáo.

Nguyên tắc chung:
- Đọc code liên quan trước khi sửa; tái sử dụng cái đã có.
- Chỉ sửa đúng phạm vi. Ý tưởng mới → ghi vào `docs/phuong-huong-phat-trien.md`, không chen vào bản 1.
- Sửa lỗi: tái hiện bằng test → tìm nguyên nhân gốc → sửa.
- Không bịa API của aiogram / google-genai / APScheduler — kiểm tra tài liệu đúng phiên bản.
- Báo cáo trung thực: đổi gì, file nào, kiểm chứng bằng gì, điều gì chưa kiểm chứng.

## 6. Ranh giới

**Luôn làm:** đọc ngưỡng từ `config.py` (không hard-code số phút) · cập nhật `.env.example` khi thêm biến · ghi `ai_calls` cho mọi lần gọi AI · trả `server_now` trong mọi phản hồi API.

**Hỏi trước:** thêm dependency ngoài danh sách GĐ 0 · đổi schema/migration · đổi luật ở mục 4 của `mo-ta-du-an.md` · xoá file/dữ liệu · `git push` · đổi cấu trúc thư mục.

**Không bao giờ:** ghi secret (`BOT_TOKEN`, `GEMINI_KEY_*`, `DATABASE_URL`) vào code/log/commit · để AI tính giờ hoặc quyết định trì hoãn · thêm `# type: ignore`, `noqa`, `pytest.skip` để lách lỗi · sửa test cho khớp code sai · gửi toàn bộ lịch sử chat cho AI · làm tính năng trong `phuong-huong-phat-trien.md`.

## 7. Kiến trúc

```
backend/app/
  main.py        # FastAPI + webhook aiogram + lifespan khởi động scheduler
  config.py      # pydantic-settings: .env + mọi ngưỡng nghiệp vụ
  domain/        # luật THUẦN: clock, session_state, timing, rules — không DB, không mạng
  db/            # models SQLModel, engine/session, Alembic
  services/      # session/commitment/review/stats: đọc DB → gọi domain → ghi event → ActionResult
  scheduler/     # plan_jobs, khôi phục job khi khởi động
  ai/            # schemas, router (light/main/fallback), extract (T2), reply (T3), templates
  bot/           # handler Telegram, bàn phím, regex T1
  api/           # REST cho Mini App + kiểm tra initData
backend/tests/   # test_domain.py, test_services.py, ..., data/intents_vi.jsonl
miniapp/src/     # màn Phiên, Bắt đầu, Tổng kết, Thống kê
docs/
```

**Phụ thuộc một chiều:** `bot`, `api`, `scheduler` → `services` → `domain` + `db`. `domain/` không import gì từ `db`, `services`, `bot`, `ai`, `api`. `ai/` không ghi DB trực tiếp ngoài `ai_calls`.

Quy tắc kỹ thuật cốt lõi:
- **Thời gian:** lưu UTC (`timestamptz`); "hôm nay" theo `Asia/Ho_Chi_Minh` từ 00:00; mọi `now` đi qua `domain/clock.now_utc()` để giả lập được trong test.
- **`end_at`** luôn tính lại từ `session_events`; cột trong `sessions` chỉ là cache.
- **Scheduler:** mọi thay đổi phiên → xoá job tiền tố `session:{id}:` → tạo lại; ghi `scheduled_jobs`; mỗi job kiểm tra lại trạng thái DB trước khi gửi.
- **Máy trạng thái:** lệnh sai trạng thái → lỗi rõ ràng, không im lặng bỏ qua. Chỉ 1 phiên mở tại một thời điểm.
- **AI:** chỉ trả giờ tương đối/giờ địa phương dạng chữ; backend đổi sang UTC. Validate lỗi → `unclear`. Ngữ cảnh gửi đi: luật giọng + tóm tắt phiên (~5 dòng) + 4–6 tin gần nhất.
- **Async:** không gọi hàm blocking trong handler async.

## 8. Bảo mật

- Bot chặn mọi `telegram_id` khác `OWNER_TELEGRAM_ID`.
- API Mini App: kiểm tra chữ ký HMAC `initData` + hạn `auth_date` + đúng owner; không tin `user_id` từ client.
- Không mở port ra ngoài; chỉ qua Cloudflare Tunnel. Không trả stack trace ra ngoài.
- Không log nội dung secret; log lỗi AI/gửi tin ở server.
- Chỉ dùng query qua SQLModel/tham số; không ghép chuỗi SQL.

## 9. Definition of Done (trước khi báo "xong")

- [ ] Đúng luật trong `mo-ta-du-an.md` và tiêu chí xong của giai đoạn trong `quy-trinh.md`
- [ ] `ruff check` sạch, `pytest` qua hết (gồm bảng test bắt buộc của giai đoạn)
- [ ] Ngưỡng nằm trong `config.py`; biến mới có trong `.env.example`
- [ ] Đường lỗi AI/mạng đã xử lý (có câu mẫu dự phòng)
- [ ] Không secret, không code chết, không `print` debug
- [ ] Diff đúng phạm vi giai đoạn; docs cập nhật nếu hành vi thay đổi

## 10. Quy ước code & Git

- Python: type hint đầy đủ, hàm nhỏ, tên `snake_case`, hằng `UPPER_SNAKE_CASE`, Pydantic cho mọi dữ liệu vào/ra. React: component `PascalCase.tsx`, TypeScript strict.
- Comment giải thích *tại sao*. Câu mẫu tiếng Việt chỉ nằm trong `ai/templates.py`.
- **Nhánh:** mỗi giai đoạn một nhánh `feat/stage-<số>-<tên>` (vd. `feat/stage-0-setup`, `feat/stage-1-domain`, `feat/stage-4-bot`), xong gộp vào `main`. Sửa lỗi lẻ: `fix/<mô-tả>`.
- **Commit:** Conventional Commits có scope giai đoạn: `feat(domain): compute end_at from events`. Mỗi commit pass test.

## 11. Giao tiếp

- Trả lời bằng tiếng Việt; code, tên biến, commit bằng tiếng Anh.
- Ngắn gọn; khi có lựa chọn thì đưa khuyến nghị kèm lý do.
