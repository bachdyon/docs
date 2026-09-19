# Hướng dẫn kích hoạt VFX-JS cho image effect

VFX-JS được tích hợp dưới capability `image.vfx_js@1` trong
`@video-agent/remotion-effects`. Adapter render ảnh ở đúng kích thước
composition, giữ một WebGL runtime xuyên suốt effect và crossfade từ ảnh gốc
trong lúc khởi tạo để không sinh frame đen.

## Quy tắc kích hoạt

Chỉ kích hoạt khi effect có một lý do biên tập cụ thể. Nếu không trả lời được
effect đang nhấn vào điều gì, không thêm effect.

1. Xác định intent: `stylize`, `impact`, `transition`, `cyber`, `texture` hoặc
   `emphasis`.
2. Kiểm tra ảnh nguồn có đủ độ phân giải cho output cuối hay không.
3. Chọn một preset phù hợp với intent và giữ thời lượng trong khoảng khuyến nghị.
4. Mặc định dùng `intensity = subtle`; chỉ dùng `normal` hoặc `strong` cho hook,
   beat, cao trào hoặc một cú chuyển ngắn.
5. Không chạy quá một `image.vfx_js@1` liên tục trên cùng một ảnh.
6. Render kiểm tra ở frame đầu, frame giữa và frame cuối trước khi xuất video.

## Chọn preset theo ý đồ

| Ý đồ | Preset nên dùng | Khi kích hoạt | Khi tránh |
|---|---|---|---|
| Stylize nhẹ | `BloomEffect`, `VignetteEffect`, `HueShiftEffect` | Ảnh cần có atmosphere nhưng vẫn phải đọc rõ | Ảnh đã nhiều glow hoặc màu đã quá mạnh |
| Digital/cyber | `RgbShiftEffect`, `ChromaticEffect`, `ScanlineEffect`, `MatrixEffect` | Chủ đề công nghệ, dữ liệu, lỗi tín hiệu | Portrait cần màu da tự nhiên hoặc chữ nhỏ |
| Pixel/retro | `PixelateEffect`, `TilePixelateEffect`, `DitherEffect`, `HalftoneEffect` | Hook, reveal, chuyển ảnh sang look game/retro | Asset có thông tin nhỏ cần đọc |
| Impact/glitch | `GlitchEffect`, `BadJpegEffect`, `SliceShiftEffect`, `PixelSortEffect` | Một burst ngắn đúng beat hoặc khoảnh khắc phá nhịp | Chạy liên tục, cảnh kể chuyện mềm, nội dung trang trọng |
| Color treatment | `DuotoneEffect`, `TritoneEffect`, `GradientMapEffect`, `RainbowEffect` | Chuyển mood hoặc tạo hệ màu cho montage | Cảnh cần giữ màu sản phẩm/chứng cứ |
| Distortion | `WarpEffect`, `PatternRefractionEffect`, `SinewaveEffect` | Dream, tension, reveal hoặc chuyển trạng thái | Chủ thể ở sát mép hoặc hình cần hình học chính xác |

## Pointer deterministic trong Remotion

`VoronoiEffect` không cần pointer thật. Adapter tự phát `pointermove` ở mỗi
frame từ `frame / fps`, `pointer_seed` và quỹ đạo đã chọn. Vì vậy cùng một
composition, cùng props và cùng seed sẽ cho cùng một chuyển động khi render
headless.

- `pointer_mode = "orbit"`: quỹ đạo vòng quanh tâm; phù hợp cho Voronoi và
  distortion có tính liên tục.
- `pointer_mode = "sweep"`: quét ngang nhẹ; phù hợp cho reveal hoặc chuyển
  động một chiều.
- `pointer_x`, `pointer_y`: tâm quỹ đạo theo tỉ lệ 0–1 của composition.
- `pointer_amplitude`, `pointer_frequency`, `pointer_seed`: biên độ, tốc độ và
  seed để khóa kết quả.

Ví dụ cho Voronoi:

```toml
params = {
  preset = "VoronoiEffect",
  fit = "cover",
  src_opacity = 0.8,
  allow_experimental = false,
  pointer_mode = "orbit",
  pointer_x = 0.5,
  pointer_y = 0.5,
  pointer_amplitude = 0.2,
  pointer_frequency = 0.7,
  pointer_seed = 17
}
```

Không cần mở Studio, di chuột hoặc tạo input ngoài. `pointer_mode = "none"`
vẫn là lựa chọn mặc định cho các preset không dùng pointer; riêng Voronoi sẽ
fallback sang `orbit` nếu không truyền mode.

## Stateful production effects

Ba preset simulation dưới đây đã được cho phép dùng production trong Remotion:

- `ParticleEffect`: có thể dùng `pointer_mode = "orbit"` hoặc `"sweep"` để
  phát particle quanh một vị trí deterministic.
- `FluidEffect`: dùng cùng pointer ảo để tạo chuyển động/splat ổn định theo
  frame.
- `ParticleExplodeEffect`: tự trigger khi effect bắt đầu trong `EffectStack`,
  phù hợp cho burst tại một mốc `start_seconds` xác định.

Điều kiện bắt buộc cho cả ba:

- Render tuần tự từ frame 0 bằng `--concurrency=1`.
- Không đánh giá bằng một frame độc lập khi cần kiểm tra simulation state.
- Kiểm tra frame đầu, frame giữa và frame cuối của đoạn effect.
- Giữ source đủ độ phân giải và kiểm tra không có frame đen sau khi WebGL init.

## Effect experimental — không tự động kích hoạt

Các preset dưới đây bị khóa mặc định bằng `allow_experimental = false`:

`JPEGGlitchEffect` không được expose trong capability Remotion hiện tại vì
chưa có async bridge chờ kết quả codec ổn định theo từng frame. Source upstream
vẫn được giữ trong vendor/test history, nhưng không được chọn trong render plan
production.

`DatamoshEffect` cũng không được expose trong capability Remotion image hiện tại
vì cần source video có motion/vector frame. Source upstream và artifact test
được giữ lại cho lịch sử, nhưng không được chọn trong render plan production.

`VoronoiEffect` đã được đưa vào nhóm production của adapter vì trajectory được
điều khiển bằng frame. Tuy vậy, đây vẫn là điều kiện bắt buộc: không được để
pointer ngẫu nhiên hoặc phụ thuộc chuột người dùng.

Để bật một preset experimental, render plan phải ghi rõ lý do và điều kiện:

```toml
[[effects]]
id = "IMAGE_FX_001"
target_id = "IMAGE_001"
effect = "image.vfx_js"
version = 1
start_seconds = 1.2
end_seconds = 1.7
enabled = true
intent = "impact"
intensity = "strong"
reason = "Particle burst xuất hiện đúng lúc logo biến mất ở cuối hook."
params = {
  preset = "ParticleExplodeEffect",
  fit = "cover",
  src_opacity = 1
}
```

## Chất lượng bắt buộc

- Render trực tiếp ở độ phân giải composition cuối, không upscale sau effect.
- Không trung gian qua screenshot, PNG hoặc MP4.
- Giữ `--gl=angle` khi render Remotion.
- Giữ `concurrency=1` cho `ParticleEffect`, `FluidEffect` và
  `ParticleExplodeEffect`; đây là yêu cầu của simulation state, không phải yêu
  cầu về pointer thật.
- Giữ crop `cover/contain` giống nhau giữa ảnh DOM và canvas nguồn.
- Không dùng source ảnh thấp hơn output nếu cần giữ chi tiết tuyệt đối.
- Kiểm tra frame không đen, không lật trục Y, không mất alpha và không đổi màu
  ngoài chủ ý.

## Mẫu dùng an toàn

```toml
[[effects]]
id = "IMAGE_FX_001"
target_id = "IMAGE_001"
effect = "image.vfx_js"
version = 1
start_seconds = 0.0
end_seconds = 1.2
enabled = true
intent = "stylize"
intensity = "subtle"
reason = "Bloom nhẹ để tách ảnh chân dung khỏi nền tối trong đoạn reveal."
timing = { enter_seconds = 0.2, hold_seconds = 0.6, exit_seconds = 0.25 }
params = {
  preset = "BloomEffect",
  fit = "cover",
  src_opacity = 0.45,
  allow_experimental = false
}
```

## Không kích hoạt

Nếu ảnh có headline, logo, bảng số liệu hoặc chi tiết cần đọc, ưu tiên không
dùng VFX-JS trên chính layer đó. Có thể đặt effect ở background image riêng,
giữ foreground text/logo sạch, rồi dùng `EffectStack` với `target_id` khác nhau.
