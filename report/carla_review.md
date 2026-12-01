# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh ngã tư/đường rộng buổi tối, mặt đường có phản xạ ẩm nhẹ nhưng hầu như không thấy hạt mưa hay sương mù (chưa đạt mức mưa 42, sương 12 của S-01). Xe buýt `CARLA` nằm chắn ngang đường đúng khoảng cách ~10–12 m, `person #3` mặc đồ kaki đi ngang phía trước xe buýt, không có xe con hay người đi bộ nào khác xuất hiện (dù kịch bản cho tối đa 40 xe, 20 người).
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`) rất sát phần nhìn thấy; tuy nhiên có tới 14 đối tượng bị che hoàn toàn (`bbox_xywh: null`) phía sau xe buýt, không có ca che khuất một phần.
- Cần cải thiện kịch bản: Tăng hạt mưa/vũng nước và độ mờ sương (`fog_density` lên 25–35), thêm xe con và người đi bộ ở hai bên đường hoặc ló ra từ sau xe buýt thay vì đường trống hoàn toàn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi bố trí nghiêm trọng: phần đuôi xe buýt đâm xuyên qua thân cây trên vỉa hè trái và bánh sau leo lên vỉa hè, đầu xe sát tường chắn bên phải. Ánh sáng tối vừa, đường ướt phản chiếu đèn pha nhưng không thấy mưa rơi. `person #3` vẫn là cùng một nhân vật kaki đi trước đầu xe buýt; không có xe khác hiển thị.
- Nhận xét nhãn: Mask `bus #1` (`vis=0.938`) tách được tán cây che phía trước, nhưng box vẫn bao trùm cả phần bị cây xuyên qua; `person #3` (`vis=1.0`) sát người. Có 39 đối tượng bị che hoàn toàn trong `objects.json`.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm (collision/clearance check) và bề rộng mặt đường trước khi spawn xe buýt nằm ngang để tránh đâm xuyên cây và leo lề.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ có đèn tín hiệu, xe buýt nằm ngang giữa ngã tư, `person #3` đi ngang trước thân xe buýt. Đèn pha xe ego chiếu sáng gắt vùng đường gần, làm giảm cảm giác đêm tối/mưa; không có xe cộ qua lại ở các làn giao cắt.
- Nhận xét nhãn: Box và mask `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`) chính xác, không bị sót nhãn. Tuy nhiên chỉ có 2 đối tượng nhìn thấy (5 đối tượng ẩn), thiếu đa dạng lớp `car`.
- Cần cải thiện kịch bản: Bổ sung xe con đang dừng đèn đỏ hoặc chạy ở làn đối diện (đúng yêu cầu "một xe con phía trước và xe chạy tự do"), giảm cường độ đèn pha để giữ tương phản đêm mưa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Gần đoạn đường có tường chắn bên phải và cây trên vỉa hè trái. Đuôi xe buýt trèo lên vỉa hè trái, `person #3` đứng ngay mép vỉa hè sát bánh sau xe buýt (chưa thực sự băng qua giữa lòng đường). Có 1 xe con thể thao màu đỏ (`car #16`) chạy ở làn nhánh bên phải.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.926`), `person #3` (`vis=1.0`), `car #16` (`vis=1.0`) đều có box và mask rất sát, không thừa hay thiếu nhãn.
- Cần cải thiện kịch bản: Dịch vị trí spawn xe buýt vào đúng lòng đường để không leo vỉa hè, và đặt người đi bộ đa dạng vị trí/trang phục hơn thay vì lặp lại mẫu `person #3`.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt spawn quá gần camera và bánh trước leo hẳn lên vỉa hè lát gạch bên phải (sát chậu hoa). Vẫn là `person #3` đi ngang trước xe buýt, mặt đường hơi bóng nhưng thiếu vệt mưa rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`) chuẩn. Tuy nhiên `car #4` có `vis=0.012` (`55 px`, box `77×5 px` nằm dưới gầm xe buýt) chỉ là một dải pixel rất mảnh của bánh/gầm xe, không có giá trị huấn luyện.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility < 0.15` hoặc chiều cao/rộng `< 20 px`; giữ khoảng cách camera–xe buýt ổn định 10–12 m và kiểm tra lề đường bên phải.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường cong khu dân cư/tường rào, đầu xe buýt hơi chạm mép vỉa hè phải. `person #3` đi bộ sang phải trước đầu xe buýt. Mưa hầu như không thấy, sương nhẹ ở xa, không có xe con nào trong khung hình.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.985`) và `person #3` (`vis=1.0`) sát vật thể; 10 đối tượng khác bị che hoàn toàn.
- Cần cải thiện kịch bản: Thêm xe con phía trước hoặc sau xe buýt, tăng hiệu ứng mưa rơi (`precipitation` lên 65–80) và độ tối nền trời.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có đủ cả 3 lớp theo kịch bản: `bus #1` chắn ngang, `person #3` đi trước, `car #12` (sedan xanh đậm) ở làn bên trái và `car #7` lấp ló dưới gầm xe buýt. Tuy nhiên đuôi xe buýt vẫn đè lên dải phân cách/vỉa hè trái và mưa chưa rõ.
- Nhận xét nhãn: `car #12` (`vis=0.935`), `bus #1` (`vis=0.986`), `person #3` (`vis=1.0`) gắn sát; riêng `car #7` (`vis=0.183`, box `82×18 px`) chỉ thấy phần gầm và lốp dưới bụng xe buýt, nên cân nhắc giữ như ca che khuất nặng hoặc lọc nếu áp ngưỡng `height >= 20 px`.
- Cần cải thiện kịch bản: Giữ mật độ xe như ảnh này nhưng đặt `car #7` lệch sang một bên để lộ phần thân xe thay vì chỉ thấy gầm dưới bụng xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm chui: xe buýt nằm chắn ngang toàn bộ lòng đường hầm, đầu xe sát tường gạch trắng bên phải, đuôi xe sát cột bê tông lớn bên trái — tình huống phi thực tế và không có mưa trong hầm (sai bối cảnh "đêm mưa" của S-01).
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`) sát; `car #2` (`vis=0.031`, `185 px`, box `38×9 px`) chỉ là một vệt nhỏ dưới đuôi xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các vị trí spawn nằm trong hầm/đường ngầm khỏi tập tọa độ của kịch bản S-01 (vì hầm không có mưa và quá hẹp để xe buýt quay ngang).

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước tòa nhà trắng có dàn nóng điều hòa; bánh trước xe buýt leo lên vỉa hè phải. `person #3` đi ngang trước xe buýt, đường hơi ẩm, không có mưa rõ và không có xe con nào.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.988`) và `person #3` (`vis=1.0`) chính xác, không thiếu nhãn vật thể nhìn thấy.
- Cần cải thiện kịch bản: Thu hẹp góc/vị trí spawn để xe buýt nằm gọn trong lòng đường, bổ sung thêm người đi bộ thứ hai bước ra từ sau đuôi/đầu xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong ngoại ô có bãi cỏ; đầu xe buýt lao hẳn lên bãi cỏ/vỉa hè bên phải. `person #3` đi bộ gần bánh sau, đường khô ráo hơn các ảnh khác và không có xe cộ xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.0`) đúng và sát; chỉ có 2 vật thể hiển thị.
- Cần cải thiện kịch bản: Tránh spawn xe buýt tại khúc cua hẹp không có lề cứng, tăng mật độ xe chạy tự do và hiệu ứng mưa/vũng nước.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng dọc tường gạch bên phải, đầu xe buýt chớm qua vạch trắng lên mép cỏ, `person #3` đi ở giữa đường trước xe buýt. Thiếu hẳn mưa rơi và xe con xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.0`) mask và box sát; không có ca che khuất.
- Cần cải thiện kịch bản: Đa dạng hóa người đi bộ (tuổi, trang phục, cầm ô khi trời mưa) và thêm xe con di chuyển ở làn bên cạnh.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm rất gần camera (chiếm gần hết khung ngang), mũi xe chạm mép vỉa hè phải. `person #3` đi ngang trước bánh sau. Không thấy mưa, không có xe con dù có 34 đối tượng bị che phía sau.
- Nhận xét nhãn: `bus #1` (`vis=0.978`) và `person #3` (`vis=1.0`) sát vật; 34 đối tượng ẩn không giúp ích gì cho ảnh vì bị thân xe buýt che kín 100%.
- Cần cải thiện kịch bản: Giữ khoảng cách camera 10–12 m chuẩn hơn và đặt một số xe/người ở rìa ngoài phạm vi xe buýt để không bị che hoàn toàn 100%.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cảnh gần tường chắn bên phải: đèn pha xe buýt rọi thẳng vào tường chắn ở khoảng cách rất sát (vô lý về mặt giao thông). Có `car #17` ló phần đầu ở phía sau đuôi xe buýt bên trái.
- Nhận xét nhãn: `car #17` (`vis=0.265`, box `23×29 px`) là ca che khuất một phần hợp lệ nên giữ; nhưng `car #2` (`vis=0.028`, `144 px`, box `80×6 px` dưới gầm xe buýt) quá mảnh và gần như không nhận diện được, nên lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt hướng vuông góc sát tường chắn; lọc bỏ nhãn có `visibility < 0.1` hoặc chiều cao `< 15–20 px`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh lặp lại gần giống `1ec8b76a.png` (cùng tường chắn bên phải và khúc cua). Đuôi xe buýt vẫn đè vỉa hè trái, `person #3` đi giữa đường, `car #14` (xe thể thao đỏ) xuất hiện ở làn bên phải.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`), `car #14` (`vis=0.968`) đều sát và chính xác.
- Cần cải thiện kịch bản: Tránh lặp lại cùng một góc bản đồ Town03 và đa dạng hóa mẫu xe buýt/xe con cũng như trang phục người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường có tường chắn bên phải như `097fbf54.png` và `659549ba.png`. Bánh sau xe buýt trèo lên dải phân cách/vỉa hè trái (hơi lún vào mặt lề), `person #3` đi sát đầu xe buýt bên phải.
- Nhận xét nhãn: `bus #1` (`vis=0.981`) và `person #3` (`vis=0.999`) gắn sát, nhưng có tới 41 đối tượng bị che hoàn toàn phía sau mà không có đối tượng nào ló ra một phần.
- Cần cải thiện kịch bản: Giảm số lượng actor spawn tập trung phía sau xe buýt (nơi bị che 100%) và phân bố đều ra phía trước/hai bên để tận dụng giới hạn 40 xe, 20 người.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường phố hai làn có ghế đá trên vỉa hè phải. Điểm tích cực là có 2 người đi bộ: `person #3` đi trước đầu xe buýt và `person #7` (áo xanh) đứng trên vỉa hè phải. Tuy nhiên vẫn thiếu xe con và mưa rơi chưa rõ.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.978`), `person #3` (`vis=0.999`) và `person #7` (`vis=1.0`) đều có box và mask rất chuẩn.
- Cần cải thiện kịch bản: Cho `person #7` di chuyển xuống lòng đường hoặc đứng khuất một phần sau đầu/đuôi xe buýt để tạo ca che khuất thực tế hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng có cầu vượt phía xa bên trái và tường gạch bên phải. Mũi xe buýt chạm sát mép cỏ bên phải, `person #3` đi phía trước đuôi xe buýt. Đường trống vắng, ít cảm giác đêm mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.984`) và `person #3` (`vis=1.0`) sát vật thể, không lỗi nhãn.
- Cần cải thiện kịch bản: Thêm xe con ở làn đối diện, tăng mật độ mưa và đổi hướng di chuyển/vị trí của người đi bộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt ở cự ly gần, đuôi xe đè lên vỉa hè trái, đầu xe sát hàng rào trắng bên phải. `person #3` đi ngay giữa lòng đường trước xe buýt. Không có xe con nào nhìn thấy (26 đối tượng ẩn).
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`) chính xác.
- Cần cải thiện kịch bản: Cho xe buýt lùi ra xa hơn một chút (~12 m) để lấy đủ bối cảnh hai bên đường, và thêm xe con/người đi bộ trên vỉa hè.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, mặt đường ẩm phản chiếu ánh đèn tòa nhà khá tốt, đúng chất chập tối hơn các ảnh khác, nhưng vẫn thiếu hạt mưa. Xe buýt nằm ngang qua vạch dừng, `person #3` đi chính diện phía trước, không có xe con.
- Nhận xét nhãn: `bus #1` (`vis=0.988`) và `person #3` (`vis=1.0`) sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con đang chờ đèn đỏ hoặc rẽ vào ngã tư, và thêm người đi bộ đang sang đường từ phía sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu đường sắt trên cao: đầu xe buýt đâm sát trụ bê tông lớn bên phải (vị trí không hợp lệ), `person #3` đi gần bánh trước. Không có xe con nào khác, hầu như không thấy mưa do mái cầu che.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`) chính xác.
- Cần cải thiện kịch bản: Tránh spawn xe buýt sát trụ cầu vượt và thêm phương tiện lưu thông ở làn bên trái.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Gần cầu vượt, có `car #4` (sedan xanh đậm) bật đèn pha lộ ra phía sau đuôi xe buýt bên trái, `person #3` đi trước đuôi xe buýt. Khá sát kịch bản S-01 nhưng mưa vẫn rất mờ nhạt.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.0`) và `car #4` (`vis=0.58`) đều sát và hợp lệ. Riêng `car #2` (`vis=0.001`, chỉ `9 px`, box `6×2 px` ngay trước bánh sau xe buýt) là nhiễu nhãn nghiêm trọng, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Bật bộ lọc hậu xử lý loại bỏ box có `visible_pixels < 100` hoặc `visibility < 0.1` để loại các ca như `car #2`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục cảnh trong hầm chui: đuôi xe buýt bị cột bê tông lớn bên trái che/cắt vào thân xe, đầu xe sát tường gạch trắng. Không có mưa trong hầm và không có xe con nào khác.
- Nhận xét nhãn: Mask `bus #1` (`vis=0.862`) bám sát mép cột che, nhưng phần cột giao với thân xe làm box bị kéo rộng sang phần bị che; `person #3` (`vis=1.0`) chuẩn.
- Cần cải thiện kịch bản: Không sinh cảnh S-01 (đêm mưa) bên trong hầm chui.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới cầu vượt đường sắt, bánh trước xe buýt leo lên vỉa hè sát cửa hàng bên phải, `person #3` đi trước thân xe buýt. Mưa và sương không rõ, đường vắng tanh.
- Nhận xét nhãn: `bus #1` (`vis=0.984`) và `person #3` (`vis=1.0`) sát vật thể, không lỗi nhãn.
- Cần cải thiện kịch bản: Kiểm tra ranh giới vỉa hè khi đặt xe buýt và tăng mật độ giao thông xung quanh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi va chạm hình học nặng nhất trong lô: xe buýt spawn trong hầm chui và bị một cột bê tông lớn đâm xuyên cắt đôi thân xe! `person #3` đứng ngay sát cột bê tông trong vùng tối, rất khó quan sát.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.66`) tách làm hai mảnh hai bên cột, nhưng bounding box bao trùm cả cột bê tông ở giữa khiến mô hình học nhầm đặc trưng cột vào lớp `bus`; `person #3` (`vis=1.0`) đúng nhưng quá tối.
- Cần cải thiện kịch bản: Loại bỏ hoàn toàn các điểm spawn trong hầm nhiều cột và thêm kiểm tra bounding-box collision với vật tĩnh của bản đồ.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch kẻ người đi bộ (crosswalk), ánh sáng tối đúng chất đêm hơn các ảnh khác, `person #3` đi đúng trên vạch sang đường trước xe buýt, và có `car #6` (xe đỏ) ló đầu từ phía trước mũi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`) và `car #6` (`vis=0.457`) gắn tốt. Tuy nhiên `car #2` (`vis=0.002`, `7 px`, box `3×3 px` gần bánh sau) là nhiễu cực nhỏ cần lọc bỏ.
- Cần cải thiện kịch bản: Giữ bố cục vạch sang đường và độ tối như ảnh này, tăng thêm hạt mưa và lọc bỏ các nhãn dưới `20×20 px`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu vượt (cùng khu vực với `b5167bd2.png`), bánh trước xe buýt leo lên vỉa hè bên phải, `person #3` đi giữa đường. Phía xa bên trái có một xe con rất nhỏ.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=1.0`) chuẩn. Nhưng `car #4` (`vis=1.0`, `27 px`, box `9×4 px`) ở quá xa và quá nhỏ (dưới ngưỡng 20×20 px), không đủ chi tiết để nhận diện lớp `car`.
- Cần cải thiện kịch bản: Lọc bỏ nhãn quá nhỏ (`width < 20` và `height < 20`), đồng thời đặt xe con ở cự ly gần hơn (15–35 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn dốc vào/ra hầm: một mảng tường tối bên trái che khuất khoảng 20% đuôi xe buýt, `person #3` đứng sát mép tường tối đến mức gần như hòa vào bóng tối (khó nhìn bằng mắt thường). Không có mưa và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.797`) và `person #3` (`vis=1.0`) sát mask, nhưng vì `person #3` quá tối nên dễ gây khó học nếu không có thêm ánh sáng môi trường hoặc đèn đường.
- Cần cải thiện kịch bản: Tránh spawn ngay cửa hầm tối đặc, bổ sung đèn đường/đèn xe và đưa người đi bộ vào vùng có độ tương phản hợp lý hơn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố có tòa nhà cao tầng, `person #3` đi trước đầu xe buýt và có thêm `person #29` (áo sơ mi kẻ) đứng quay lưng trên vỉa hè phải. Xe buýt nằm gọn trên mặt đường nhưng không có xe con nào và thiếu mưa.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.0`) và `person #29` (`vis=0.999`) đều sát và chính xác.
- Cần cải thiện kịch bản: Cho `person #29` di chuyển hoặc xuất hiện gần khu vực sang đường hơn, bổ sung xe con và hiệu ứng mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu: bánh trước xe buýt leo lên vỉa hè phải sát cột đèn trắng, `person #3` đi trước bánh sau. Mặt đường chỉ hơi bóng nhẹ, không thấy mưa và không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.982`) và `person #3` (`vis=1.0`) gắn sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Điều chỉnh vị trí xe buýt tránh cột đèn và vỉa hè, thêm xe con ở ngã tư và tăng mật độ mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại vị trí tường chắn bên phải như `659549ba.png`: đầu xe buýt rọi đèn pha thẳng sát tường chắn, `person #3` đi phía trước đầu xe. Dưới gầm đuôi xe buýt thấy lấp ló bánh xe của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.0`) chuẩn; nhưng `car #2` (`vis=0.094`, `428 px`, box `81×11 px`) chỉ lộ mỗi lốp dưới gầm xe buýt, nên lọc bỏ để tránh nhiễu.
- Cần cải thiện kịch bản: Loại bỏ vị trí spawn quay ngang sát tường chắn, lọc nhãn có `visibility < 0.15` hoặc `height < 20 px`, và tạo thêm biến thể góc nhìn/ánh sáng.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Lỗi đặt xe buýt & va chạm vật tĩnh (18/30 ảnh):** Xe buýt luôn đặt vuông góc ~90° mà không kiểm tra bề rộng đường/vật cản, dẫn đến leo vỉa hè/bãi cỏ (13 ảnh), rọi đèn sát tường chắn (3 ảnh), đâm xuyên cây (`097fbf54`), hoặc bị cột bê tông hầm cắt đôi thân (`ba18d40f`, `aa16401a`).
  2. **Thiếu đa dạng nhân vật và thiếu ca che khuất đúng kịch bản (30/30 ảnh):** Cả 30 ảnh đều dùng đúng 1 mẫu xe buýt trắng–xanh và đúng 1 người đi bộ (`person #3` áo kaki) luôn đứng lộ hoàn toàn (`vis=1.0`) phía trước xe buýt — không có ảnh nào ghi lại khoảnh khắc người đi bộ **lấp ló/bị che một phần sau xe buýt** như mục tiêu S-01.
  3. **Thời tiết "đêm mưa" không đạt và nhiễu nhãn siêu nhỏ:** Mưa 42 và sương 12 gần như vô hình (chỉ có mặt đường bóng nhẹ), 4 ảnh sinh trong hầm chui không có mưa; đa số ảnh vắng xe con dù cấu hình tối đa 40 xe, trong khi `objects.json` giữ lại nhiều nhãn rác dưới gầm xe buýt chỉ rộng 3–11 px (`vis=0.001–0.094`) và hàng chục actor bị che kín 100%.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em, người mặc áo mưa/cầm ô) **bước ra từ phía sau** xe buýt đang đỗ hoặc bị xe buýt che một nửa (`visibility 0.3–0.7`).
  - Mưa to có vệt mưa, nước bắn, sương mù dày làm giảm tầm nhìn thực sự.
  - Bối cảnh đường hẹp/khu dân cư, ngã tư đông xe con và xe máy (tình huống giao thông phức tạp hơn thay vì đường trống 1 xe buýt + 1 người).
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí & va chạm:** Bật kiểm tra collision/lane-width trước khi spawn xe buýt; loại bỏ các waypoint trong hầm chui hoặc khúc cua hẹp; đa dạng góc xe buýt (60°–110°) và vị trí đứng/đỗ sát lề đường.
  - **Nhân vật & che khuất:** Random nhiều blueprint người đi bộ (nam, nữ, trẻ em, trang phục tối/sáng màu) và nhiều mẫu xe buýt; thiết lập quỹ đạo để người đi bộ xuất phát từ **phía sau** xe buýt và chụp nhiều frame liên tiếp (bị che 70% → 50% → lộ hoàn toàn).
  - **Thời tiết & lọc nhãn:** Tăng `precipitation` lên 70–85, `precipitation_deposits` lên 70, `fog_density` lên 25–40, giảm cường độ đèn pha ego; bổ sung hậu xử lý lọc bỏ mọi nhãn có `visibility < 0.15` hoặc `bbox` nhỏ hơn `20×20 px` trước khi xuất tập huấn luyện.
