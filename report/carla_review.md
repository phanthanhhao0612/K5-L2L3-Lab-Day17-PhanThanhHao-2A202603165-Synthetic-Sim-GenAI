# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối đúng kịch bản nhưng không thấy mưa rơi hay sương, mặt đường chỉ hơi ướt bóng. Xe buýt nằm chắn ngang vạch vàng đôi, không có tài xế; người đi bộ đứng ngay trước thân xe nên không bị che gì. Đường vắng tanh, không có xe hay người nào khác.
- Nhận xét nhãn: Chỉ có `bus #1` (vis=0.99) và `person #3` (vis=1.00), box và mask đều ôm sát (kể cả gương xe buýt), không sót nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt đỗ dọc sát lề phải thay vì chắn ngang đường, cho người đi bộ bước ra từ phía sau đầu/đuôi xe để có che khuất; tăng mưa lên 60–70.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt bị đâm xuyên qua thân cây trên dải phân cách bên trái, mũi xe thì áp sát tường bê tông bên phải nên trông rất giả. Người đi bộ đi ngay trước bánh trước xe buýt, lộ hoàn toàn; đường vắng và không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (vis=0.94) tách mask theo cành lá khá chuẩn, `person #3` (vis=1.00) sát người. Nhãn đúng nhưng ảnh bị lỗi xuyên cây nên cần loại khỏi tập train.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm khi spawn xe buýt và tránh đặt xe ở đoạn đường hẹp có tường chắn sát lề.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông nhưng trống trơn, không có xe cộ xung quanh như yêu cầu S-01. Xe buýt vẫn chắn ngang vạch vàng đôi, người đi bộ (đúng mẫu cũ) đi trước thân xe, không bị che; chưa thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) đều khít, không bị lệch hay sót vật thể nào.
- Cần cải thiện kịch bản: Spawn thêm xe dừng chờ đèn đỏ ở gần ngã tư (trong bán kính 15–40 m quanh camera) và đổi thêm mẫu người đi bộ khác.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Lặp lại đoạn đường tường bê tông giống ảnh 02. Đuôi xe buýt trèo lên dải phân cách và bị thân cây che một góc; người đi bộ đứng ngay trên mép dải phân cách. Có thêm một ô tô (`car #16`) bật đèn rẽ bên phải nên cảnh đỡ trống hơn, nhưng vẫn thiếu mưa.
- Nhận xét nhãn: 3 nhãn `bus #1` (vis=0.93), `person #3` (vis=1.00) và `car #16` (vis=1.00) đều gọn và sát vật thể.
- Cần cải thiện kịch bản: Giữ mật độ xe gần camera như `car #16`, nhưng chỉnh lại vị trí spawn để xe buýt không trèo lên dải phân cách.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đoạn quảng trường có bồn hoa bên phải. Xe buýt đặt quá gần camera (chiếm gần hết chiều ngang ảnh) và bánh trước bên phải bị chèn lên mép vỉa hè. Người đi bộ đi ngay trước xe, không bị che; không thấy tia mưa.
- Nhận xét nhãn: `bus #1` và `person #3` chuẩn, nhưng dưới gầm xe buýt có `car #4` chỉ rộng 77×5 px (vis=0.01) gần như không nhìn thấy gì — nhãn nhiễu nặng, cần lọc bỏ.
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt 10–15 m đúng S-01, không để xe đè vỉa hè, và lọc bỏ mọi nhãn có vis < 0.15 hoặc cao < 15 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường khu dân cư có hàng rào bên phải. Xe buýt lại nằm ngang đường, mũi xe chồm lên vỉa hè sát hàng rào; người đi bộ vẫn là nhân vật cũ đi ngay trước thân xe. Đường vắng và chỉ hơi ẩm, không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) bám sát, không sót hay dư nhãn.
- Cần cải thiện kịch bản: Xoay xe buýt theo đúng hướng làn đường (lệch tối đa ±15°) thay vì đặt ngang 90°, đổi thêm dáng và quần áo người đi bộ.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có thêm một ô tô (`car #12`) chạy ở làn trái nên tự nhiên hơn, nhưng xe buýt vẫn nằm ngang chắn đường sát dải phân cách, người đi bộ lộ 100% trước thân xe và vẫn không thấy hạt mưa.
- Nhận xét nhãn: `bus #1`, `person #3` và `car #12` (vis=0.94) gán tốt. Riêng `car #7` dưới gầm xe buýt chỉ ló một vệt 82×18 px (vis=0.18), khó nhận ra là xe nên lọc bỏ hoặc đánh dấu bỏ qua.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc nhãn bị che dưới gầm xe (vis < 0.2 hoặc cao < 20 px) và dịch người đi bộ ra vùng mép xe buýt để tạo che khuất một phần.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Sai hoàn toàn bối cảnh S-01 vì xe bị spawn trong đường hầm. Xe buýt kẹt ngang lòng hầm chiếu đèn thẳng vào tường gạch, mặt đường trong hầm lại ướt bóng bất hợp lý, còn người đi bộ đi ngang ngay trong hầm.
- Nhận xét nhãn: `bus #1` và `person #3` đúng, nhưng dưới đuôi xe có `car #2` chỉ 38×9 px (vis=0.03), cần lọc bỏ. Cả ảnh này cũng nên loại vì sai bối cảnh đường hầm.
- Cần cải thiện kịch bản: Loại toàn bộ đoạn đường hầm khỏi danh sách điểm spawn cho kịch bản trời mưa ngoài trời.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có tòa nhà trắng gắn cục nóng điều hòa bên phải. Ánh sáng chập tối ổn nhưng không thấy mưa; xe buýt đỗ vuông góc sát vỉa hè, người đi bộ đi trước xe, đường trống không có phương tiện nào khác.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) sát viền, không có lỗi nhãn.
- Cần cải thiện kịch bản: Cho xe buýt đỗ dọc lề phải như đang đón trả khách, để người đi bộ ló ra từ đầu xe; tăng thêm xe chạy xung quanh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong ngoại ô, xe buýt đặt ngang khúc cua nên bánh trước bên phải trèo hẳn lên bãi cỏ. Mặt đường góc dưới trái bị lỗi bóng tam giác trông giả; đường vắng và không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) đều chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Kiểm tra cả 4 bánh xe buýt phải nằm trong lòng đường nhựa trước khi lưu ảnh, tránh spawn ngang khúc cua hẹp.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng có tường gạch hai bên, mặt đường ướt lộ các mảng bóng vuông loang lổ hơi giả. Xe buýt vẫn chắn ngang, người đi bộ lộ hết trước thân xe; đường hoàn toàn vắng, không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán sát và sạch.
- Cần cải thiện kịch bản: Giảm độ bóng đều của mặt đường, thêm vũng nước và tăng hạt mưa rõ hơn; bổ sung thêm xe ở làn đối diện.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố có chung cư màu be bên phải. Xe buýt ở rất sát camera nên choán gần hết khung hình, che khuất hết bối cảnh phía sau; người đi bộ đi trước bánh sau xe, không bị che. Không thấy mưa hay xe nào khác.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) ôm sát, không lỗi.
- Cần cải thiện kịch bản: Đẩy xe buýt ra xa hơn (12–18 m) để khung hình thoáng và thấy được thêm giao thông phía sau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường tường chắn bê tông (giống ảnh 02, 04), đèn pha xe buýt chiếu thẳng cận mặt vào tường. Người đi bộ lộ 100% trước xe; sau đuôi xe buýt lấp ló một góc xe con (`car #17`), vẫn thiếu mưa rơi.
- Nhận xét nhãn: `bus #1` và `person #3` đúng. `car #17` (23×29 px, vis=0.27) bị che nhiều nhưng vẫn nhận ra được, có thể giữ làm ca khó. Còn `car #2` dưới gầm xe chỉ 80×6 px (vis=0.03) là nhiễu, cần lọc bỏ.
- Cần cải thiện kịch bản: Giảm lặp cảnh ở đoạn tường bê tông này và thêm bộ lọc tự động bỏ các box có vis < 0.15.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Gần như trùng góc nhìn với ảnh 04 (ngã rẽ tường bê tông và dải phân cách). Đuôi xe buýt gác lên dải phân cách, người đi bộ đi trước thân xe, bên phải có xe con `car #14` chạy ngang qua; không thấy mưa.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #14` (vis=0.97) đều chuẩn và sát.
- Cần cải thiện kịch bản: Đặt khoảng cách tối thiểu giữa các điểm lấy mẫu (hoặc chạy thêm map khác ngoài Town03) để tránh trùng góc chụp như ảnh 04 và 14.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại lặp đoạn hành lang tường bê tông giống ảnh 02, 13. Bánh sau xe buýt đè thẳng lên mép dải phân cách ngay sát chân cột đèn; người đi bộ đi trước bánh trước xe buýt; đường trống và không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) gán sát, không có lỗi nhãn.
- Cần cải thiện kịch bản: Không đặt xe buýt ở các đoạn có dải phân cách cứng hẹp và đa dạng hóa tuyến đường lấy mẫu.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm người đi bộ thứ hai (`person #7`) đứng trên vỉa hè bên phải nên đỡ đơn điệu hơn. Tuy nhiên gương xe buýt gần như chạm sát đầu người này, còn `person #3` vẫn đi ngay trước bánh xe buýt; không thấy mưa và không có ô tô nào khác.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (vis=0.98), `person #3` và `person #7` (đều vis=1.00) đều khít, tách rõ dù box gương xe hơi chạm box `person #7`.
- Cần cải thiện kịch bản: Tăng thêm người đi bộ đa dạng như `person #7`, cho họ đi lại tự nhiên và đặt xe buýt đúng làn thay vì chắn sát vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường tường gạch rất giống ảnh 11. Xe buýt đặt khá gần và chắn ngang vạch vàng đôi, người đi bộ đi trước bánh sau xe, lộ hoàn toàn; đường trống trơn, mặt đường bị bóng vuông thô và không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) bám sát, không sót nhãn.
- Cần cải thiện kịch bản: Đổi góc nhìn xe buýt (chạy song song hoặc hơi chéo) và đặt người đi bộ bị che một phần để sát mục tiêu bài toán hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Phố có hàng rào gỗ trắng bên phải. Xe buýt quá gần camera (chiếm 726×292 px), đuôi xe nhô sang vỉa hè trái còn mũi xe áp sát hàng rào phải trông rất gượng. Người đi bộ đi ngay trước xe; không thấy xe khác hay mưa.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán chuẩn, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt tối thiểu 10–12 m và xoay xe dọc theo chiều mũi tên làn đường.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông bật sáng, nên việc xe buýt đi ngang giao lộ ở đây đỡ vô lý hơn các ảnh đường thẳng. Tuy vậy xe vẫn đứng cứng nhắc, người đi bộ lộ 100% sát vạch dừng, ngã tư vắng xe và không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) đều khít, không bị sót.
- Cần cải thiện kịch bản: Thêm xe dừng chờ đèn đỏ ở các nhánh giao lộ và tăng mật độ hạt mưa để phản chiếu ánh đèn rõ hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh nằm ngay dưới gầm cầu vượt nên không thể hiện được trời mưa. Xe buýt chắn ngang đường với gương phải gần như quệt vào trụ cầu bê tông; người đi bộ đi trước bánh trước xe; đường vắng.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) chính xác, không có lỗi nhãn.
- Cần cải thiện kịch bản: Tránh spawn kịch bản trời mưa dưới gầm cầu có mái che kín và giữ khoảng cách an toàn tới trụ cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư gần cầu vượt. Xe buýt vẫn chắn ngang, người đi bộ lộ hết trước bánh sau; phía sau đuôi xe buýt có `car #4` bật đèn pha ló ra khá tự nhiên. Tuy nhiên vẫn thiếu hạt mưa và sương.
- Nhận xét nhãn: `bus #1`, `person #3` và `car #4` (vis=0.58, ca che khuất tốt nên giữ) đều chuẩn. Riêng `car #2` cạnh chân người đi bộ chỉ có 6×2 px (9 pixel, vis=0.001) — hoàn toàn không thấy gì, bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ nhãn dưới 100 pixel hoặc vis < 0.15 để tránh sinh ra box rác như `car #2`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục sai bối cảnh trong đường hầm (giống ảnh 08). Trụ bê tông lớn bên trái che mất một phần đuôi xe buýt, mũi xe hướng thẳng vào tường gạch, người đi bộ đi ngang trong hầm — hoàn toàn không hợp lý.
- Nhận xét nhãn: `bus #1` (vis=0.86) cắt mask theo trụ bê tông chính xác, `person #3` (vis=1.00) sát người. Nhãn đúng nhưng nên loại cả ảnh vì sai bối cảnh hầm.
- Cần cải thiện kịch bản: Chặn hoàn toàn việc spawn trong đường hầm khi chạy kịch bản đêm mưa ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Phố cạnh cầu vượt thép, xe buýt đặt ngang đường khiến bánh trước bên phải leo hẳn lên vỉa hè sát cửa nhà. Người đi bộ đi trước thân xe, không bị che; đường trống và không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) bám sát, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Sửa vị trí spawn để bánh xe không trèo vỉa hè, xoay xe dọc làn đường và thêm xe lưu thông ở làn ngược chiều.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nặng nhất cả lô — cảnh trong đường hầm và một trụ bê tông lớn đâm xuyên cắt đôi thân xe buýt thành hai nửa, người đi bộ đứng ngay trước trụ đó. Vừa sai bối cảnh đêm mưa vừa lỗi va chạm 3D nghiêm trọng.
- Nhận xét nhãn: `bus #1` (vis=0.66) bị chia làm 2 mảng mask nhưng vẫn dùng 1 box trùm qua cả trụ hầm; `person #3` (vis=1.00) đúng. Phải loại bỏ hẳn ảnh này khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm với trụ/tường trước khi ghi frame và loại đường hầm khỏi vùng spawn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch sang đường rõ ràng, hợp bối cảnh người băng qua đường nhất trong lô, có thêm `car #6` ló ra sau mũi xe buýt. Tuy vậy xe buýt vẫn nằm vuông góc ngay sau vạch, người đi bộ không bị che và trời thiếu mưa rơi.
- Nhận xét nhãn: `bus #1`, `person #3` và `car #6` (vis=0.46, nên giữ) gán tốt. Nhưng gần bánh sau xe buýt có `car #2` chỉ 3×3 px (7 pixel, vis=0.002) — nhiễu hoàn toàn, cần lọc bỏ.
- Cần cải thiện kịch bản: Tận dụng các vị trí có vạch sang đường như thế này nhưng cho xe buýt dừng dọc làn trước vạch để người đi bộ bước ra từ góc khuất; lọc bỏ box quá nhỏ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt giống ảnh 20. Xe buýt chắn ngang sát vỉa hè phải, người đi bộ đi trước thân xe, mặt đường có mảng bóng vuông thô và không thấy mưa.
- Nhận xét nhãn: `bus #1` và `person #3` chuẩn. Phía xa bên trái có `car #4` dù vis=1.00 nhưng chỉ rộng 9×4 px (27 pixel), mắt thường không nhận ra là ô tô — cần lọc bỏ theo kích thước tối thiểu.
- Cần cải thiện kịch bản: Lọc nhãn kết hợp cả kích thước box (bỏ box dưới 16×16 px kể cả khi vis=1.00) và tránh spawn dưới gầm cầu.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cửa hầm dốc rất tối, tường đen choán gần nửa trái ảnh. Đuôi xe buýt bị tường hầm che mất một phần, đầu xe chiếu đèn thẳng vào tường phải; người đi bộ đi sát tường hầm. Không đúng bối cảnh ngoài trời mưa.
- Nhận xét nhãn: `bus #1` (vis=0.80) cắt mask theo mép tường chuẩn, `person #3` (vis=1.00) sát người. Nên loại ảnh vì vị trí xe phi lý và cảnh cửa hầm quá tối.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường dốc ra vào hầm khỏi danh sách spawn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại khu chung cư màu be giống ảnh 12. Điểm cộng là có thêm người đi bộ thứ hai (`person #29` mặc áo sơ mi ca-rô) trên vỉa hè bên phải. Xe buýt vẫn chắn ngang đường, `person #3` lộ 100%, không có ô tô khác hay hạt mưa.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (vis=0.98), `person #3` và `person #29` (đều vis=1.00) đều sát và chính xác.
- Cần cải thiện kịch bản: Giữ mật độ người đi bộ đa dạng như `person #29` và thêm ô tô lưu thông gần camera.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu nhưng trống trơn, không có xe khác. Xe buýt nằm vuông góc ngay vạch dừng với gương phải sát cột đèn giao thông; người đi bộ đi trước bánh sau xe, lộ hoàn toàn; không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) đều khít, không lỗi nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn với cột đèn, thêm xe dừng chờ đèn đỏ và cho người đi bộ ló ra từ sau đầu xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lại lặp đoạn tường chắn bê tông giống ảnh 02, 04, 13, 14, 15. Xe buýt chắn ngang chiếu đèn vào tường, người đi bộ lộ hết trước thân xe; đường vắng và không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` và `person #3` chuẩn, nhưng dưới đuôi xe có `car #2` chỉ 81×11 px (vis=0.09) bị che hơn 90% — nên lọc bỏ để tránh gây nhiễu khi train.
- Cần cải thiện kịch bản: Tránh lặp lại tuyến đường này, bật bộ lọc nhãn có vis < 0.15 và tăng hiệu ứng mưa đêm.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Xe buýt đặt phi thực tế và không tạo được che khuất (30/30 ảnh):** Cả 30 ảnh đều đặt cùng 1 xe buýt nằm vuông góc ~90° chắn ngang đường (nhiều ảnh trèo lên vỉa hè/bãi cỏ/dải phân cách, đâm xuyên cây ở ảnh 02, bị trụ hầm cắt đôi ở ảnh 24). Cùng 1 người đi bộ mặc đồ kaki (`person #3`) luôn đứng trước thân xe với `vis = 1.00`, chưa hề bị xe buýt che khuất đúng mục đích kịch bản S-01.
  2. **Thiếu mật độ, thiếu mưa và lặp/sai bối cảnh:** 20/30 ảnh chỉ thấy đúng 1 xe buýt + 1 người đi bộ (xa yêu cầu 40 xe, 20 người); mưa 42 và sương 12 gần như không thấy trên ảnh (chỉ làm bóng mặt đường); có 4 ảnh bị spawn trong đường hầm/cửa hầm (08, 22, 24, 27) và 6 ảnh lặp cùng đoạn tường bê tông (02, 04, 13, 14, 15, 30).
  3. **Nhiều nhãn ô tô quá nhỏ hoặc bị che gần hết (8/30 ảnh):** Nhãn tự động chưa qua lọc nên dính nhiều box nhiễu dưới gầm xe buýt như 6×2 px (ảnh 21), 3×3 px (ảnh 25), 38×9 px (ảnh 08), 80×6 px (ảnh 13), 77×5 px (ảnh 05), 81×11 px (ảnh 30), 82×18 px (ảnh 07) và xe quá xa 9×4 px (ảnh 26).

- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em) thực sự bị xe buýt che một phần (`vis` 0.2–0.7) rồi bước dần ra làn xe.
  - Đa dạng đối tượng: người cầm ô/mặc áo mưa ban đêm, người đi xe máy, nhiều mẫu ô tô và xe buýt ở các góc nhìn khác nhau.
  - Thời tiết và ánh sáng khó thực sự: mưa lớn thấy rõ hạt mưa/giọt nước trên kính, sương mù dày, ngược sáng chói đèn pha.
  - Bối cảnh Việt Nam: ngõ hẹp nhiều xe đỗ, đường đông giờ tan tầm.

- Đề xuất kịch bản cho lần chạy sau:
  - Đặt xe buýt đỗ song song hoặc chéo nhẹ (0°–20°) sát lề phải theo đúng hướng làn, cách camera 10–25 m; bật kiểm tra va chạm 3D và loại bỏ waypoint trong hầm, dưới gầm cầu kín.
  - Cho người đi bộ xuất phát từ sau đầu/đuôi xe buýt và chụp nhiều frame theo từng mức ló ra (`vis` từ 0.25 đến 1.0); random nhiều mẫu người (có cả trẻ em) và hướng đi.
  - Spawn xe và người tập trung trong bán kính 15–60 m quanh camera trên nhiều map hơn (Town01, Town02, Town05, Town10HD), giữ khoảng cách tối thiểu giữa các điểm lấy mẫu để không trùng cảnh.
  - Tăng `precipitation` lên 60–85, `fog_density` 25–45, bật đèn xe buýt và xe nền.
  - Thêm bước lọc nhãn tự động: bỏ các box có `vis < 0.15`, `visible_pixels < 150` hoặc cạnh nhỏ nhất `< 15 px`.
