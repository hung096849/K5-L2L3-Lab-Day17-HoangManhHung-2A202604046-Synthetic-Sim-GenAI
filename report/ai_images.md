# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (stable-diffusion-v1-5/stable-diffusion-v1-5), chạy trên Google Colab với T4 GPU, độ phân giải 768×432. Tuân thủ giấy phép CreativeML OpenRAIL-M.
- Prompt (ghi các prompt đã dùng):
  - G1: dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus
  - G2: dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections
  - G3: dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime
  - G4: dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside
  - G5: dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians
- Số ảnh sinh ra: [30]            Số ảnh giữ lại: 19
- Lỗi thường gặp ở ảnh AI: Người bị biến dạng (mặt nhòe, tay chân méo, dáng không giống người), nên đã loại [11] ảnh, chủ yếu ở G1 và G2. Xe và xe buýt hay méo hình, dính vào nhau hoặc không giống xe buýt thật. Biển số, chữ trên biển hiệu vô nghĩa. Nhiều ảnh không đúng góc nhìn dashcam. Trẻ em ở G1 thường không rõ hoặc bị vẽ như người lớn nhỏ. Cảnh mưa ở G2 hay chỉ ra đường ướt mà không thấy hạt mưa. 
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: Hơn: ánh sáng, đường ướt, phản chiếu và bối cảnh Việt Nam (nhà phố, nhiều xe, người) trông thật và đa dạng hơn, có tình huống CARLA không có như sương mù, ngõ hẹp, giờ tan tầm đông đúc. Kém: hình dạng người và xe hay lỗi, phải gán nhãn tay nên tốn công và có thể sai, không có visibility hay mask sẵn, khó kiểm soát chính xác từng chi tiết kịch bản. CARLA cho nhãn tự động chính xác nhưng cảnh lặp, thiếu mưa thật và thiếu bối cảnh Việt Nam.