# Ảnh sinh bằng AI

- Model / công cụ:
  - **17 ảnh chính (`1376×768`, `.jpg`):** sinh bằng công cụ tạo ảnh tích hợp (`image-generator`, Gemini image generation) cho đủ 5 nhóm G1–G5 (`g1_01..03`, `g2_01..04`, `g3_01..03`, `g4_01..03`, `g5_01..04`).
  - **5 ảnh bổ sung (`640×384`, `.png`):** chọn lọc từ bộ fallback `stable-diffusion-v1-5/stable-diffusion-v1-5` (`steps=28`, `guidance_scale=7.5`, `PNDMScheduler`) trong `data/class_pack/genai/fallback/` (`g1_04.png`, `g1_05.png`, `g1_06.png`, `g3_04.png`, `g4_04.png`).
- Prompt (ghi các prompt đã dùng):
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ** (`g1_01..03`):
    `photorealistic wide-angle car dashcam photo, eye-level road perspective from behind windshield, Vietnamese residential street, realistic lighting, clear sharp vehicles and people` kết hợp biến thể:
    1. `Morning daylight, blue/white Vietnamese city bus parked at roadside stop, a schoolchild with backpack stepping out from behind the rear of the bus onto the road, a parked car nearby`
    2. `Overcast afternoon, yellow/green bus stopped on a tree-lined Vietnamese street, a child in casual clothes emerging from behind the parked bus, a sedan approaching in the adjacent lane`
    3. `Late afternoon sunlight, white minibus parked near a residential sidewalk in Vietnam, child stepping out into the street partially occluded by the bus, motorbikes and a car further ahead`
  - **G2 — Đêm mưa, người băng qua đường** (`g2_01..04`):
    `photorealistic wide-angle car dashcam photo, Hanoi / Vietnamese city street at night in heavy rain, wet asphalt reflections of streetlights and headlights, rain streaks, clear vehicles and pedestrians` với 4 biến thể: người cầm ô qua vạch sang đường trước xe buýt và ô tô (`g2_01`), người mặc áo mưa vàng qua ngã tư có Vinabus và ô tô (`g2_02`), hai người cầm ô sang đường trên đại lộ đêm mưa (`g2_03`), người mặc áo mưa đen cầm ô sang đường gần nhà chờ xe buýt qua cần gạt mưa (`g2_04`).
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ** (`g3_01..03`):
    `photorealistic wide-angle car dashcam photo, narrow Vietnamese urban alley / residential street in daytime, tube houses and shopfronts, overhead wires, parked cars along the side, pedestrians walking` với 3 biến thể: ngõ nắng sáng có hai sedan đỗ bên phải (`g3_01`), ngõ râm mát có SUV trắng và hatchback bạc đỗ bên trái (`g3_02`), ngõ chợ buổi sáng có xe tải nhỏ Suzuki đỗ và nhiều người đi bộ (`g3_03`).
  - **G4 — Sương mù hoặc ngược sáng** (`g4_01..03`):
    `photorealistic wide-angle car dashcam photo, Vietnamese road in dense morning fog OR strong low-sun backlighting glare, bus and cars ahead, pedestrian on roadside, realistic visibility reduction` với 3 biến thể: đường tỉnh sương mù dày có xe khách Hoàng Long, 2 ô tô và người đi bộ lề phải (`g4_01`), quốc lộ nhiều cây trong sương mù có xe khách đỏ, sedan và người dắt xe đạp (`g4_02`), đường phố ngược sáng hoàng hôn gắt có xe buýt, ô tô và người đội nón lá sang đường (`g4_03`).
  - **G5 — Giờ tan tầm đông đúc** (`g5_01..04`):
    `photorealistic wide-angle car dashcam photo, crowded Vietnamese city street at evening/morning rush hour, dense traffic with city buses, cars, motorbike riders, and pedestrians` với 4 biến thể: giờ tan tầm Hà Nội với 2 xe buýt Transerco (`g5_01`), ngã tư TP.HCM giờ cao điểm với xe buýt xanh đang rẽ (`g5_02`), phố Hà Nội tắc đường chiều muộn với xe buýt xanh, taxi và xe máy (`g5_03`), đoạn đường đông đúc cạnh bến xe Kim Mã với 2 xe buýt Transerco/VinBus, ô tô, xe máy và người đi bộ (`g5_04`).
  - **Prompt SD 1.5 fallback** (`g1_04..06`, `g3_04`, `g4_04`):
    `Realistic forward-facing dashcam photograph on a residential street in Vietnam, one stationary city bus at the curb and one child stepping out from behind the bus, natural proportions, documentary road safety dataset, clear silhouettes, dry overcast morning` (negative: `extra pedestrians, extra buses, distorted limbs, warped wheels, duplicate objects, unreadable large text, watermark, illustration`).
- Số ảnh sinh ra: 25 (17 ảnh từ `image-generator` + 8 ảnh từ `fallback` SD 1.5). Số ảnh giữ lại: 22 (giữ cả 17 ảnh `image-generator` và 5 ảnh SD 1.5; loại 3 ảnh SD 1.5 bị biến dạng xe nặng hoặc không có đối tượng cần gán: `candidate-03.png`, `candidate-07.png`, `candidate-08.png`).
  - Phân bố trong `ai_images/`: đạt đủ 5 nhóm, mỗi nhóm tối thiểu 4 ảnh — G1 có 6 ảnh (`g1_01..06`), G2 có 4 ảnh (`g2_01..04`), G3 có 4 ảnh (`g3_01..04`), G4 có 4 ảnh (`g4_01..04`), G5 có 4 ảnh (`g5_01..04`).
  - Tổng hợp nhãn trong [boxes.xml](../ai_images/boxes.xml): 22 ảnh, tổng 177 box (`person`: 105, `car`: 54, `bus`: 18).
- Lỗi thường gặp ở ảnh AI:
  - **Ở SD 1.5 (`640×384`):** hay bỏ sót đối tượng trong prompt (ví dụ yêu cầu có xe buýt nhưng ảnh chỉ có trẻ em hoặc ô tô con như `g1_04.png`, `g3_04.png`, `g4_04.png`); méo hình học bánh xe và đầu xe (`candidate-03.png`); chi tiết khuôn mặt/bàn tay và chữ biển số bị nhòe.
  - **Ở `image-generator` (`1376×768`):** tỷ lệ người và xe rất tốt nhưng chữ trên biển hiệu/biển số vẫn có chỗ sai chính tả hoặc lặp biển số giữa các ảnh (`29B-123.45` xuất hiện ở cả `g1_02.jpg` và `g5_03.jpg`); một số ảnh tự thêm khung taplo, gương chiếu hậu hoặc timestamp giả của dashcam ở viền ảnh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn CARLA:** Bối cảnh giao thông Việt Nam chân thực vượt trội (ngõ hẹp, biển hiệu tiếng Việt, xe buýt Vinabus/Transerco, đông đúc xe máy, vạch sang đường, phản xạ đèn trên mặt đường đêm mưa và sương mù/ngược sáng tự nhiên hơn hẳn lô CARLA); nhân vật đa dạng (trẻ em, người đội nón, mặc áo mưa, cầm ô) và không bị lỗi vật lý như xe buýt đâm xuyên cây hay cột hầm.
  - **Kém CARLA:** Không có ground-truth tự động (phải tự gán 143 box vào `boxes.xml`, không có semantic/instance mask hay chỉ số `visibility` chính xác); khó kiểm soát chặt chẽ tham số hình học (khoảng cách mét, góc FOV, mật độ chính xác) và vẫn có rủi ro ảo giác chi tiết nhỏ (biển số, chữ viết, vật thể thừa/thiếu so với prompt).
