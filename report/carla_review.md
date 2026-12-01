# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đèn đường đủ sáng, nền là chung cư đỏ bên trái và nhà trắng bên phải. Xe buýt chắn ngang hai làn, người chính đi sang trái, cách camera khoảng 7 m. Mặt đường chỉ có vệt ẩm, không thấy hạt mưa. Đúng S-01 về xe buýt và người băng qua, thiếu mưa; 16 đối tượng trong nhãn nhưng chỉ 2 cái nhìn thấy.
- Nhận xét nhãn: Bus #1 (vis 0.99) sát, nhưng gương phải kéo box rộng thêm khoảng 32 px so với thân. Person #3 cao 128 px, vis 1.00, box sát từ đầu tới giày; giữ cả hai. 14 đối tượng `bbox=null` phải lọc.
- Cần cải thiện kịch bản: Tăng mưa 42 → 80 và thêm độ ướt mặt đường. Đặt thêm 2–3 xe con ở làn trái đang trống.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường sát tường đá, đèn cao áp phía sau xe buýt. Xe buýt leo lên dải phân cách bên trái và thân cây xuyên vào xe: thấy thân cây trong cửa kính, gốc cây lòi ra cạnh bánh sau. Người chính mặc đồ nâu, đứng trước bánh trước tối màu nên khó tách.
- Nhận xét nhãn: Mask bus đã khoét tán lá che nóc (vis 0.94), đúng phần nhìn thấy. Phần thân cây nằm sau kính vẫn tô là bus. Person #3 vis 1.00, box sát. 41 đối tượng nhưng 39 không có pixel nào.
- Cần cải thiện kịch bản: Kiểm tra va chạm trước khi đặt xe buýt (tránh cây, dải phân cách), dời xe sang phải khoảng 2 m. Ảnh này nên loại hoặc sinh lại.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, hai hàng đèn đường, đèn giao thông đỏ phía sau. Xe buýt gọn trong khung, người chính đứng ngay vạch vàng đôi, khoảng 7,4 m. Giao lộ trống, không có xe hay người khác; có vài vệt dọc rất mờ, gần như không nhận ra là mưa. Người chính nhòe và nhạt như bán trong suốt, trông không thật.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00 (40×120 px), mask sát dù người bị nhòe (visibility không phản ánh việc này). Đèn giao thông, cột đèn không thuộc lớp nên không thiếu nhãn. Giữ cả hai.
- Cần cải thiện kịch bản: Dồn spawn xe về quanh camera (bán kính 50 m) để ngã tư có xe chờ đèn; cho thêm 3–5 người đi bộ ở vỉa hè.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn ảnh trước. Thân cây che phần đuôi xe buýt, có một xe con đỏ bật đèn ở bên phải. Người chính đứng trên dải phân cách, trước mảng sơn đen có chữ CARLA nên gần như lẫn vào xe. Là một trong số ít ảnh có ba lớp cùng lúc.
- Nhận xét nhãn: Bus vis 0.93, box bắt đầu đúng mép thân cây. Car #16 (129×39 px, vis 1.00) sát dù xe tối. Person #3 vis 1.00 nhưng tương phản thấp (độ sáng khoảng 25 so với nền 45): giữ làm ca khó.
- Cần cải thiện kịch bản: Đổi áo người đi bộ sang nhiều màu (sáng, áo mưa). Xoay xe buýt để bánh sau không nằm trên dải phân cách.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần (mép gần khoảng 6,7 m), chiếm khoảng 1/3 ảnh và nghiêng theo phối cảnh. Phố lát gạch đỏ, chậu hoa bên phải, bánh trước leo lề và lún, đáy bánh cắt phẳng. Có một vật màu đỏ giống xe hoặc ki-ốt ló ra sau mũi xe, quanh x=715.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00 sát. Car #4 chỉ 77×5 px, vis 0.012, là vệt gầm xe lọt qua dưới xe buýt: phải lọc. Vật đỏ sau mũi xe không có nhãn, không đủ rõ để kết luận, cần soát lại vì nếu là xe thì thiếu nhãn.
- Cần cải thiện kịch bản: Đẩy xe buýt ra xa thêm 2–3 m và giảm góc xoay để không cưỡi lề. Lọc tự động vật có visibility < 0.2.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua, vạch đứt cong, nhà mái đỏ bên phải, nền sau tối. Người chính cách khoảng 6,4 m và có bóng đổ rõ, trông thật hơn các ảnh khác. Mặt đường gần như khô.
- Nhận xét nhãn: Bus vis 0.98, gương kéo box thêm khoảng 38 px. Person 44×138 px sát. Không thấy vật nào thiếu nhãn; 10 đối tượng còn lại bị khuất hoàn toàn.
- Cần cải thiện kịch bản: Giữ vị trí này, tăng mưa lên 70–80 để thấy phản chiếu. Thêm một xe ngược chiều ở làn cua bên trái.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đèn hậu xe khuất sau xe buýt phản chiếu đỏ trên đường, là dấu hiệu mặt đường ướt rõ. Bên trái có xe con xanh đậm, bên phải chung cư đỏ. Bánh sau xe buýt sát mép lề.
- Nhận xét nhãn: Car #12 bị cắt ở mép trái, vis 0.94, nên giữ và đánh dấu truncated. Car #7 (82×18 px, vis 0.18) chỉ thấy gầm và đèn dưới bụng xe buýt: lọc hoặc đặt ignore. Bus và person sát.
- Cần cải thiện kịch bản: Dời xe phía trước lệch khỏi trục xe buýt để thấy ít nhất 40% thân xe, thay vì chỉ lộ gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm có cột bê tông, tường gạch trắng bị cháy sáng bên phải và phần đường tối. Mặt đường ướt, phản chiếu rõ dù đang ở dưới mái che, không hợp lý với mưa. Người chính đứng trước bánh sau, lẫn vào sơn đen.
- Nhận xét nhãn: Car #2 (38×9 px, vis 0.03) không thể nhận ra bằng mắt: lọc. Bus vis 0.99. Person 49×138 px, vis 1.00, sát: giữ.
- Cần cải thiện kịch bản: Hạ phơi sáng hoặc tắt bớt đèn hầm. Nếu giữ cảnh hầm thì giảm vũng nước và đưa vào nhóm riêng, không gắn nhãn 'mưa'.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường cua cạnh nhà trắng có cục nóng điều hòa, mép phải có trụ gạch. Xe buýt xoay chéo, nhìn rõ qua kính ra dãy nhà. Người chính ở giữa, khoảng 6,6 m. Đường chỉ ẩm, không có mưa và không có xe khác.
- Nhận xét nhãn: Bus vis 0.99, mask tô cả phần kính nhìn xuyên ra nhà phía sau: chấp nhận được nhưng phải thống nhất quy ước. Person 43×133 px sát. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Thêm 2 xe đỗ sát lề phải và một xe đi tới. Đổi hướng xe buýt (đầu xe quay trái) để đỡ lặp.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu nhà gỗ, cỏ và cây tối, lề cong bên trái; bánh trước xe buýt lún vào lề cỏ (đáy bánh phẳng). Không có đèn đường gần nên người chính tối, đầu trùng chữ CARLA. Mưa không thấy, đường có vệt ẩm nhẹ.
- Nhận xét nhãn: Bus vis 0.98, person 45×129 px, vis 1.00: mask sát kể cả vùng tối quanh đầu. Chỉ 5 đối tượng trong cảnh, 3 cái khuất hẳn.
- Cần cải thiện kịch bản: Tăng số người đi bộ quanh khu nhà từ 0 lên 4–6. Thêm đèn đường hoặc bật đèn pha xe chủ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, tường gạch đỏ và cây lá vàng bên phải. Cảnh thưa nhất lô: cả cảnh có 3 đối tượng. Người chính đi sang trái, khoảng 7,7 m. Đường hơi bóng, lặp các mảng vuông.
- Nhận xét nhãn: Bus vis 0.99, person vis 1.00 (38×115 px), là box người thuộc loại nhỏ nhất lô nhưng vẫn rõ, giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Mật độ thực tế quá xa 40 xe/20 người: ép spawn tối thiểu 6 xe và 5 người trong tầm camera, không chỉ tính trên toàn bản đồ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố chung cư màu be, xe buýt gần (khoảng 7,2 m), nghiêng phối cảnh mạnh. Người chính đứng đè lên bánh sau, đầu lẫn vào mảng sơn đen. Có bóng sáng trên đường nhưng không có hạt mưa.
- Nhận xét nhãn: Bus vis 0.98, person 52×146 px, mask tách đúng người khỏi bánh. 36 đối tượng nhưng 34 khuất hẳn, cho thấy số đối tượng trong cảnh không đồng nghĩa mật độ thấy được trong ảnh.
- Cần cải thiện kịch bản: Dời người chính ra trước khoảng trống thân xe ở một số frame. Thêm người đứng ở lối vào nhà bên phải.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường ba vạch cạnh tường đá, đèn pha để lại đốm trắng cháy trên tường. Đầu xe con ló ra sau đuôi xe buýt bên trái. Sương mù thấy rõ hơn phần lớn lô. Người tối, khoảng 7,2 m.
- Nhận xét nhãn: Car #17 (23×29 px, vis 0.27) nhận ra được đèn pha, giữ nhưng đánh dấu che nhiều. Car #2 (80×6 px, vis 0.03) chỉ là vệt bánh dưới gầm: lọc. Bus, person sát.
- Cần cải thiện kịch bản: Giảm cường độ đèn pha hoặc đổi hướng để hết đốm cháy. Dịch xe con #17 ra thêm 1 m để có ca che một nửa.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cùng khu tường đá có đèn hắt với ảnh 04 nhưng góc khác. Xe con đỏ bên phải bật đèn, bóng tách khỏi đế giày nên người trông hơi lơ lửng. Người chính đi sang trái, khoảng 6,3 m, mép đường trái ướt.
- Nhận xét nhãn: Car #14 (181×59 px, vis 0.97) bị cắt ở mép phải, box sát, nên đánh dấu truncated. Bus vis 0.99, person vis 1.00. Đủ ba lớp, nên giữ làm ảnh tốt.
- Cần cải thiện kịch bản: Nền lặp với ảnh 04: khi chia tập phải để hai ảnh cùng một phía (train hoặc val). Đổi màu xe con.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, dải phân cách bên trái. Bánh sau lún xuống mặt dải phân cách (đáy bánh bị cắt phẳng), chân cột đèn nằm sát sau bánh. Người ở gần đầu xe, quần lẫn với bánh trước.
- Nhận xét nhãn: Bus vis 0.98, mask cột đèn nhìn qua kính vẫn tính là bus. Person 38×122 px, vis 1.00, sát. 43 đối tượng, 41 khuất hẳn: nhiều nhất lô mà ảnh vẫn vắng.
- Cần cải thiện kịch bản: Dời xe buýt sang phải khoảng 2 m và hạ theo cao độ mặt đường. Chỉ tính mật độ trong khung hình.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Một trong hai ảnh có người thứ hai: phụ nữ áo xanh đứng trên vỉa hè bên phải, cạnh ghế và thùng rác. Áo sáng nên dễ nhận hơn người chính. Bánh trước xe buýt đã ở sát vỉa hè, qua kính thấy dầm cầu vàng phía sau.
- Nhận xét nhãn: Person #7 cao 187 px, vis 1.00; box chạm box gương xe buýt, hai mask vẫn tách. Person #3 vis 1.00. Cả ba nhãn sát, giữ.
- Cần cải thiện kịch bản: Dùng ảnh này làm mẫu để tăng người ở vỉa hè. Cho người thứ hai đi ra từ sau xe buýt thay vì đứng yên.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Khu cầu cạn và tường gạch, nền tối, đường trái ướt có phản chiếu. Xe buýt nghiêng, người chính đi sang trái ngay trước bánh sau, khoảng 6 m. Chỉ 3 đối tượng.
- Nhận xét nhãn: Bus vis 0.98, person 53×148 px, vis 1.00, mask sát. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Giữ mặt đường ướt này làm chuẩn cho lô. Thêm xe ở làn trái và một người khuất một phần sau đuôi xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Người chính cao 163 px, gần nhất lô (khoảng 5,4 m), đứng trước thân xe buýt trắng nên tương phản tốt. Cây xanh và hàng rào gỗ, ánh sáng đẹp. Bánh sau đã lên vỉa hè trái.
- Nhận xét nhãn: Bus vis 0.99, gương kéo box thêm khoảng 45 px, lớn nhất lô. Person 52×163 px sát cả ngón tay. Giữ cả hai.
- Cần cải thiện kịch bản: Thêm mưa thấy được và bóng xe trên mặt đường. Làm một bản cùng vị trí nhưng người quay ngược, đổi trang phục.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ có nhiều đèn đỏ, dãy nhà gạch có đèn vàng ấm, là nền đa dạng nhất lô. Đường khá khô, xe buýt đậu chắn giữa ngã tư. Người chính quay nghiêng nên box hẹp (27 px).
- Nhận xét nhãn: Person 27×126 px, vis 1.00, rất hẹp vì hai chân chụm: sát, giữ. Bus vis 0.99. Đèn xanh nhìn qua kính nằm trong mask bus, nhưng đèn không thuộc lớp.
- Cần cải thiện kịch bản: Đổi thành xe buýt rẽ qua ngã tư, có xe chờ sau vạch dừng. Thêm mưa để đèn đỏ phản chiếu.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới dầm cầu thép sáng vàng, mũi xe buýt sát trụ bê tông bên phải, tường ốp gạch đỏ. Người chính đi sang trái, gần bánh trước. Mặt đường bóng nhẹ, không thấy mưa; ở dưới cầu nên hợp lý.
- Nhận xét nhãn: Bus vis 0.99, box đến hết gương phải đè lên trụ. Person 41×128 px, vis 1.00. Mask sát, giữ. Kính cho thấy dầm cầu và được tô là bus.
- Cần cải thiện kịch bản: Dời xe buýt lùi 1–2 m để không chạm trụ. Tách cảnh dưới cầu thành nhóm riêng, không gán 'mưa'.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con xanh bật đèn pha ló nửa thân sau đuôi xe buýt, có ánh đèn đổ trên đường. Người chính ở mép trái, khoảng 5,7 m. Nền cầu vàng và nhà trắng. Là ca che khuất giữa xe và xe đáng giữ.
- Nhận xét nhãn: Car #4 (129×77 px, vis 0.58) box đúng phần nhìn thấy, giữ. Car #2 chỉ 6×2 px, 9 pixel, vis 0.001: phải lọc, nhãn đè lên vùng bánh xe. Person vis 1.00.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc vis ≥ 0.2 và box ≥ 20×20 px. Cho xe con lộ dần qua 3–4 frame liên tiếp.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột bê tông nghiêng che phần đuôi xe buýt, mép trái rất tối, chỉ vài vũng nước nhỏ bên trái. Người chính rõ, khoảng 6,5 m. Không có mưa, không có xe khác nhìn thấy.
- Nhận xét nhãn: Bus vis 0.86, box và mask dừng ở mép cột, đúng phần nhìn thấy. Person 44×137 px, vis 1.00. Giữ, bật occluded cho bus.
- Cần cải thiện kịch bản: Cảnh hầm không dùng để dạy mưa. Thêm người bị cột che một nửa, vì hiện cột chỉ che xe.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất lô (trung bình 114), sáng gần như trong nhà, không còn cảm giác 'đêm mưa'. Bánh trước xe buýt đã lên vỉa hè và đáy bánh cắt phẳng. Có phản chiếu người trên mặt đường bóng.
- Nhận xét nhãn: Bus vis 0.98, person 49×153 px, vis 1.00: sát, giữ. Vật đen ở mép phải (x>925) là bệ hoặc trụ bị cắt, không rõ, không cần nhãn.
- Cần cải thiện kịch bản: Giảm đèn cảnh, hạ mặt trời thêm (−8 → −12). Đặt lại xe buýt trong làn, tránh lún vào vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm tối, cột bê tông chắn giữa xe buýt làm đôi. Người chính đứng trước cột nhưng gần như đen trên nền đen, mắt thường khó thấy; hơn nửa ảnh có độ sáng dưới 30. Không thấy mưa.
- Nhận xét nhãn: Nhãn person #3 vis 1.00 (53×150 px) đúng hình học nhưng độ sáng người khoảng 5 so với nền 12: visibility không đo tương phản. Giữ làm ca cực tối hoặc đặt ignore. Bus vis 0.66, box bao cả phần cột che ở giữa.
- Cần cải thiện kịch bản: Thêm tiêu chí tương phản bên cạnh visibility. Bật đèn pha xe chủ hoặc tăng độ phơi sáng thêm khoảng 1 EV.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vòng xoay có vạch sang đường, trời tối thật (trung bình 40), là ảnh gần 'đêm' nhất. Người chính ở ngay sau vạch qua đường, trước cabin. Xe con đỏ ló ra sau mũi xe buýt.
- Nhận xét nhãn: Car #6 (57×36 px, vis 0.46) thấy được, giữ. Car #2 chỉ 3×3 px, 7 pixel: lọc. Person 33×117 px, vis 1.00, nhưng tối (độ sáng khoảng 10): giữ làm ca khó.
- Cần cải thiện kịch bản: Nhân bản bối cảnh này: vạch qua đường + đêm là đúng ý S-01. Tăng mưa và cho người đi trên vạch.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu thép vàng, đường dài phía trái nhưng vắng. Người chính ngay vạch trắng, khoảng 6 m. Khu trái xa có một chấm xe không thể nhận ra. Đường bóng phản chiếu đèn dù ở dưới cầu.
- Nhận xét nhãn: Car #4 chỉ 9×4 px (27 pixel), vis 1.00: visibility cao nhưng quá nhỏ, dưới 20×20, nên lọc theo kích thước chứ không theo visibility. Bus, person sát.
- Cần cải thiện kịch bản: Thêm 4–5 xe ở 20–40 m trên nền cầu để có xe cỡ vừa. Lọc theo diện tích trước khi xuất.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô (trung bình 31, hai phần ba ảnh dưới 30). Tường bên trái che đuôi xe buýt, người chính tối đứng sát mép xe. Có vệt sáng trên vạch vàng ướt.
- Nhận xét nhãn: Bus vis 0.80, box bắt đầu đúng mép tường, bật occluded. Person 29×131 px, vis 1.00 nhưng độ sáng khoảng 7 so với nền 23: hình học đúng, gần như không thấy, giữ riêng làm ca khó.
- Cần cải thiện kịch bản: Nâng sáng bằng đèn pha xe chủ hoặc thêm đèn đường. Tránh đặt người vào vùng tối hoàn toàn nếu không có ánh sáng tới.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ảnh thứ hai có người phụ: nam áo kẻ đứng trên vỉa hè phải, quay lưng. Người chính ở ngay mũi xe, che một phần đèn trước, đang đi ra khỏi vùng xe buýt. Phố chung cư như ảnh 12.
- Nhận xét nhãn: Person #29 (40×92 px, vis 1.00) ở sát mép, nhãn đúng và giữ. Person #3 đè lên bus nhưng mask tách rõ. 38 đối tượng, 35 khuất hẳn.
- Cần cải thiện kịch bản: Cho người phụ bước ra từ sau xe buýt. Nền trùng ảnh 12, nên đổi đường hoặc gộp cùng một tập khi chia.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn vàng và đỏ, cột đèn trắng sát mũi xe buýt, dải đường rộng. Người chính trước bánh sau, đầu che vào chữ CARLA. Đường hơi ẩm, ít phản chiếu. Người nhòe, nhạt màu, lẫn với bánh xe phía sau.
- Nhận xét nhãn: Bus vis 0.98, gương bên phải chạm cột đèn, box vẫn đúng. Person 40×131 px, vis 1.00. Không thiếu nhãn rõ ràng.
- Cần cải thiện kịch bản: Thêm xe dừng chờ đèn phía sau, vì ngã tư đang trống. Tăng mưa và độ ướt mặt đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá phải có đốm đèn pha cháy trắng, mặt đường chỉ ẩm nhẹ. Đèn hậu đỏ hắt xuống đường sau đuôi xe buýt. Người chính khoảng 7,6 m, tối hơn nền.
- Nhận xét nhãn: Car #2 (81×11 px, vis 0.09) chỉ lộ phần gầm dưới xe buýt: lọc theo visibility. Bus vis 0.98, person 38×117 px sát.
- Cần cải thiện kịch bản: Giảm đốm đèn pha trên tường. Dịch xe phía trước lộ ra ít nhất 40% để ca này có ích.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không có ca che khuất người.** Person #3 có visibility ≥ 0.999 ở cả 30 ảnh; người luôn đi giữa camera và sườn xe buýt, không có ca nào bước ra từ sau xe. 23/30 ảnh có thêm `person` trong nhãn nhưng `bbox=null` (bị che hoàn toàn), nên không có mức che trung gian nào. Chỉ 2/30 ảnh (16, 28) có người thứ hai, và người chính luôn cùng một mẫu áo nâu. Người khuất sau xe buýt có trong cảnh theo S-01 nhưng khuất hẳn nên không dùng để huấn luyện được.
  2. **Mật độ và thời tiết không như yêu cầu trong khung hình.** Yêu cầu tối đa 40 xe, 20 người; `objects.json` có ảnh tới 41–43 đối tượng nhưng mỗi ảnh chỉ 2–4 đối tượng có pixel nhìn thấy, 20/30 ảnh không có box xe con, và chỉ 6/30 ảnh (04, 07, 13, 14, 21, 25) có xe con nhận ra được bằng mắt. Mưa 42 hầu như không hiện thành hạt, chủ yếu là vệt ẩm; cảnh hầm/dưới cầu không thể mưa, còn sáng tối lệch nhau lớn (trung bình 31 đến 114).
  3. **Xe buýt đặt chưa hợp lý.** Xe buýt nằm ngang là đúng S-01, nhưng lặp y hệt ở cả 30 ảnh (cùng mẫu xe, đầu luôn quay phải); một số xe cưỡi hoặc lún vào dải phân cách/lề (02, 04, 05, 10, 15, 18, 23), xuyên cây (02) hoặc sát trụ (20). Ước lượng từ camera (cao 1,6 m, FOV 90°) cho xe buýt cao khoảng 4–4,5 m, trong khi Rosa thật khoảng 2,7 m; người cao 1,7 m chỉ tới nửa xe nên tỷ lệ trông sai.
- Nhận xét nhãn cho cả lô: mask và box khớp nhau 100% khi đối chiếu `instance/` với `objects.json`; nên lọc xe con chỉ lộ vệt gầm (visibility < 0.2 hoặc box nhỏ hơn 20×20 px; ví dụ 05, 07, 08, 13, 21, 25, 26, 30) và gắn `truncated` cho xe bị cắt mép. Visibility chỉ đo che khuất, không đo độ tương phản: ảnh 24 và 27 có person vis 1.00 nhưng gần như không thấy.
- Tình huống còn thiếu: người (nhất là trẻ em) khuất một phần rồi bước ra từ sau xe buýt; nhiều người cùng băng; xe máy/xe đạp (chỉ là ngữ cảnh, không gán nhãn); xe buýt đỗ sát lề theo hướng làn; mưa to thấy hạt, sương mù, ngược sáng; phố Việt Nam.
- Đề xuất kịch bản cho lần chạy sau: mưa 75–90, độ ướt 80, vũng nước 60, sương 25–35, mặt trời −12° (bỏ cảnh hầm); spawn theo bán kính 50 m quanh camera với tối thiểu 6 xe và 6 người trong khung; xe buýt đỗ song song làn, cách 12–20 m, ngẫu nhiên góc ±25° và kiểm tra va chạm; ít nhất 8 mẫu người khác nhau (trong đó trẻ em), vị trí xuất phát phía sau xe buýt để có 3 mức che 25/50/75%; chọn 10 bối cảnh không trùng và tách train/val theo bối cảnh; thay ngưỡng xuất nhãn: giữ khi visibility ≥ 0.2 và box ≥ 20×20 px, phần còn lại đánh dấu ignore.
