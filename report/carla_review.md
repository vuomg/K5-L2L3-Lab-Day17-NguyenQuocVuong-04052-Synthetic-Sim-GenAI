# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đường phản chiếu nhẹ, không thấy hạt mưa. Xe buýt chắn ngang gần giữa khung, một người đi ngang trước xe, không bị che. Nhà gạch đỏ bên trái, không có xe con nhìn thấy.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). person v=1.00, bus v=0.99. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng cường độ mưa và hạt mưa nhìn thấy được; cho người xuất phát khuất sau đầu xe rồi ló ra khoảng 30–70%.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Phố hẹp cạnh tường lát đá, đèn đường. Cây thông đâm xuyên qua thân xe buýt (cành trước cửa kính, gốc ló dưới gầm), lỗi va chạm vật lý rõ. Người đi trên đường trước bánh trước. Không thấy mưa rơi.
- Nhận xét nhãn: Mask bus bị tán cây khoét đúng phần che (v=0.94), box vẫn bao cả vùng bị cây che. person sát, v=1.00. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Loại frame này hoặc sinh lại: kiểm tra giao cắt bounding box 3D giữa xe buýt và vật tĩnh trước khi chụp.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư thoáng, nhiều cột đèn, nhà trắng phía xa; mặt đường ướt. Người đi trước thân xe buýt, thấy trọn. Không có xe khác nhìn thấy.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe chạy ở làn bên và vài người trên vỉa hè; tăng tương phản vị trí người (đi vào vùng thiếu sáng).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn, cây lớn bên trái, tường chắn có đèn rọi. Người đi trước xe buýt, quần áo tối lẫn vào mảng tối của xe. Xe con đỏ ở xa bên phải. Không thấy mưa rơi.
- Nhận xét nhãn: bus v=0.93 do tán cây che. person v=1.00 nhưng tương phản thấp, vẫn nên giữ. car#16 (129×39 px) sát, giữ. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ làm ca tương phản thấp; thêm biến thể người bị thân cây che một phần.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất to trong khung (rộng 713 px), quảng trường có chậu hoa. Bánh xe không có bóng tiếp đất, trông như lơ lửng/đặt lệch lên mép vỉa hè. Người đứng trước xe, thấy trọn.
- Nhận xét nhãn: bus, person sát. car#4 là dải 77×5 px, v=0.01 lọt dưới gầm xe: nên lọc. Xe đẩy đỏ phía sau bên phải là đạo cụ cảnh, không cần nhãn.
- Cần cải thiện kịch bản: Chỉnh z spawn của xe buýt cho bánh chạm đất; lọc box theo diện tích và visibility; tăng khoảng cách camera–xe buýt đúng 10–12 m.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua, nhà mái đỏ bên phải, tường chắn bên trái, đường khá tối và ít phản chiếu nước nên gần như không ra cảnh mưa. Một người đi trước xe buýt.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng precipitation và precipitation_deposits (nước đọng); thêm xe đi tới có đèn pha.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cạnh toà nhà gạch đỏ, xe con xanh đỗ chếch bên trái. Mặt đường có ánh đỏ phản chiếu, không thấy mưa rơi. Người đi trước xe buýt.
- Nhận xét nhãn: bus, person, car#12 (v=0.94) sát. car#7 (82×18 px, v=0.18) chỉ là mảnh xe nhìn qua gầm buýt: nên lọc.
- Cần cải thiện kịch bản: Thêm frame xe con lấp một phần sau đuôi/đầu xe buýt (visibility 0.3–0.7) thay vì mảnh dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm đèn trắng mạnh, mặt đường ướt. Đuôi và đầu xe buýt chạm/xuyên trụ hầm và tường. Không phù hợp kịch bản ngoài trời đêm mưa (trong hầm không thể mưa).
- Nhận xét nhãn: bus, person sát. car#2 (38×9 px, v=0.03) không nhận ra được: lọc.
- Cần cải thiện kịch bản: Loại vị trí trong hầm khỏi danh sách spawn; kiểm tra va chạm xe buýt với trụ/tường.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu nhà trắng có cục nóng điều hoà, bên phải có cột gạch. Đường hơi ướt, không thấy mưa. Xe buýt trông hơi lơ lửng do thiếu bóng tiếp đất. Người đi trước xe.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Mask bus gồm cả cửa kính nhìn xuyên ra nền; cần thống nhất quy ước này. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Sửa đặt xe buýt; thêm người thứ hai ló ra từ đầu xe.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu ngoại ô, đường cong, cỏ hai bên, khá tối. Xe buýt nằm chắn trên khúc cua. Người trước bánh sau, tối nhưng còn nhận ra. Không thấy mưa.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). person v=1.00 dù tương phản thấp, nên giữ làm ca khó. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm đèn pha ego và mưa thấy được; đa dạng quần áo (áo mưa, màu sáng/tối).

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, tường gạch, cây lá vàng, cột đèn. Đường ướt phản chiếu. Một người đi trước thân xe, không bị che.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm giao thông ngược chiều; thay đổi góc xe buýt (30–60°) thay vì luôn nằm ngang.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố có chung cư, gara cuốn bên phải. Xe buýt chiếm gần hết chiều ngang (680 px), gần camera hơn cảm giác 10–12 m. Người đi trước bánh sau.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra lại khoảng cách ego–xe buýt; phân bố khoảng cách 8–20 m để có người ở nhiều kích thước.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn đường quầng sương, tường đá bên phải có mảng sáng loá. Đầu xe buýt sát/chạm tường. Có xe với đèn ló sau đuôi buýt. Không thấy mưa rơi.
- Nhận xét nhãn: bus, person sát. car#17 (23×29 px, v=0.27) rất khó nhận: cân nhắc đánh dấu ignore. car#2 (80×6 px, v=0.03): lọc.
- Cần cải thiện kịch bản: Dời xe buýt cách tường; cho xe phía sau ló ra nhiều hơn; giảm mảng sáng cháy trên tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tường chắn có đèn rọi, xe con đỏ chạy ở bên phải. Người đi trước xe buýt, tương phản vừa. Đường ướt nhẹ.
- Nhận xét nhãn: bus, person, car#14 (181×59 px, v=0.97, sát mép ảnh) sát. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe có đèn pha chiếu thẳng vào camera để tạo loá; thêm người sau xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường cạnh tường đá, tối vừa. Người đi sát bánh trước, trùng nền bánh xe tối. Không có xe khác, không thấy mưa.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Cho người bước ra từ đầu xe (khuất một phần) thay vì đứng trọn trước bánh.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu nhà đá, có ghế, thùng rác, bụi cây. Có 2 người: một người đi trước bánh trước, một người đứng trên vỉa hè bên phải; hiếm trong lô. Đường ướt có phản chiếu.
- Nhận xét nhãn: Cả 2 person (v=1.00) và bus sát. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh này; sinh thêm frame đông người hơn (3–8), có người khuất một phần sau xe buýt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng, tường gạch, khung thép đỏ phía xa. Mặt đường có mảng ướt và gạch lát lặp kiểu ô vuông trông giả. Người đi trước bánh sau.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Đổi vật liệu/nước đọng để bớt hoa văn lặp; thêm xe ở làn đối diện.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Phố có hàng rào gỗ trắng, cây xanh; sáng đều hơn các frame khác, giống chiều muộn hơn là đêm mưa. Người đi giữa, thấy trọn.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Hạ sun_altitude hoặc giảm đèn môi trường; tăng mưa. Thêm ca người bị che.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, dãy nhà gạch sáng đèn; bối cảnh đô thị rõ. Người mảnh (27×126 px) trên nền thân buýt. Không có xe khác dù là ngã tư.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Bật thêm xe và người qua đường ở ngã tư; đèn tín hiệu đa trạng thái.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu vượt, trụ bê tông, đèn vàng. Đầu xe buýt sát trụ. Người đi trước bánh trước.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Qua cửa kính thấy nền nhưng vẫn gán bus. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Dưới cầu thì mưa phải bị chắn: ghi tag 'gầm cầu' hoặc giảm tỷ lệ; tránh đặt xe sát trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ có cầu phía sau; xe con tối màu ló bên trái đuôi buýt, đèn pha phản chiếu trên đường. Người đi trước đuôi buýt. Ảnh có tương tác che khuất xe–xe.
- Nhận xét nhãn: bus, person sát. car#4 (v=0.58) box đúng phần thấy, giữ, đánh occluded. car#2 (6×2 px, v=0.00): bỏ.
- Cần cải thiện kịch bản: Giữ làm ca che khuất; sinh thêm tương tự với người ló sau xe con.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, trụ lớn bên trái che đuôi xe buýt. Người đi trước đầu xe, thấy trọn. Không phải cảnh mưa ngoài trời.
- Nhận xét nhãn: bus v=0.86, box cắt đúng theo phần thấy; nên đánh occluded. person sát. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Loại hoặc hạn chế vị trí hầm; nếu giữ thì để người là đối tượng bị trụ che.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Sáng nhất lô (mean gray 114), có ghế, bụi cây, cửa kính; trông không giống đêm mưa. Xe buýt có bánh như không chạm đất. Người đi giữa, rất dễ nhận.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Giảm ánh sáng môi trường, thêm mưa; sửa độ cao xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm tối, trụ bê tông che ngang giữa, chia xe buýt thành hai phần (nghi xe spawn chồng vào trụ). Người đứng trước trụ trong bóng tối, mắt thường gần như không thấy.
- Nhận xét nhãn: bus v=0.66, một box bao cả trụ: đúng quy ước 'một vật một box' nhưng nhiều pixel nền. person v=1.00 chỉ đo che khuất, không đo độ tối: giữ làm ca low-light, gắn tag riêng.
- Cần cải thiện kịch bản: Tránh spawn xe xuyên trụ; thêm đèn pha ego để người còn tín hiệu; lưu thêm thuộc tính độ sáng vùng box.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Rất tối (mean gray 40), có vạch qua đường, vòng xoay cỏ; ra không khí đêm rõ hơn đa số frame nhưng vẫn không thấy mưa rơi. Người gần chìm vào thân buýt/bánh xe.
- Nhận xét nhãn: bus, person sát. car#6 (57×36 px, v=0.46) giữ, occluded. car#2 (3×3 px, v=0.00): bỏ.
- Cần cải thiện kịch bản: Giữ làm ca khó; cho người đi trên vạch qua đường đa dạng pha bước, thêm đèn pha.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới giàn cầu đèn vàng, đường dài phía trái. Đường ướt bóng. Bánh xe trông lơ lửng. Người đi giữa, rõ.
- Nhận xét nhãn: bus, person sát. car#4 (9×4 px, v=1.00) quá nhỏ dù không bị che: lọc theo diện tích.
- Cần cải thiện kịch bản: Sửa độ cao xe buýt; lọc box < 20×20 px; đặt xe phía xa gần hơn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô (mean gray 31, 66% pixel < 30). Tường lớn che đuôi xe buýt, người sát tường gần như mất trong bóng tối.
- Nhận xét nhãn: bus v=0.80, box đúng phần thấy, occluded. person (29×131 px) có nhãn đúng nhưng khó thấy: giữ làm hard case, không dùng nhiều cho train đầu.
- Cần cải thiện kịch bản: Thêm đèn đường/đèn pha để phân biệt được người; tránh tường chiếm 1/3 khung.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố chung cư, có 2 người: người chính ở đầu buýt và một người trên vỉa hè xa bên phải. Đường ướt nhẹ.
- Nhận xét nhãn: bus, 2 person sát; person#29 (40×92 px, v=1.00) đủ lớn, giữ. Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm người ở xa với nhiều kích thước và một người ló sau đầu buýt.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ tối có đèn tín hiệu, quầng sáng quanh xe do sương. Người đi trước bánh sau, tương phản thấp.
- Nhận xét nhãn: Box và mask `bus`, `person` sát phần nhìn thấy (box bus gồm cả gương). Không thấy thêm người/xe rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe cắt ngang giao lộ; mưa thấy được trên kính camera.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường cạnh tường đá sáng loá bên phải, đầu buýt gần chạm tường. Người đi trước bánh trước. Đường ướt, không thấy mưa rơi.
- Nhận xét nhãn: bus, person sát. car#2 (81×11 px, v=0.09) chỉ là mảnh dưới gầm: lọc.
- Cần cải thiện kịch bản: Dời xe buýt khỏi tường, giảm cháy sáng; xe con phải ló ra ngoài thân buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố cục gần như giống hệt nhau:** một xe buýt (cùng mẫu, cùng màu) nằm ngang giữa khung, một người chính cùng ngoại hình đi trước xe. Chỉ nền thay đổi. Model dễ học thuộc vị trí và ngoại hình.
  2. **Thiếu đúng phần khó của S-01:** không thấy mưa rơi (chỉ đường ướt); người chính luôn có visibility 1.00, không ló ra từ sau xe buýt; xe con phía trước thường vắng hoặc chỉ còn mảnh vài pixel; chỉ 2/30 ảnh có người thứ hai.
  3. **Lỗi đặt vật thể:** xe buýt xuyên cây/trụ, sát tường, đặt trong hầm, hoặc thiếu bóng tiếp đất nên như lơ lửng (ví dụ #02, #05, #08, #24).
- Tình huống còn thiếu: người bị xe buýt che một phần; trẻ em; người mặc áo mưa, che ô; nhiều người cùng băng qua; người chạy; xe máy; xe ngược chiều bật đèn pha gây loá; giọt nước trên kính camera; xe buýt ở nhiều góc và khoảng cách.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: precipitation 70–90, precipitation_deposits 60–80, wetness 80; sun_altitude_angle từ −15° đến −5°; randomize fog 0–30.
  - Xe buýt: yaw lệch 45–90°, khoảng cách 8–20 m, 2–3 mẫu/màu; kiểm tra va chạm với vật tĩnh, kiểm tra bánh chạm đất; loại điểm spawn trong hầm.
  - Người đi bộ: nhiều blueprint (gồm trẻ em), quỹ đạo xuất phát sau xe buýt, lấy frame theo các mức visibility 0.2–0.4 / 0.4–0.7 / > 0.7.
  - Lọc nhãn: bỏ box nhỏ hơn khoảng 20×20 px; với car có visibility < 0.2 thì bỏ hoặc chuyển ignore; giữ person bị che làm hard case.
  - Đa dạng: giới hạn số frame mỗi vị trí, đổi seed và bản đồ (không chỉ Town03).