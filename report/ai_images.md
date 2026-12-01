# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, thư viện diffusers) chạy trên Google Colab GPU T4, ảnh 768×432. Gán nhãn bằng `scripts/label_ai.py`, lưu ở `ai_images/boxes.xml`.
- Prompt (ghi các prompt đã dùng):
  - Lần 1 (prompt gợi ý trong SCENARIO, 50 bước, không có negative prompt, 5 ảnh mỗi nhóm):
    - G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
    - G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
    - G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
    - G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
    - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
  - Lần 2 (sinh lại G2, G4, G5 vì lần 1 hỏng nhiều; 40 bước, guidance 8, seed 1000+i):
    - G2: `dashcam photo from inside a car, Hanoi street at night, heavy rain, a pedestrian with umbrella crossing the road in front of the car, cars and a bus ahead, wet asphalt reflecting street lights, sharp focus, realistic`
    - G4: `dashcam photo from inside a car, Vietnamese road in dense fog, a bus and two cars ahead on the road, a person walking on the roadside, headlights on, sharp focus, realistic`
    - G5: `dashcam photo at street level, crowded Vietnamese city street at rush hour, a city bus and cars ahead, pedestrians on sidewalk, realistic, sharp focus`
    - Negative prompt: `bokeh, blurry, out of focus, puddle close-up, low angle, aerial view, top-down, cartoon, painting, deformed, distorted face, extra limbs, empty road`
- Số ảnh sinh ra: 43 (lần 1: 25, lần 2: 18)            Số ảnh giữ lại: 25 (loại 18)

  | Nhóm | Sinh | Giữ | Lý do loại |
  |---|---:|---:|---|
  | G1 trẻ em sau xe buýt | 5 | 5 | Không loại |
  | G2 đêm mưa | 5 + 7 | 5 | Lần 1 cả 5 ảnh là bokeh mờ, chụp sát vũng nước, không có vật để gán; lần 2 loại 1 ảnh xe biến dạng, 1 ảnh nhòe chuyển động |
  | G3 ngõ hẹp | 5 | 5 | Không loại |
  | G4 sương mù | 5 + 7 | 6 | Lần 1 có 4 ảnh chỉ là đường trống hoặc chỉ có xe máy; lần 2 loại 2 ảnh (1 ảnh trùng bố cục với ảnh đã giữ, 1 ảnh vệt đèn kéo dài) |
  | G5 tan tầm | 5 + 4 | 4 | Lần 1 có ảnh nhìn từ trên cao (không phải dashcam), người méo, quá đông không gán được |

  Nhãn: 106 box (58 `person`, 35 `car`, 13 `bus`). Xe van/minibus chở khách gán `bus`, không gán xe máy/xe đạp, người lái xe máy gán `person`. Ảnh `g3_05` không có box vì chỉ có xe máy đỗ.
- Lỗi thường gặp ở ảnh AI:
  - Prompt chung chung thì model ra ảnh "nghệ thuật": bokeh, chụp sát mặt đường, nhìn từ trên cao, không đúng góc dashcam (G2, G5 lần 1).
  - Không làm theo đủ yêu cầu trong prompt: sương mù thì ra đường trống, thiếu xe buýt và người (G4 lần 1); hiếm khi có người băng qua ngay trước xe.
  - Méo hình: mặt trẻ em và người bị biến dạng (g1_05, G5), xe bị kéo dài hoặc dính vào nhau, chữ trên biển hiệu và biển số vô nghĩa.
  - Xe buýt thường là minibus/xe van kiểu cũ, ít giống xe buýt Việt Nam thật; nhiều xe máy nhưng hình dạng xe máy hay bị lỗi.
  - Ảnh đêm có vệt đèn và nhòe chuyển động, khó xác định biên vật để gán box.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: bối cảnh đa dạng và giống Việt Nam hơn (ngõ hẹp, dây điện, xe máy, nhà ống); thời tiết thể hiện rõ (mưa có phản chiếu, sương mù dày) trong khi CARLA gần như không thấy mưa; người và xe đa dạng về ngoại hình, có trẻ em; xe đặt đúng chiều đường, không xuyên tường như lô CARLA.
  - Kém: không có nhãn tự động, phải gán box bằng tay, tốn công và có sai số; không kiểm soát được chính xác vị trí, khoảng cách, số lượng vật (khó tạo đúng ca "người ló ra từ sau xe buýt"); có lỗi méo hình và chữ vô nghĩa; không có depth, mask hay visibility như CARLA; tỉ lệ ảnh hỏng cao (18/43) nên phải lọc thủ công.
