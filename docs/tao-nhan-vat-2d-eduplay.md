# Câu lệnh tạo nhân vật 2D cho EduPlay (chạy ngay trong project này)

Dán nguyên khối **CÂU LỆNH MẪU** ở dưới cho agent đang mở project này
(Antigravity), thay phần trong `[ngoặc vuông]` bằng nhân vật muốn tạo.
Đường tạo hình là **generate2dsprite vẽ bằng model ảnh Gemini của
Antigravity** — nhân vật 2D nét mượt (HD), **KHÔNG dùng codeart2d
PixelSpec, không ra pixel**. Quy tắc thường trực nằm ở
[AGENTS.md](../AGENTS.md) ở thư mục gốc.

Cuối file có sẵn ví dụ đã điền sẵn: **Sao Vàng bản 2D** — bản vẽ lại
của mascot hiện tại theo đúng thiết kế cũ, chỉ khác là 2D thay vì pixel.

---

## CÂU LỆNH MẪU (copy từ đây)

```
Sử dụng Skill generate2dsprite trong .agents/skills.
Tạo một nhân vật 2D hoàn chỉnh cho game giáo dục trẻ em, vẽ bằng model
ảnh của chính bạn (Gemini), KHÔNG dùng codeart2d/PixelSpec, không làm
pixel art.
Lưu kết quả vào output/characters/[ten-thu-muc-nhan-vat]/.
Trước khi thực hiện, hãy đọc hướng dẫn của Skill và cho tôi biết quy
trình.

[MÔ TẢ NHÂN VẬT — viết tự do, càng cụ thể càng tốt: loài/hình dáng,
màu sắc chủ đạo, khuôn mặt và biểu cảm, trang phục, phụ kiện, tư thế
đặc trưng, tính cách toát lên.]

Yêu cầu đồ họa:
- Phong cách 2D hoạt hình nét mượt (HD finish mặc định của Skill),
  màu sắc tươi sáng, thân thiện với trẻ tiểu học.
- Nền TRONG SUỐT ở mọi ảnh/frame.
- Giữ NGUYÊN hình dáng, màu sắc, trang phục và nhận diện nhân vật ở
  ảnh master và trong TẤT CẢ các frame — đây là tiêu chí quan trọng
  nhất.
- Mỗi frame, chiều cao nhân vật tối thiểu 256 px.

Quy trình bắt buộc:
1. Vẽ 1 ảnh master tĩnh toàn thân trước, KHÔNG dừng chờ tôi duyệt — làm tiếp luôn toàn bộ hoạt ảnh.
2. Ngay sau master, làm luôn hoạt ảnh. Ưu tiên image-to-video
   (video2dsprite) nếu có đường video; nếu không, sinh từng frame
   tĩnh của mỗi hành động từ chính ảnh master rồi đóng gói bằng
   script đóng gói clip của forge. Ba hành động:
   - idle: đứng tại chỗ, nhún nhẹ, chớp mắt, tay vẫy/chuyển động vui vẻ.
   - walk: bước đi tự nhiên, tay chân luân phiên.
   - jump: bật nhảy, tay giơ cao, chân co, rồi tiếp đất.
3. Đóng gói đầu ra ĐÚNG định dạng character bundle của forge (giống hệt
   output/characters/test-character/ mà forge đã xuất):
   - metadata.json gồm: name, canvas [w,h], anchor_px [x,y] (điểm chạm
     đất), clips.idle / clips.walk / clips.jump — mỗi clip có sheet,
     sheet_size [w,h], frame_size [w,h], frame_count, loop và frames[]
     (mỗi frame có x, y, w, h, duration_ms).
   - idle và walk: loop = true. jump: loop = false.
   - duration_ms gợi ý: idle 160–200, walk 130–160, jump 120–180.
   - sheets/<hành động>_sheet.png và frames/<hành động>/<hành động>_<số>.png.
4. Xong xuôi báo lại: đường dẫn thư mục kết quả + xem trước từng hành
   động.
```

---

## VÍ DỤ ĐÃ ĐIỀN: Sao Vàng bản 2D

```
Sử dụng Skill generate2dsprite trong .agents/skills.
Tạo một nhân vật 2D hoàn chỉnh cho game giáo dục trẻ em, vẽ bằng model
ảnh của chính bạn (Gemini), KHÔNG dùng codeart2d/PixelSpec, không làm
pixel art.
Lưu kết quả vào output/characters/star-mascot-2d/.
Trước khi thực hiện, hãy đọc hướng dẫn của Skill và cho tôi biết quy
trình.

Hãy tạo một nhân vật mascot ngôi sao vàng đáng yêu dành cho game giáo
dục.

Thiết kế nhân vật:
- Cơ thể là ngôi sao 5 cánh màu vàng tươi, các đầu cánh bo tròn, thân
  hình mũm mĩm.
- Khuôn mặt vui nhộn, mắt to long lanh màu nâu đen, một mắt nháy, miệng
  mở cười màu đỏ hồng và hai má hồng.
- Đội mũ tốt nghiệp màu xanh dương đậm, có phần chóp và tua rua màu
  vàng.
- Hai tay nhỏ đeo găng tay trắng, hai chân mang giày thể thao xanh
  dương phối trắng.
- Tạo dáng năng động, một tay giơ lên chào, một chân co lên như đang
  nhảy vui vẻ.
- Tổng thể dễ thương, thân thiện, tích cực, phù hợp với trẻ em tiểu
  học.

Yêu cầu đồ họa:
- Phong cách 2D hoạt hình nét mượt (HD finish mặc định của Skill),
  bảng màu vàng – xanh dương – trắng – hồng hài hòa, silhouette dễ
  nhận diện.
- Nền TRONG SUỐT ở mọi ảnh/frame.
- Giữ NGUYÊN hình dáng, màu sắc, trang phục và nhận diện nhân vật ở
  ảnh master và trong TẤT CẢ các frame — đây là tiêu chí quan trọng
  nhất.
- Mỗi frame, chiều cao nhân vật tối thiểu 256 px.

Quy trình bắt buộc:
1. Vẽ 1 ảnh master tĩnh toàn thân trước, KHÔNG dừng chờ tôi duyệt — làm tiếp luôn toàn bộ hoạt ảnh.
2. Ngay sau master, làm luôn hoạt ảnh. Ưu tiên image-to-video
   (video2dsprite) nếu có đường video; nếu không, sinh từng frame
   tĩnh của mỗi hành động từ chính ảnh master rồi đóng gói bằng
   script đóng gói clip của forge. Ba hành động:
   - idle: đứng tại chỗ, nhún nhẹ, chớp mắt và chuyển động tay vui vẻ.
   - walk: bước đi tự nhiên, hai chân và hai tay chuyển động luân
     phiên.
   - jump: bật nhảy lên, hai tay giơ cao, chân co lại rồi tiếp đất.
3. Đóng gói đầu ra ĐÚNG định dạng character bundle của forge (giống
   hệt output/characters/test-character/ mà forge đã xuất):
   - metadata.json gồm: name, canvas [w,h], anchor_px [x,y] (điểm
     chạm đất), clips.idle / clips.walk / clips.jump — mỗi clip có
     sheet, sheet_size [w,h], frame_size [w,h], frame_count, loop và
     frames[] (mỗi frame có x, y, w, h, duration_ms).
   - idle và walk: loop = true. jump: loop = false.
   - duration_ms gợi ý: idle 160–200, walk 130–160, jump 120–180.
   - sheets/<hành động>_sheet.png và frames/<hành động>/<hành động>_<số>.png.
4. Xong xuôi báo lại: đường dẫn thư mục kết quả + xem trước từng hành
   động.
```

---

## Sau khi forge tạo xong — đưa nhân vật vào EduPlay

1. Chép cả thư mục kết quả vào `public/sprites/characters/<tên thư
   mục>/` trong repo EduPlay (chỉ cần `metadata.json` + `sheets/` +
   `frames/`).
2. Đăng ký nhân vật (báo Muse làm qua PR, hoặc tự sửa 3 chỗ):
   - `src/lib/spriteCharacters.js`: thêm 1 mục vào `SPRITE_CHARACTERS`
     với `finish: "hd"` (nhân vật pixel cũ để `finish: "pixel"`).
   - `SPRITE_CHARACTER_IDS` trong
     `src/games/_shared/lib/dressUpAvatarData.js` (client).
   - Allowlist tương ứng trong `server/src/lib/outfitCatalog.js`
     (server).
3. Học sinh mở Hồ sơ → Tuỳ chỉnh → tab **🎨 2D** là chọn được nhân vật;
   pet cũng chọn được ở tab 🎨 2D của màn tuỳ chỉnh pet.

## Lưu ý

- Không gắn API key nào vào forge: đường vẽ ở đây là model ảnh có sẵn
  trong Antigravity. Nếu một ngày muốn chạy forge ngoài Antigravity
  thì mới cần cấu hình key riêng.
- Ảnh master là gốc nhận diện: duyệt kỹ master trước khi cho làm hoạt
  ảnh, vì mọi frame đều suy ra từ master — master lệch là cả bộ lệch.
- Bản Sao Vàng pixel hiện tại vẫn dùng bình thường trên web (hero
  trang chủ + tab 🎨 2D) cho tới khi bản 2D sẵn sàng; muốn thay mascot
  hero sang bản 2D thì chỉ cần đổi nhân vật đăng ký cho hero.
