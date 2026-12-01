# Ảnh sinh bằng AI

- Model / công cụ:
  - **Gemini Image Generation**: sinh và giữ 14 ảnh (`1376×768`, tỉ lệ 16:9) cho các ảnh đầu mỗi nhóm (`g1_01`–`g1_03`, `g2_01`–`g2_02`, `g3_01`–`g3_03`, `g4_01`–`g4_03`, `g5_01`–`g5_03`).
  - **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, chạy local trên RTX 3050 Ti bằng `diffusers`, `768×432`, 28 bước, tuân thủ giấy phép CreativeML OpenRAIL-M): sinh 15 ảnh, lọc giữ 8 ảnh (`g1_04`, `g2_03`–`g2_05`, `g3_04`–`g3_05`, `g4_04`, `g5_04`).
  - Gán nhãn trong `ai_images/boxes.xml` (236 box: `142 person`, `77 car`, `17 bus`), kiểm tra hợp lệ bằng `scripts/label_ai.py --resume ai_images/boxes.xml`.

- Prompt (ghi các prompt đã dùng):
  - **G1 (Trẻ em bước ra từ sau xe buýt đang đỗ — 4 ảnh):**
    - `dashcam photo, Vietnamese residential street, yellow-and-red Hanoi bus parked on right curb, schoolchild with backpack stepping out from behind the bus, car ahead, daytime`
    - `dashcam photo, tree-lined Vietnamese street, green HCMC bus at bus stop, child emerging from behind the bus to cross road, oncoming silver car, late afternoon`
    - `dashcam photo, Vietnamese street near school gate, white-and-blue minibus parked on right, two schoolchildren stepping out toward crosswalk, parked white car, overcast morning`
    - `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, daytime, realistic street photography, wide angle` (SD 1.5)
  - **G2 (Đêm mưa, người băng qua đường — 5 ảnh):**
    - `dashcam photo, Hanoi street at night, heavy rain, wet road reflections, pedestrian with umbrella crossing crosswalk in front of stopped bus, cars ahead`
    - `dashcam photo, rainy night on wide Vietnamese boulevard, raindrops on windshield, pedestrian in raincoat crossing near Hanoi bus, headlight glare`
    - `street photo at night in rain, pedestrian holding umbrella walking across wet city road, sedan car stopped on street, sharp focus` (SD 1.5, thêm negative prompt `long exposure, light trails, motion blur`)
    - `dashcam view at night in rain, pedestrian in raincoat crossing wet Asian city street, yellow bus and car nearby, streetlights reflecting on wet asphalt` (SD 1.5)
    - `photo from car on rainy night street in Hanoi, pedestrian crossing crosswalk under umbrella, car and bus nearby, wet road reflections` (SD 1.5)
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ — 5 ảnh):**
    - `dashcam photo, narrow Vietnamese urban alley with tube houses, two sedans parked on right, three pedestrians walking along lane, daytime`
    - `dashcam photo, narrow Hanoi alley, white hatchback parked on left, small delivery van on right, woman walking and man riding scooter, morning`
    - `dashcam photo, narrow Vietnamese lane, black SUV parked half on sidewalk, two pedestrians walking and child near doorway, silver sedan ahead`
    - `dashcam photo, narrow Vietnamese alley, parked cars on side, people walking along lane, daytime` (SD 1.5)
    - `dashcam photo, narrow Hanoi residential street, parked white cars, pedestrians walking in daytime, tube houses` (SD 1.5)
  - **G4 (Sương mù hoặc ngược sáng — 4 ảnh):**
    - `dashcam photo, Vietnamese suburban road in dense morning fog, passenger bus with glowing taillights ahead, sedan car, pedestrian on right shoulder`
    - `dashcam photo, thick northern Vietnam winter fog, oncoming white car headlights, blue-and-white bus ahead, person at roadside bus stop`
    - `dashcam photo, Vietnamese city road in harsh sunset backlighting and sun glare, city bus and two cars ahead, pedestrian crossing from right`
    - `dashcam photo, Vietnamese highway in bright sunset sun glare, strong backlighting, cars ahead` (SD 1.5)
  - **G5 (Giờ tan tầm đông đúc — 4 ảnh):**
    - `dashcam photo, crowded Hanoi avenue at late afternoon rush hour, yellow-and-red city bus, cars in traffic, motorbike riders, pedestrians on right curb`
    - `dashcam photo, busy HCMC intersection at rush hour, green city bus on left, cars with brake lights, scooter commuters, pedestrians on crosswalk`
    - `dashcam photo, morning rush hour on crowded Vietnamese city street, city buses, taxis, motorbike riders, pedestrians along curb`
    - `dashcam photo, busy Hanoi street at rush hour, cars, motorbikes with riders, pedestrians, daytime` (SD 1.5)

- Số ảnh sinh ra: 29 ảnh (14 Gemini + 15 SD 1.5) &nbsp;|&nbsp; Số ảnh giữ lại: 22 ảnh (loại 7 ảnh SD 1.5 lỗi nặng; đủ 5 nhóm: G1: 4, G2: 5, G3: 5, G4: 4, G5: 4).

- Lỗi thường gặp ở ảnh AI:
  - Ở SD 1.5, xe dễ bị méo hoặc tách rời chi tiết (cửa xe bung rời, đầu xe dính vào xe máy), ba lô bị nhân đôi.
  - Sinh cảnh đêm mưa hoặc sương mù bằng SD 1.5 rất hay bị hiệu ứng phơi sáng dài (vệt đèn kéo dài làm nhòe hết xe và mất người đi bộ), phải thêm negative prompt để hạn chế.
  - Chữ tiếng Việt nhỏ trên biển hiệu, biển số và bảng đèn xe buýt vẫn hay sai chính tả (ví dụ `TINASUN`, `HA&NOI`).
  - Khó chỉnh đúng tỷ lệ che khuất (ví dụ muốn trẻ em bị xe buýt che đúng một nửa cơ thể thì model hay vẽ lộ hẳn ra ngoài).

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn CARLA:** Bối cảnh đường phố Việt Nam rất thật (nhà ống, dây điện, xe buýt Hà Nội/TP.HCM, xe máy đông đúc, mưa có giọt trên kính, sương mù và lóa nắng tự nhiên), đa dạng nhanh được nhiều ca hiếm mà không bị lỗi xuyên cây hay trụ hầm cắt đôi xe như lô CARLA.
  - **Kém CARLA:** Không có sẵn nhãn tự động (phải tự gán box 2D, không có mask segmentation, `visibility`, depth hay LiDAR); không kiểm soát được thông số chính xác (khoảng cách, góc camera) hay tạo chuỗi frame liên tiếp để tracking; tốn công lọc bỏ ảnh hỏng (SD 1.5 phải loại gần một nửa).
