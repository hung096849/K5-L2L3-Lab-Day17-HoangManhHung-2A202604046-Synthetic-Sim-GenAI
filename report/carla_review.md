# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh tối xám, bầu trời nhiều mây và có đèn đường nên gần với chập tối, tạm chấp nhận so với mặt trời −8°. Tuy nhiên không thấy hạt mưa, không có vũng nước và mặt đường chỉ có vài vệt sáng nhẹ, chưa thể hiện được mưa 42 như S-01. Xe buýt Fuso Rosa nằm ngang đường đúng yêu cầu, nhưng đặt rất thẳng và đều, khá giống bố trí cố định. Người đi bộ băng ngang ngay trước xe buýt, thấy rõ từ đầu đến chân, không bị che. Không có xe con phía trước hay xe chạy tự do, đường rất vắng so với "tối đa 40 xe, 20 người". Nền cảnh gồm tòa nhà đỏ bên trái và nhà nhỏ bên phải, khá trống.
- Nhận xét nhãn: Box bus #1 (vis=0.99) bao sát thân xe từ đầu đến đuôi, mask phủ đúng. Box person #3 (vis=1.00) bao khít người từ đầu đến chân. Hai nhãn đúng lớp, nên giữ cả hai. Không thấy vật nào thiếu nhãn. Ảnh chỉ có ca dễ (visibility gần 1), chưa có ca che khuất để huấn luyện.
- Cần cải thiện kịch bản: Tăng mưa lên khoảng 60–80 và bật mặt đường ướt để có phản chiếu. Hạ mặt trời xuống khoảng −8° đến −12° cho tối rõ hơn. Thêm xe con phía trước và vài xe chạy tự do. Dịch người đi bộ sát đầu xe buýt hoặc cho ló ra từ sau thân xe để có thêm frame visibility thấp.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời tối, có đèn đường và hơi sương, mặt đường ướt nhẹ với vài vệt phản chiếu nhưng không thấy hạt mưa. Xe buýt nằm chéo đường, đầu xe sát bức tường đá bên phải, một cái cây xuyên qua nóc và cửa sổ xe (lỗi vật lý, không thật). Người đi bộ đứng sát đầu xe buýt, thấy rõ toàn thân, chưa bị che. Không có xe con hay xe khác, đường vắng.
- Nhận xét nhãn: Box bus #1 (vis=0.94) bao sát thân xe, vis giảm do cây che nóc, nên giữ. Box person #3 (vis=1.00) khít người, đúng lớp. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đặt lại vị trí xe buýt để không đâm vào cây (lọc điểm spawn có cây/tường). Tăng mưa lên khoảng 60–80. Thêm xe con phía trước và xe chạy tự do. Cho người đi bộ ló ra từ sau xe buýt để có ca visibility thấp.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư chập tối, trời xám, đèn đường sáng, mặt đường ẩm nhẹ nhưng không thấy hạt mưa. Xe buýt nằm ngang giữa đường, đúng kịch bản. Người đi bộ vừa đi qua đầu bánh sau xe buýt, thấy rõ toàn thân, không bị che. Không có xe con hay xe khác, ngã tư rất vắng.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) có box khít, đúng lớp. Không thiếu nhãn. Cả hai vật đều rõ, chỉ là ca dễ.
- Cần cải thiện kịch bản: Tăng mưa (khoảng 60–80) và bật đường ướt. Thêm xe con phía trước và xe chạy trên ngã tư. Cho người đi bộ ló ra từ sau xe buýt để có ca bị che.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, có đèn đường và sương nhẹ, mặt đường hơi ướt nhưng không thấy mưa. Cây thông che góc trái trên của xe buýt. Người đi bộ đứng sát bánh sau xe buýt, trên mép vỉa hè, chưa băng ngang đường như S-01. Có một xe đỏ ở xa bên phải, đây là ảnh duy nhất trong nhóm này có xe con ở xa.
- Nhận xét nhãn: Bus #1 (vis=0.93) giảm do cây che, box vẫn sát, nên giữ làm ca che khuất nhẹ. Person #3 (vis=1.00) khít. Car #16 (vis=1.00) khá nhỏ nhưng đủ rõ, nên giữ. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đặt người đi bộ giữa lòng đường thay vì sát vỉa hè. Thêm xe con gần hơn phía trước xe buýt. Tăng mưa để thấy hạt và phản chiếu rõ hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Quảng trường có gạch hồng, chậu hoa, tòa nhà cao tầng, trời tối nhưng đường sáng hơn mức chập tối. Không thấy mưa. Xe buýt hơi nghiêng, bánh trái thấp hơn bánh phải, nhìn như lơ lửng (lỗi vật lý). Người đi bộ băng ngang thấy rõ toàn thân. Sau đầu xe buýt có một vật đỏ nhỏ (có vẻ là xe) chưa thấy nhãn rõ.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít. Có một box xanh rất mỏng gần chân người, vật gần như bị che hết, nên lọc. Vật đỏ phía sau xe buýt nên kiểm tra trong `objects.json` xem có nhãn không.
- Cần cải thiện kịch bản: Đặt lại xe buýt cho bánh chạm mặt đường. Tránh quảng trường sáng đèn, chọn đoạn đường có mưa rõ. Thêm xe con phía trước.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã rẽ chập tối, hơi sương mờ, mặt đường tối với vạch trắng đứt, không thấy mưa hay vũng nước. Xe buýt nằm ngang, người đi bộ băng ngang trước cửa xe, thấy rõ, có bóng đổ trên đường. Không có xe nào khác, nền chỉ có tường và nhà trắng.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít, đúng lớp, nên giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa và độ ướt mặt đường. Thêm xe con và người thứ hai khuất sau xe buýt. Đổi hướng camera để nền bớt đơn điệu.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, đường ướt với phản chiếu đèn đỏ, có sương mỏng, gần với kịch bản nhất trong nhóm này dù chưa thấy hạt mưa. Xe buýt nằm ngang, người đi bộ băng ngang gần đầu xe. Có xe xanh đậu bên trái, đèn giao thông đỏ phía xa. Mật độ vẫn thấp.
- Nhận xét nhãn: Bus #1 (vis=0.99), person #3 (vis=1.00), car #12 (vis=0.94, bị cắt ở mép trái) đều khít, nên giữ. Car #7 (vis=0.16) chỉ là một dải mỏng dưới gầm xe buýt, nên lọc vì quá nhỏ và bị che nhiều.
- Cần cải thiện kịch bản: Thêm mưa rõ hơn. Cho xe con chạy phía trước xe buýt thay vì chỉ đậu. Cho một người khuất sau xe buýt để có ca che khuất thật.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc bãi đỗ xe, tường gạch trắng, cột bê tông, sàn ướt có vũng phản chiếu. Không phải đường phố ngoài trời đêm mưa như S-01, không có trời. Xe buýt nằm ngang trong hầm, người đi bộ đứng sát đầu xe buýt và gần cột, thấy rõ.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít. Có box xanh rất nhỏ (vis=0.03) ở chân người, nên lọc. Nhãn đúng nhưng bối cảnh lệch kịch bản.
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm. Chỉ chọn đoạn đường ngoài trời. Tăng đa dạng tư thế người đi bộ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối, hơi sương, đường ẩm không có hạt mưa. Xe buýt nằm ngang, người đi bộ băng ngang ngay trước xe buýt, thấy rõ. Nền là tòa nhà trắng có máy lạnh và trụ gạch, không có xe nào khác.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít, đúng lớp, nên giữ. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa, thêm xe con phía trước và xe chạy tự do. Cho người đi bộ ló ra từ sau xe buýt thay vì đi giữa đường.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu ngoại ô, đường cong, cỏ và nhà thấp, trời tối nhưng cỏ còn sáng xanh, giống chập tối hơn đêm. Mặt đường khô hoặc ướt rất nhẹ, không thấy mưa. Xe buýt nằm ngang qua ngã rẽ, người đi bộ ngay sau bánh sau xe buýt, thấy rõ. Không có xe nào khác.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít. Không thiếu nhãn. Cả hai vật đều rõ, chưa có ca khó.
- Cần cải thiện kịch bản: Giảm độ sáng cỏ và nền (hạ mặt trời, tăng mây). Tăng mưa và độ ướt. Thêm xe con phía trước và đổi bối cảnh sang đường đô thị như S-01.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đêm, đèn đường sáng, mặt đường hơi ẩm và có sương mỏng nhưng không thấy hạt mưa. Xe buýt nằm ngang, bánh sau bên phải nhấc khỏi mặt đường (lỗi vật lý). Người đi bộ băng ngang ngay trước cửa xe, thấy rõ toàn thân. Nền có tường gạch và cây thu vàng. Không có xe nào khác.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít, đúng lớp, nên giữ. Không thiếu nhãn. Đây là ca dễ.
- Cần cải thiện kịch bản: Tăng mưa và độ ướt mặt đường. Kiểm tra lại độ cao/độ nghiêng khi đặt xe buýt để bánh chạm đất. Thêm xe con phía trước và người khuất sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Chập tối, đường phố có chung cư ban công và cửa cuốn, mặt đường khô hoặc ẩm nhẹ, không thấy mưa. Xe buýt chiếm gần hết chiều ngang khung hình, đầu xe sát mép trái, bánh phải trước nhìn như lơ lửng. Người đi bộ đứng sát bánh sau, hơi che bánh xe nhưng vẫn thấy toàn thân. Không có xe khác.
- Nhận xét nhãn: Bus #1 (vis=0.98) bao sát thân xe, person #3 (vis=1.00) khít. Nhãn người bị đè lên chữ trên overlay nhưng box đúng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi camera hoặc tăng khoảng cách để xe buýt không chiếm hết khung (S-01 yêu cầu 10–12 m). Tăng mưa. Đưa người ra giữa đường hoặc cho ló ra từ sau xe. Thêm xe con.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, đường ướt có phản chiếu đèn, hơi sương, không thấy hạt mưa. Xe buýt nằm chéo, đầu xe chạm tường đá bên phải, bánh sau nhấc khỏi đường (lỗi vật lý và vị trí không hợp lý). Một vệt sáng chói trên tường. Người đi bộ đứng giữa đường, thấy rõ. Có xe nhỏ ở xa bên trái.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít. Có hai box xanh nhỏ cho xe: một ô vuông nhỏ ở xa bên trái và một dải mỏng sát gầm xe buýt. Cả hai quá nhỏ hoặc bị che nhiều, nên lọc, bạn kiểm tra vis trong `objects.json`.
- Cần cải thiện kịch bản: Loại điểm đặt xe buýt sát tường. Tăng mưa. Thêm xe con gần và rõ hơn thay vì chỉ có xe nhỏ ở xa.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, đường ẩm, có sương, không thấy hạt mưa. Xe buýt nằm ngang, người đi bộ băng ngang giữa thân xe, thấy rõ. Có xe thể thao đỏ bên phải, gần tường đá, là ảnh có xe con rõ nhất trong nhóm này. Mật độ vẫn thấp.
- Nhận xét nhãn: Bus #1 (vis=0.99), person #3 (vis=1.00) và car #14 (vis=0.97) đều khít, đúng lớp, nên giữ. Car #14 đủ lớn và rõ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa. Cho xe con đi giữa đường, không chỉ nằm ở mép. Thêm người khuất sau xe buýt để có ca che khuất.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, đường ẩm với sương, không thấy mưa. Xe buýt nằm chéo, đầu xe sát tường đá bên phải. Người đi bộ đứng sát đầu xe buýt, ở mép đường, chưa băng ngang. Nền có cây và tường gạch, không có xe nào khác.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít, nên giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt sát tường. Đặt người đi giữa lòng đường. Tăng mưa và thêm xe con.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm, đoạn phố có ghế đá, bụi cây, thùng rác bên phải. Mặt đường ẩm, có vài đốm phản chiếu, không thấy hạt mưa. Xe buýt nằm ngang. Có hai người: người chính đứng sát bánh trước xe buýt và một phụ nữ áo xanh đứng trên vỉa hè bên phải, đây là ảnh có người thứ hai rõ nhất. Người thứ hai khác hẳn kiểu dáng với người chính.
- Nhận xét nhãn: Bus #1 (vis=0.98), person #3 (vis=1.00) và person #7 (vis=1.00) đều khít, đúng lớp, nên giữ. Không thiếu nhãn. Đây là ảnh đa dạng người tốt nhất đến giờ.
- Cần cải thiện kịch bản: Tăng mưa. Tăng số người ở vỉa hè và cho người khuất sau xe buýt. Thêm xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đêm, đường ướt có vệt sáng, sương mỏng, không thấy hạt mưa. Xe buýt nằm ngang, bánh sau phải hơi nhấc khỏi đường. Người đi bộ ở sát bánh trước bên trái. Nền có tường gạch và mái nhà, không có xe nào khác.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít, đúng lớp. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa. Kiểm tra lại cách đặt xe để bánh chạm đất. Thêm xe con phía trước và người ló ra từ sau xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, đường đô thị có mũi tên rẽ, hàng rào và cây xanh, mặt đường ẩm có phản chiếu nhưng không thấy hạt mưa. Xe buýt nằm ngang, bánh có vẻ lơ lửng, không có bóng dưới gầm. Người đi bộ băng ngang trước xe, thấy rõ. Không có xe khác.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít, đúng lớp, nên giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa. Kiểm tra bóng và độ chạm đất của xe buýt. Thêm xe con và người thứ hai khuất sau xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đêm với đèn giao thông đỏ, nhà gạch đỏ hai bên, mặt đường ướt có vài vũng nhỏ, không thấy hạt mưa. Xe buýt chắn ngang ngã tư, bánh sau bên phải nhấc khỏi đường. Bên trong xe có vài chấm sáng xanh lạ ở cửa sổ. Người đi bộ băng ngang giữa xe. Không có xe nào khác dù là ngã tư, đèn đỏ mà không có xe chờ.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít, đúng lớp. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa và mật độ xe ở ngã tư (xe chờ đèn đỏ). Thêm người đi bộ khác ở vạch qua đường. Kiểm tra chấm sáng trong xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đêm, dưới cầu vượt, nền có nhà gạch và trụ bê tông ngay sau đầu xe buýt. Mặt đường ướt nhẹ, sương mỏng, không thấy hạt mưa. Xe buýt nằm ngang, bánh trước nhấc khỏi đường (lỗi vật lý). Người đi bộ đứng sát đầu xe, ở khoảng trống giữa xe và trụ. Không có xe khác.
- Nhận xét nhãn: Bus #1 (vis~0.99) và person #3 (vis=1.00) khít, đúng lớp. Chữ vis của xe buýt trên overlay bị che bởi cầu nên cần đối chiếu `objects.json`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tránh điểm đặt xe gần cầu vượt và trụ. Tăng mưa. Thêm xe con và người ở các hướng khác.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư đêm, đèn giao thông đỏ phía xa, mặt đường ẩm có vệt sáng, không thấy hạt mưa. Xe buýt nằm ngang, bánh sau phải nhấc khỏi mặt đường (lỗi vật lý). Người đi bộ đứng sát bánh trước, thấy rõ. Có xe con xanh đậm bên trái bị xe buýt che một phần đuôi, đây là ca che khuất xe thật hiếm trong lô.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít. Car #4 (vis=0.58) bị che nhưng còn đủ lớn, nên giữ làm ca che khuất. Car #2 (vis=0.00) chỉ là một chấm nhỏ sát chân người, nên lọc.
- Cần cải thiện kịch bản: Tăng mưa. Kiểm tra độ chạm đất của bánh xe buýt. Giữ kiểu bố trí xe con bị xe buýt che nhưng thêm nhiều ca như vậy cho cả người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm, tường gạch trắng, đèn huỳnh quang, một khối trụ bê tông lớn bên trái. Không có trời, không có mưa, khác hẳn S-01 (đường phố ngoài trời). Xe buýt đâm sát trụ, bánh sau trái gần như chìm vào trụ. Người đi bộ đứng sát đầu xe, thấy rõ.
- Nhận xét nhãn: Bus #1 (vis=0.86) giảm do trụ che, box vẫn sát, nên giữ làm ca che khuất. Person #3 (vis=1.00) khít. Không thiếu nhãn. Nhãn đúng nhưng bối cảnh không dùng được cho đêm mưa.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm và bãi đỗ. Chọn đường ngoài trời. Thêm kiểm tra va chạm để xe buýt không xuyên vào trụ.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới cầu vượt sắt, có ghế đá, bụi cây và cửa kính cửa hàng. Trời tối nhưng mặt đường khá sáng và sạch, vài vệt phản chiếu, không thấy hạt mưa. Xe buýt nằm ngang, bánh sau phải gần như lơ lửng. Người đi bộ băng ngang giữa lòng đường, thấy rõ. Không có xe khác.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít, đúng lớp, nên giữ. Không thiếu nhãn. Ca dễ.
- Cần cải thiện kịch bản: Tăng mưa và độ ướt. Hạ độ sáng mặt đường. Thêm xe con và người ở ghế đá hoặc vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ xe ngầm, nhiều cột bê tông. Xe buýt bị một cột to cắt ngang, thân xe xuyên qua cột (lỗi vật lý nặng). Người đi bộ đứng trước cột, rất tối, gần như chìm vào bóng. Không có trời, không có mưa. Hoàn toàn lệch S-01.
- Nhận xét nhãn: Bus #1 (vis=0.66) có box bao cả phần trước và sau cột, mask bị tách làm hai đoạn. Cần cân nhắc lọc vì hình dạng không thật. Person #3 (vis=1.00) có box đúng nhưng người rất tối nên khó học, có thể giữ làm ca ánh sáng yếu.
- Cần cải thiện kịch bản: Loại bỏ điểm spawn trong bãi đỗ. Thêm bước loại ảnh khi xe buýt giao cắt công trình. Chỉ giữ ca thiếu sáng ở ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh tối và mù nhất lô, vạch qua đường trắng, mặt đường ướt có vệt phản chiếu đỏ. Trời xám dày, độ nhìn xa thấp, gần với mưa và sương nhất, nhưng vẫn không thấy hạt mưa. Xe buýt nằm ngang, bánh sau trái hơi lơ lửng. Người đi bộ đứng ngay trên vạch qua đường, đúng ngữ cảnh. Có xe đỏ mờ phía sau xe buýt.
- Nhận xét nhãn: Bus #1 (vis=0.99) và person #3 (vis=1.00) khít. Car #6 (vis=0.46) nằm bên phải đầu xe buýt, đủ lớn, nên giữ. Car #2 (vis=0.00) chỉ là chấm nhỏ ở bánh xe buýt, nên lọc.
- Cần cải thiện kịch bản: Đây là mẫu gần S-01 nhất, nên dùng làm chuẩn ánh sáng cho cả lô. Thêm hạt mưa thật. Thêm người đi bộ chồng lên vạch qua đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt sắt, mặt đường bóng loáng với phản chiếu, nhưng không thấy hạt mưa. Xe buýt nằm ngang, hai bánh bên phải nhấc khỏi đường. Người đi bộ băng ngang trước xe. Có một xe rất nhỏ ở xa bên trái, gần như chỉ là chấm.
- Nhận xét nhãn: Bus #1 (vis~0.99) và person #3 (vis=1.00) khít. Car #4 (vis=1.00) chỉ cỡ vài chục pixel, dưới ngưỡng khoảng 20×20 nên nên lọc. Chữ vis của xe buýt bị cầu che, cần đối chiếu `objects.json`.
- Cần cải thiện kịch bản: Tăng mưa. Kiểm tra bánh xe buýt. Đặt thêm xe con ở khoảng cách 15–30 m để nhãn xe đủ lớn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, một bức tường lớn che gần nửa trái khung hình, bên phải là tường đá. Xe buýt đâm sát tường trái, bánh sau phải nhấc khỏi đường. Người đi bộ đứng sát đầu xe, nằm trong bóng tối, khó thấy bằng mắt thường. Mặt đường ướt có phản chiếu nhẹ. Không có mưa.
- Nhận xét nhãn: Bus #1 (vis=0.80) bị tường che một phần, box vẫn sát, nên giữ làm ca che khuất. Person #3 (vis=1.00) nằm trong vùng tối, mask nhìn thấy được nhưng ảnh gốc gần như không phân biệt được, có thể giữ làm ca khó hoặc lọc nếu muốn dữ liệu sạch.
- Cần cải thiện kịch bản: Tránh đặt camera sát tường chắn. Tăng độ sáng tối thiểu hoặc thêm đèn xe. Tăng mưa.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường đô thị đêm, tòa nhà cao tầng bên phải, mặt đường ẩm, không thấy hạt mưa. Xe buýt nằm ngang, bánh trước phải hơi lơ lửng. Người chính đứng sát đầu xe. Có người thứ hai (áo caro) đứng xa trên vỉa hè bên phải, đây là ảnh có người thứ hai ở xa hiếm trong lô.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít. Person thứ hai ở xa có box nhỏ nhưng vẫn đủ lớn để giữ. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa. Tăng số người đi bộ ở nhiều khoảng cách khác nhau. Thêm xe con.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư đêm, cột đèn giao thông, cột đèn đường, cây lớn bên trái. Mặt đường ướt nhẹ, không thấy hạt mưa. Xe buýt nằm ngang, cột đèn che một phần đầu xe, bánh sau phải hơi lơ lửng. Người đi bộ băng ngang trước xe. Không có xe nào khác dù đây là ngã tư.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít, đúng lớp. Cột đèn che một phần xe buýt nhưng box vẫn sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa và mật độ xe ở ngã tư. Thêm người đi bộ khác ở vạch qua đường. Thêm xe con chờ đèn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, đường ẩm có sương, xe buýt nằm chéo, đầu xe sát tường đá bên phải với một vệt sáng chói. Người đi bộ đứng sát đầu xe. Có một vật xanh rất mỏng sát gầm xe buýt bên trái. Không thấy hạt mưa, không có xe khác rõ ràng.
- Nhận xét nhãn: Bus #1 (vis=0.98) và person #3 (vis=1.00) khít. Box xanh mỏng dưới gầm xe buýt là một xe gần như bị che hết, nên lọc.
- Cần cải thiện kịch bản: Tránh đặt xe buýt sát tường. Tăng mưa. Thêm xe con ở xa nhưng đủ lớn để nhãn dùng được.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Không có mưa thật: cả 30 ảnh chỉ có mặt đường ẩm và sương nhẹ, không thấy hạt mưa hay vũng nước rõ, nên chưa đạt "mưa 42" của S-01.
  2. Xe buýt đặt không hợp lý: nhiều ảnh bánh nhấc khỏi mặt đường, đâm sát tường, cây, cột hoặc xuyên qua trụ (ảnh 02, 05, 13, 22, 24, 27). Một số ảnh nằm hẳn trong hầm hoặc bãi đỗ (08, 22, 24).
  3. Đa dạng thấp: gần như luôn một người đi bộ cùng kiểu, cùng dáng đi, xe buýt luôn nằm ngang giống nhau. Mật độ xe và người rất thấp so với "tối đa 40 xe, 20 người".
- Tình huống còn thiếu: người đi bộ khuất hẳn sau xe buýt rồi ló ra (hầu hết visibility của person đều 1.00), nhiều người đi bộ cùng lúc, xe chạy phía trước, xe con ở khoảng cách trung bình để có box đủ lớn, mưa nặng với phản chiếu và kính chắn gió có hạt nước, ca ngược sáng từ đèn xe ngược chiều.
- Đề xuất kịch bản cho lần chạy sau:
  - Mưa: tăng lên khoảng 60–80, bật mặt đường ướt, giữ sương 12–20.
  - Mặt trời: khoảng −8° đến −12°, lấy ảnh 25 làm mốc ánh sáng.
  - Điểm đặt xe buýt: chỉ chọn đường ngoài trời, cách tường, cây, cột tối thiểu vài mét, kiểm tra bánh chạm đất, loại ảnh khi xe giao cắt công trình.
  - Người đi bộ: đa dạng mẫu và dáng đi, thêm ca ló ra từ sau xe buýt để có visibility 0.2–0.7, thêm 2–4 người ở vỉa hè và vạch qua đường.
  - Xe: thêm xe con phía trước và xe chạy tự do cách camera 10–30 m, đảm bảo nhiều ca xe che nhau.
  - Camera: giữ khoảng cách 10–12 m thật sự (một số ảnh xe buýt chiếm gần hết khung), đổi hướng nhìn để nền không lặp.
  - Lọc nhãn: bỏ box nhỏ hơn khoảng 20×20 px hoặc visibility dưới khoảng 0.1 (ví dụ car vis=0.00, 0.03, 0.16 ở ảnh 07, 08, 21, 25).