# Ảnh sinh bằng AI

- Model / công cụ: OpenAI ImageGen. Ảnh 1672×941, JPG. Trước đó có thử Stable Diffusion 1.5 (bản tinh chỉnh `absolute-reality`, 72 ảnh, chạy trên máy) và RealVisXL trên Colab; không dùng vì người và xe ở xa bị méo, bối cảnh ít giống Việt Nam.
- Prompt (ghi các prompt đã dùng): mỗi ảnh một prompt, xem mục cuối.
- Số ảnh sinh ra: 20 (mỗi nhóm 4)            Số ảnh giữ lại: 20, loại 0.
- Lỗi thường gặp ở ảnh AI:
  - Biển số không thật: bị làm mờ hoặc để trống (`g3_01`, `g3_02`, `g5_02`, `g5_04`), ký tự vô nghĩa (`g2_04`).
  - Sai logic giao thông: `g2_01` người băng qua khi đèn đi bộ đang đỏ và ô tô đứng chắn ngang; `g1_04` xe đỗ đè lên vạch qua đường; `g5_04` xe máy dừng trên vạch qua đường.
  - Áo mưa đỏ ở `g2_04` bị nhòe, phần thân dưới lẫn với nền; nền xa trong ảnh mưa đêm chỉ còn đốm sáng nên không gán nhãn được.
  - `g5_01`: xe máy sát đầu xe, người lái che phần lớn xe và tay lái nằm lệch, phối cảnh không tự nhiên.
  - Lặp phong cách: ảnh nào cũng có dải nắp ca-pô ở đáy, cờ Việt Nam xuất hiện ở phần lớn ảnh, ánh sáng và bố cục đẹp hơn ảnh dashcam thật. Model lạm dụng dấu hiệu "Việt Nam" nên có nguy cơ mạng học theo cờ và nắp ca-pô.
  - Không bám hết prompt: `g1_04` học sinh đã ra khỏi xe, không còn bị che; `g1_01` học sinh ở trên vỉa hè, gần như khuất hẳn.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: bối cảnh Việt Nam đa dạng (phố, ngõ, chợ, cầu, đồi chè), thấy rõ hạt mưa và phản chiếu, có sương mù, ngược sáng, học sinh bị xe buýt che một phần, nhiều loại xe và trang phục; 20 ảnh có 157 box (97 `person`, 47 `car`, 13 `bus`), trong khi mỗi ảnh CARLA chỉ có 2–4 vật nhìn thấy.
  - Kém: không có nhãn sẵn nên phải gán tay, không có instance mask, visibility hay depth; không điều khiển được khoảng cách, góc camera, tham số thời tiết; không tái lập chính xác cùng một cảnh; hình học, biển số và luật giao thông có thể sai.
  - Kết luận: dùng CARLA cho nhãn chính xác và kiểm soát che khuất, dùng ảnh AI để bù bối cảnh Việt Nam và thời tiết; cần ảnh dashcam thật để kiểm chứng.

## Cách gán nhãn

Box nháp tạo bằng RT-DETRv2 (`rtdetr_v2_r50vd`, Apache-2.0) trên cả ảnh và các mảnh cắt, sau đó rà từng ảnh với sự hỗ trợ của trợ lý AI (Claude): bỏ nhận nhầm (nắp ca-pô của xe chủ, bóng trong kính, ma-nơ-canh, chậu cây, xe máy), sửa box lệch, thêm 5 vật sót, bật `occluded` cho 58 box và `truncated` cho 13 box bị cắt ở mép ảnh.

Quy ước: không gán xe chủ, người ngồi trong ô tô/xe buýt, xe máy, xe đạp; người cầm ô chỉ lấy phần người; người lái xe hai bánh gán `person`; xe 16 chỗ kiểu Transit/Solati gán `bus`; bỏ vật quá nhỏ (dưới khoảng 20×20 px) hoặc không nhận ra chắc chắn.

## Prompt của 20 ảnh

Phần chung ở đầu mọi prompt:

> Generate one photorealistic 16:9 landscape image. It is a standalone forward-facing windshield-level dashcam frame from inside a stationary or slowly moving car on a Vietnamese street. Unposed candid documentary road image, believable anatomy, realistic shadows, coherent road perspective. A very narrow strip of the camera car hood can be visible. No overlay, timestamp, text caption, split panels, or watermarks.

Phần riêng:

- `g1_01.jpg`: Hue residential street, quiet Sunday morning with mint-colored row houses and tiled gates. A blue-and-white school minibus is fully parked along the right curb just beside a marked crosswalk. A school-age pupil in a pale shirt and backpack is partly hidden by the rear corner, with one visible shoe on a zebra stripe. All traffic is stationary well away from the crossing. Camera moderate distance, calm safe street.
- `g1_02.jpg`: Hai Phong school zone, cool cloudy morning, old yellow walls. One red-and-white school minibus is parked on the left, rear three-quarter view. A school-age pupil with a yellow backpack is just becoming visible from behind the stationary bus, one shoulder and leg on the crossing, on a calm traffic-free street.
- `g1_03.jpg`: Da Nang neighborhood school crossing on a dry afternoon, rows of short palms and white walls. A stationary green bus at the right curb blocks about half of a school-age pupil in uniform who is walking at the edge of the crosswalk, with a backpack and forward leg visible. All vehicles remain stationary.
- `g1_04.jpg`: Quiet Vietnamese small-town school zone on an overcast day, old brick wall, shady tree and a silver minibus parked at the left of the road. A school-age pupil with a red backpack and white uniform has just emerged around the parked bus at the zebra crossing. Standstill traffic, ample space, no danger.
- `g2_01.jpg`: Da Nang at night during tropical rain, water glistening under cool cyan and neutral street lights. A clearly visible adult in a lime-green poncho walks left to right on the zebra crossing, a stationary white sedan waits in the background and rain beads mark the edge of the windshield.
- `g2_02.jpg`: Hue at night under heavy rain, warm yellow shop lighting and dark trees along a riverside boulevard. An adult carrying a transparent umbrella crosses midway on a marked crossing with two distant parked cars. The reflections streak vertically in shallow puddles.
- `g2_03.jpg`: Hai Phong night in a downpour at a broad intersection, a brown raincoat on an adult crossing right to left, red traffic lights reflected in the road. One van and one sedan stopped at the line, with natural dashcam perspective and readable silhouettes.
- `g2_04.jpg`: District street of Ho Chi Minh City at night in heavy rain, an adult in a red raincoat and boots crosses the street diagonally at the zebra crossing. A gray minivan waits in the opposite lane. Sodium light, wet asphalt, and faint blurred headlights farther away.
- `g3_01.jpg`: A one-car-wide residential alley in central Hue on a bright dry morning, pale courtyard walls and potted kumquats. A silver compact is parked tight to the left and a small green hatchback is farther back on the right. Three adults are walking in view, with everyday bags, distinct visible silhouettes.
- `g3_02.jpg`: Daylight Da Nang alley, white and blue courtyard walls and electrical cables, dark parked pickup on the left and a small white hatchback tucked on the right. A person in a striped shirt carrying a grocery bag and two friends walking single-file away from the dashcam, realistic spacing.
- `g3_03.jpg`: Narrow alley in Can Tho at daytime with low sheet-metal shop awnings and a corner snack stall. A dark red compact and a light gray minivan are parked on alternating sides. Three adult pedestrians appear at different depths, with a clear vanishing point and no portrait posing.
- `g3_04.jpg`: Old Hai Phong residential lane at late afternoon, old brick gates beneath green vines. A white compact parked nose-out on the left and a blue sedan along the right, several pedestrians walking past the parked vehicles, warm light with patterned shade from trees.
- `g4_01.jpg`: Thick dawn fog on a damp Vietnamese hills road with tea fields. A blue minibus and a light gray sedan show their rear contours and faint lamps in the lane ahead. One pedestrian under a dark hood walks along the right verge. Haze has natural distance falloff.
- `g4_02.jpg`: Strong low sun shines ahead of a dashcam on an avenue outside Hue. A yellow bus and a black sedan are recognizable as backlit silhouettes in their lanes, one adult with a backpack walks along the left pavement. Glare washes detail gently, readable outlines.
- `g4_03.jpg`: Dense pale fog at a two-lane bridge approach in a small Vietnamese town. A turquoise bus and silver compact move away ahead with faint red tail lights, and an adult carrying a tote stands on the right shoulder behind a low railing.
- `g4_04.jpg`: Vietnamese peri-urban road with translucent mist after sunrise, the low sun shines across from the right. Red minibus ahead, dark pickup and another distant compact car, and a pedestrian under an open black umbrella at the left roadside. Partial silhouettes retain enough detail to identify.
- `g5_01.jpg`: Hanoi morning commuter rush at a broad junction, a blue city bus waits in the right lane amid several cars, with adults on a crosswalk and people on motorbikes in separate lanes. Muted overcast daylight and layered vehicle occlusion.
- `g5_02.jpg`: Ho Chi Minh City avenue at warm late afternoon rush, a white-and-green transit bus stopped beside a waiting group, two passenger cars in the foreground and a few adults crossing a marked side road, realistic motorbike traffic in the distance.
- `g5_03.jpg`: Can Tho busy market street near sundown, one small cream city bus and multiple compact cars in a slow queue, two people visible between stationary vehicles and several people on the sidewalk, clear layered depth with naturally imperfect sign shapes.
- `g5_04.jpg`: Blue-hour rush traffic at a major Da Nang intersection. Red city bus seen from the left rear, white and black cars lined up, adults stepping over a zebra crossing and two riders sitting on motorbikes waiting at the stop line. Damp road, urban glow, coherent traffic direction.
