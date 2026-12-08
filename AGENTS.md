# AGENTS.md — chỉ dẫn thường trực cho agent làm việc trong repo này

Repo này là bản fork của Agent Sprite Forge dùng cho một mục đích cụ
thể: **tạo nhân vật 2D cho EduPlay** — web game giáo dục cho học sinh
tiểu học (repo `HoSuTrungNguyen3105/educational-games`). Mọi agent mở
project này (Antigravity, Claude Code, Codex…) đều phải theo các quy
tắc dưới đây, trừ khi người dùng nói khác ngay trong yêu cầu cụ thể.

## Đường tạo hình mặc định: 2D vẽ bằng model ảnh

- Dùng skill **`generate2dsprite`** (`.agents/skills/generate2dsprite`)
  cho mọi nhân vật. Nguồn vẽ mặc định là **model ảnh của chính môi
  trường đang chạy** (Gemini trong Antigravity) hoặc API đã cấu hình
  nếu có key — đúng thứ tự route mà Skill quy định.
- **HD finish** (mặc định của Skill): nét vẽ 2D mượt như hoạt hình,
  màu tươi sáng, thân thiện với trẻ tiểu học.
- Nền **trong suốt** ở ảnh master và mọi frame.
- Chạy capability check của Skill (forge_doctor) ở đầu phiên và báo
  người dùng route sẽ dùng trước khi vẽ.

## Điều CẤM mặc định

- **Không** dùng `codeart2d` / PixelSpec, **không** ra pixel art, trừ
  khi người dùng yêu cầu pixel/code-drawn rõ ràng trong chính yêu cầu
  đó. Không đề xuất PixelSpec như "phương án 1" hay phương án mặc định.
- Không tự ý đổi phong cách giữa master và các frame: hình dáng, màu
  sắc, trang phục, nhận diện nhân vật phải nhất quán tuyệt đối — đây
  là tiêu chí chất lượng số 1.

## Quy trình bắt buộc cho một nhân vật

1. Vẽ **1 ảnh master tĩnh toàn thân** trước (vẽ vài bản, tự chọn bản
   đẹp và đúng mô tả nhất). **Không dừng lại chờ duyệt giữa chừng** —
   master chỉ là gốc để suy ra hoạt ảnh; trình bày master trong báo
   cáo cuối nhưng làm tiếp luôn. Chỉ dừng chờ duyệt khi người dùng
   yêu cầu rõ trong lượt đó.
2. Ngay sau master, làm hoạt ảnh (mỗi hành động một clip từ
   chính master, qua `video2dsprite` nếu có đường video; nếu không,
   sinh từng frame tĩnh từ master rồi đóng gói bằng script của forge).
   Bộ hành động tối thiểu cho nhân vật EduPlay: **idle, walk, jump**.
3. Đóng gói + QA theo pipeline của Skill, xuất vào
   `output/characters/<id>/`.

## Hợp đồng đầu ra (EduPlay đọc trực tiếp định dạng này)

Thư mục `output/characters/<id>/` phải là một **character bundle** đúng
như bản `output/characters/test-character/` đã có:

- `metadata.json` gồm: `name`, `canvas: [w, h]`, `anchor_px: [x, y]`
  (điểm chạm đất), và `clips` với các khóa `idle` / `walk` / `jump` —
  mỗi clip có `sheet`, `sheet_size: [w, h]`, `frame_size: [w, h]`,
  `frame_count`, `loop`, và `frames[]` (mỗi frame gồm `x`, `y`, `w`,
  `h`, `duration_ms`).
- `sheets/<clip>_sheet.png` và `frames/<clip>/<clip>_<i>.png`.
- `idle` và `walk`: `loop: true`. `jump`: `loop: false`.
- `duration_ms` gợi ý: idle 160–200, walk 130–160, jump 120–180.
- Nhân vật 2D HD: chiều cao nhân vật trong mỗi frame **tối thiểu
  256 px**.

## Phía EduPlay (chỉ để biết, không sửa từ repo này)

EduPlay chỉ **nhận** bundle: chép thư mục nhân vật vào
`public/sprites/characters/<id>/` rồi đăng ký trong
`src/lib/spriteCharacters.js` (nhân vật HD để `finish: "hd"`). Mọi quy
tắc tạo hình nằm ở repo này, không nằm ở EduPlay.

Câu lệnh mẫu để tạo nhân vật (kèm ví dụ đã điền sẵn):
[docs/tao-nhan-vat-2d-eduplay.md](./docs/tao-nhan-vat-2d-eduplay.md).
