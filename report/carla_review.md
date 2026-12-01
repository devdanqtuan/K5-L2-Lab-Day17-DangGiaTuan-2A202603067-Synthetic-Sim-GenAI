# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối (chập tối), mặt đường ướt phản chiếu ánh đèn nhưng hầu như không thấy hạt mưa rơi hay sương mù rõ như kịch bản S-01 (mưa 42, sương 12). Xe buýt (`bus #1`) nằm ngang chắn gần hết hai làn đường, phần bánh trước bên phải nhìn hơi hở nhẹ so với mặt đường. Có đúng 1 người đi bộ mặc đồ kaki (`person #3`) đi ngang phía trước thân xe buýt; đường xung quanh vắng, không có xe con phía trước hay xe chạy tự do nào trong khung hình (chỉ có 14 actor bị che `null` trong metadata).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, ôm sát cả gương chiếu hậu bên phải) và `person #3` (`vis=1.00`) rất khớp và chính xác. Không phát hiện vật thể nhìn thấy nào bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Tăng hiệu ứng hạt mưa rơi và sương mù để nhìn rõ trên ảnh RGB; bổ sung thêm xe con phía trước/xung quanh và người đi bộ phụ (đặc biệt là người khuất một phần sau xe buýt) cho đúng mật độ S-01; đặt xe buýt tự nhiên hơn thay vì chắn ngang hai làn trên vạch vàng đôi.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi spawn nặng: một cái cây trên dải phân cách/vỉa hè bên trái đâm xuyên thẳng qua thân đuôi xe buýt (`bus #1`), bánh sau xe buýt leo lên vỉa hè trái còn đầu xe sát tường chắn bê tông bên phải. Vẫn lặp lại đúng người đi bộ mặc đồ kaki (`person #3`) bước trước đầu xe buýt. Mặt đường hơi ẩm phản quang nhưng không thấy mưa rơi rõ; ngoài ra không có xe con hay người nào khác xuất hiện trong khung hình.
- Nhận xét nhãn: Tán lá và thân cây che cắt qua đuôi xe khiến `bus #1` giảm `visibility` còn `0.938`, tuy nhiên mask và box vẫn ôm sát phần xe nhìn thấy. `person #3` (`vis=1.00`) gán chuẩn, không bị sót nhãn nào khác.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm (collision check) và lề đường trước khi spawn xe buýt để không xuyên qua cây hay leo vỉa hè; dịch điểm spawn ra đoạn đường rộng hơn; thêm xe con, người đi bộ khác và làm rõ hạt mưa.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khung cảnh ngã tư ban đêm có đèn đường và vệt phản chiếu mặt đường khá tốt, có lất phất vài vệt mưa mờ rất nhẹ. Xe buýt (`bus #1`) nằm ngang chắn giữa ngã tư trên vạch vàng đôi; vẫn đúng nhân vật `person #3` mặc đồ kaki đi ngang trước thân xe buýt. Đường phố hoàn toàn vắng bóng xe con phía trước lẫn xe tự do, chưa đạt mật độ tối đa 40 xe / 20 người của S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`) được mask và đóng box rất sát vật thể. Không có đối tượng nào bị thiếu hoặc thừa nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con dừng hoặc chạy cắt ngang ngã tư để đúng kịch bản có xe con; thêm người đi bộ với ngoại hình khác nhau (kể cả ca bị xe buýt che khuất một phần); tăng cường độ mưa và sương.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi xe buýt (`bus #1`) trèo hẳn lên vỉa hè bên trái ngay sát gốc cây, đầu xe sát tường bê tông bên phải. Trên nhánh đường bên phải phía xa có 1 chiếc xe con màu đỏ sẫm (`car #16`) đang chạy, tuy nhiên xe này nằm tách hẳn sang góc phải chứ không phải tình huống bị xe buýt che khuất. `person #3` đi trên vỉa hè/mép đường sát đuôi xe buýt. Mặt đường bóng ẩm nhưng gần như không thấy giọt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.926`, bị cành lá cây bên trái che góc trên đuôi xe), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều có mask và box ôm sát chính xác. Không sót nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt đè lên vỉa hè trái và sát tường phải; đưa xe con vào làn đối diện hoặc sau thân xe buýt để tạo ca che khuất; bổ sung thêm người đi bộ và tăng hiệu ứng mưa rơi.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt (`bus #1`) nằm quá gần camera (chiếm gần trọn chiều ngang khung hình, gần hơn mức 10–12 m trong S-01), đầu xe chạm sát mép vỉa hè lát gạch có chậu hoa bên phải. `person #3` vẫn mặc đồ kaki đi ngang trước cửa xe buýt. Phía dưới gầm xe buýt có ánh đèn hắt đỏ mờ của một xe con (`car #4`) đang bị xe buýt che khuất gần như hoàn toàn phía sau. Không thấy mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`) chuẩn xác. Tuy nhiên `car #4` có `vis=0.012`, `px=55`, box `[444, 295, 77, 5]` (cao chỉ 5 pixel nằm sát dưới gầm xe buýt và chân người đi bộ): đây là nhãn che khuất cực đoan gần như không nhìn thấy bằng mắt thường, nên lọc bỏ khỏi tập train detection để tránh nhiễu.
- Cần cải thiện kịch bản: Lùi khoảng cách xe buýt về đúng 10–12 m; đặt ngưỡng lọc nhãn tối thiểu (`visibility >= 0.15` hoặc chiều cao box >= 12–15 px) để loại bỏ các dải gầm xe như `car #4`; dịch xe con lệch sang một bên để lộ đầu/đuôi hợp lý hơn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Cảnh đường cong khu phố ban đêm có đèn đường phía xa bên trái, mặt đường ẩm nhưng không thấy mưa rơi rõ. Đầu xe buýt (`bus #1`) tiến sát/chạm mép vỉa hè trước ngôi nhà bên phải, thân xe chắn ngang hai làn đường. `person #3` đi bộ ngang trước cửa lên xuống của xe buýt. Đường vắng hoàn toàn, không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.00`) có mask và box ôm sát đối tượng. Không phát hiện vật thể bị sót nhãn.
- Cần cải thiện kịch bản: Giữ đầu xe buýt trong lòng đường thay vì sát lề phải; thêm xe con và người đi bộ (có cả người bước từ sau xe buýt ra) để tăng tính thực tế; tăng lượng mưa hiển thị trên khung hình.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đuôi xe buýt (`bus #1`) đè lên dải phân cách/vỉa hè rộng bên trái, đầu xe hướng vào tòa nhà gạch đỏ bên phải. Điểm tốt là có xe con xanh đậm (`car #12`) đang tiến tới ở bên trái khung hình, `person #3` đi trước thân xe buýt, và phía sau gầm xe buýt hắt đèn đỏ của `car #7` bị che khuất phần lớn. Tuy vậy vẫn không thấy giọt mưa rơi rõ trên ảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.935`, cắt nhẹ ở mép trái) đều gán nhãn rất chuẩn. Riêng `car #7` có `vis=0.183`, `px=885`, box `[428, 283, 82, 18]` chỉ lộ một dải gầm và bánh xe cao 18 px dưới gầm xe buýt: rất khó nhận diện là ô tô nếu chỉ dựa vào hình dạng, cần cân nhắc lọc bỏ hoặc đánh dấu ignore khi huấn luyện.
- Cần cải thiện kịch bản: Tránh spawn đuôi xe buýt trèo lên dải phân cách trái; cho `car #7` lộ thêm phần đầu/đuôi khỏi thân xe buýt để thành ca occlusion hữu ích thay vì chỉ lộ gầm; tăng hiệu ứng mưa rơi.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh được sinh **bên trong hầm đường bộ** (trần bê tông thấp, tường gạch men trắng bên phải, cột hầm lớn bên trái) — điều này sai hoàn toàn với bối cảnh "đêm mưa, mặt trời -8°, mây 66, sương 12" của S-01 vì trong hầm không có mưa hay bầu trời đêm. Xe buýt (`bus #1`) chắn ngang toàn bộ lòng đường hầm từ cột trái tới tường phải; `person #3` đi trước đuôi xe buýt. Dưới gầm đuôi xe buýt có ánh đèn đỏ của `car #2` bị che gần hết.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.00`) có mask/box chính xác. Tuy nhiên `car #2` chỉ là một vệt gầm rất mảnh ngay sau chân `person #3` (`vis=0.031`, `px=185`, box `[240, 286, 38, 9]` — cao 9 px): nhãn quá nhỏ và bị che 97%, nên lọc bỏ.
- Cần cải thiện kịch bản: Loại toàn bộ điểm spawn trong hầm đường bộ khỏi kịch bản ngoài trời đêm mưa S-01; đặt bộ lọc loại bỏ nhãn có `visibility < 0.15` như `car #2`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khung cảnh ngã tư phố đêm trước tòa nhà trắng có nhiều cục nóng điều hòa bên phải, mặt đường ẩm phản chiếu đèn nhẹ nhưng không thấy hạt mưa rơi. Đầu xe buýt (`bus #1`) leo nhẹ lên vỉa hè bên phải, thân xe chắn ngang đường; `person #3` đi ngang gần bánh trước xe buýt. Đường phố vắng tanh, không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.988`) và `person #3` (`vis=1.00`) có box và mask bám rất sát. Không có lỗi thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra ranh giới lòng đường để đầu xe buýt không trèo lên vỉa hè; bổ sung xe con phía trước và các người đi bộ khác (trong đó có người bị che sau xe buýt); tăng mật độ mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư ít đèn vào ban đêm, cảnh khá tối. Xe buýt (`bus #1`) chắn ngang khúc cua, bánh trước phải lấn/cắm nhẹ lên thảm cỏ mép đường bên phải. `person #3` đi bộ gần bánh sau xe buýt. Không thấy giọt mưa rơi, mặt đường chỉ hơi sẫm bóng nhẹ và không có xe cộ hay người nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box khớp chính xác. Không có vật thể bị bỏ sót.
- Cần cải thiện kịch bản: Tránh đặt xe buýt lấn lên thảm cỏ vỉa hè ở khúc cua hẹp; tăng ánh sáng đèn đường/đèn pha, thêm hạt mưa và bổ sung xe con + người đi bộ phụ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố ban đêm có đèn đường, mặt đường phản chiếu ánh đèn nhưng bị lộ rõ các mảng ô vuông (tiling artifact của texture mặt đường ướt) trông thiếu tự nhiên; không thấy mưa rơi rõ. Đầu xe buýt (`bus #1`) tiến sát mép vỉa hè bên phải, `person #3` đi ngang trước cửa xe buýt. Không có xe con hay người đi bộ nào khác trong cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.00`) gán mask và box chuẩn xác. Không sót đối tượng nào.
- Cần cải thiện kịch bản: Khắc phục hiện tượng lặp ô vuông texture trên mặt đường ướt; bổ sung hạt mưa rơi rõ hơn; thêm xe con phía trước/xung quanh và đa dạng hóa người đi bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt (`bus #1`) ở cự ly rất gần camera (chiếm gần toàn bộ chiều ngang khung hình, gần hơn khoảng 10–12 m của S-01), chắn ngang vạch vàng đôi trước khu chung cư bên phải. `person #3` bước ngang trước phần đuôi xe buýt. Mặt đường lộ vân ô vuông khi phản chiếu ánh đèn, hầu như không thấy mưa rơi và vắng hoàn toàn xe con khác.
- Nhận xét nhãn: `bus #1` (`vis=0.978`) và `person #3` (`vis=1.00`) có box và mask chính xác. Không phát hiện thiếu nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt đúng 10–12 m (hoặc đa dạng nhiều khoảng cách có kiểm soát); sửa texture ô vuông mặt đường; thêm xe con, người đi bộ phụ và hạt mưa rơi.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường có tường chắn bê tông bên phải (tương tự ảnh 02, 04): đầu xe buýt (`bus #1`) rọi đèn pha sát vào tường bê tông phải, đuôi xe đè lên mép vỉa hè trái. `person #3` đi ngang trước đầu xe buýt. Phía sau xe buýt có 2 xe con: `car #17` thò nhẹ đầu xe có đèn pha sáng ra sau đuôi xe buýt bên làn trái, còn `car #2` chỉ lộ ánh đèn đỏ và gầm xe cực mỏng dưới đuôi xe buýt. Vẫn thiếu mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.00`) gán chuẩn. `car #17` (`vis=0.265`, `px=410`, box `[222, 235, 23, 29]`) là ca che khuất khó rất có giá trị nên giữ lại. Ngược lại `car #2` (`vis=0.028`, `px=144`, box `[256, 284, 80, 6]` — cao chỉ 6 px dưới gầm bus) quá mảnh để nhận diện, nên lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt đâm trực diện vào tường chắn bê tông và đè vỉa hè trái; lọc bỏ nhãn `visibility < 0.1` như `car #2`; giữ các ca xe bị che một phần như `car #17` và thêm mưa rơi.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Khung cảnh ngã rẽ có tường chắn bê tông bên phải; đuôi xe buýt (`bus #1`) đè lên vỉa hè trái sát chân cột đèn, đầu xe hướng ra ngã rẽ nơi có chiếc xe thể thao màu đỏ (`car #14`) đang chạy về phía phải. `person #3` đi ngang trước thân xe buýt. Ánh sáng và phản chiếu mặt đường tương đối ổn nhưng vẫn không thấy giọt mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.968`, sát mép phải ảnh) đều có mask và box ôm rất sát. Không có lỗi thiếu nhãn.
- Cần cải thiện kịch bản: Tránh spawn đuôi xe buýt đè vỉa hè và sát cột đèn; đưa xe con vào vùng phía sau/trước xe buýt để tạo ca che khuất đúng mục tiêu S-01; bổ sung thêm người đi bộ và tăng hiệu ứng mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đúng đoạn đường dải phân cách trái – tường bê tông bên phải (giống ảnh 02, 13): bánh sau xe buýt (`bus #1`) lún/đè lên mép vỉa hè trái, đầu xe sát tường bê tông phải. `person #3` đứng ngay trước bánh trước xe buýt. Đường trống hoàn toàn không có xe con hay người khác (dù metadata có 41 actor `null` bị khuất sau tường/xe), không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.981`) và `person #3` (`vis=0.999`) có box và mask bám sát chính xác. Không phát hiện vật thể nhìn thấy bị sót nhãn.
- Cần cải thiện kịch bản: Giảm tần suất spawn trùng lặp ở đoạn tường chắn này và tránh đè vỉa hè; thay bằng các ngã tư/đường phố mở có thêm xe con, người đi bộ khuất sau xe buýt và mưa rơi rõ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Điểm sáng là khung hình có **2 người đi bộ** khác nhau: `person #3` mặc đồ kaki đi sát bánh trước xe buýt và một phụ nữ mặc áo xanh – quần tối (`person #7`) đứng trên vỉa hè bên phải trước mũi xe buýt. Tuy nhiên mặt đường khá khô/ít phản chiếu mưa, không thấy hạt mưa rơi; xe buýt (`bus #1`) vẫn chắn ngang hết hai làn từ vỉa hè trái sang vỉa hè phải và không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.978`), `person #3` (`vis=0.999`) và `person #7` (`vis=1.00`) đều được mask và đóng box rất chính xác. Không sót nhãn.
- Cần cải thiện kịch bản: Phát huy việc sinh thêm người đi bộ đa dạng như `person #7`, nhưng cho người phụ bước xuống đường hoặc bị che một phần sau xe buýt thay vì đứng trên vỉa hè; bổ sung xe con và tăng độ ẩm ướt/hạt mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường ven tường gạch thấp bên phải (cảnh gần cầu vượt thép phía xa bên trái), mặt đường lộ rõ các ô vuông phản chiếu lặp lại trông giả, không thấy giọt mưa rơi. Xe buýt (`bus #1`) chắn ngang lòng đường sát lề phải; `person #3` đi ngang trước đuôi xe buýt. Không có xe con hay người đi bộ nào khác trong ảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.984`) và `person #3` (`vis=1.00`) có box và mask chuẩn xác. Không sót vật thể.
- Cần cải thiện kịch bản: Sửa vật liệu mặt đường để bỏ hiệu ứng ô vuông lặp, tăng hạt mưa rơi; bổ sung xe con và các người đi bộ khác cho đúng mật độ S-01.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt (`bus #1`) đứng gần camera, đuôi xe vươn hẳn lên phần vỉa hè lát gạch bên trái còn đầu xe sát hàng rào gỗ trắng bên phải. `person #3` đang băng qua đường ngay trên vạch mũi tên rẽ phải trước đầu xe buýt. Mặt đường ẩm phản chiếu ánh đèn nhưng vẫn không thấy mưa rơi rõ và vắng hoàn toàn xe cộ xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.00`) có mask và box ôm sát vật thể. Không có lỗi thiếu nhãn.
- Cần cải thiện kịch bản: Đảm bảo toàn bộ thân xe buýt nằm trong lòng đường, không vắt đuôi lên vỉa hè trái; giữ cự ly 10–12 m; bổ sung xe con, người đi bộ phụ và hạt mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh ngã tư có đèn tín hiệu giao thông ban đêm (đèn đỏ sáng ở phía phải và trái), có vạch dừng và vũng phản quang nhẹ trên mặt đường nhưng gần như không thấy mưa rơi. Xe buýt (`bus #1`) nằm ngang giữa ngã tư; `person #3` đi ngang trước cửa xe buýt theo góc nghiêng thẳng. Dù ở ngã tư lớn nhưng không có chiếc xe con nào xuất hiện.
- Nhận xét nhãn: `bus #1` (`vis=0.988`) và `person #3` (`vis=1.00`, box khá hẹp `[501, 210, 27, 126]` do góc người đi nghiêng) được gán nhãn chuẩn, sát đối tượng. Không sót nhãn.
- Cần cải thiện kịch bản: Thêm các xe con dừng chờ đèn đỏ hoặc di chuyển qua ngã tư, thêm người đi bộ qua đường, và làm rõ hạt mưa rơi + sương mù.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu vượt/đường sắt trên cao vào ban đêm. Phần đầu xe buýt (`bus #1`) đâm sát/lấn vào trụ bê tông lớn bên phải, còn gương chiếu hậu bên phải xuyên/ló qua bên phải trụ cầu rất phi thực tế. `person #3` đi ngang trước đầu xe buýt. Mặt đường lộ vân ô vuông khi phản chiếu ánh sáng, không thấy hạt mưa rơi (mái cầu cũng che mưa), không có xe con khác.
- Nhận xét nhãn: Do gương chiếu hậu của xe buýt ló ra ở mép phải sau trụ cầu, bounding box của `bus #1` (`[150, 63, 594, 258]`, `vis=0.986`) trùm ngang qua cả phần trụ bê tông chắn phía trước. `person #3` (`vis=1.00`) gán chuẩn.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm với trụ cầu vượt trước khi đặt xe buýt để không xảy ra cảnh đâm/xuyên trụ cầu; bổ sung xe con, người đi bộ khác và hiệu ứng mưa ở vùng ngoài gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Khung cảnh ngã tư gần cầu vượt thép ban đêm; xe buýt (`bus #1`) chắn ngang giữa ngã tư, `person #3` đi trước đuôi xe buýt. Điểm tốt là phía sau bên trái đuôi xe buýt có chiếc sedan xanh đậm (`car #4`) bật đèn pha bị che mất nửa thân sau — rất đúng ý đồ xe buýt chắn tầm nhìn của S-01. Ngoài ra có ánh đèn xe khác (`car #2`) hắt nhẹ từ gầm xe buýt. Tuy nhiên vẫn thiếu hạt mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, bị đuôi bus che gần nửa xe) đều gán nhãn rất tốt. Ngược lại **`car #2` có `vis=0.001`, `px=9`, box `[307, 294, 6, 2]`** (chỉ 6×2 pixel kẹp cạnh chân `person #3`) — hoàn toàn là nhãn rác/nhiễu cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visible_pixels < 200` hoặc `visibility < 0.05` để loại `car #2`; giữ nguyên các ca che khuất vừa phải như `car #4`; tăng hiệu ứng mưa rơi và thêm người đi bộ phụ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục lỗi spawn **bên trong hầm đường bộ** (trần bê tông, đèn tuýp trắng, tường gạch men trắng bên phải, cột bê tông lớn bên trái) — hoàn toàn sai điều kiện "đêm mưa ngoài trời" của S-01. Đuôi xe buýt (`bus #1`) bị cột bê tông bên trái cắt khuất/va chạm mất phần đuôi xe. `person #3` đi bộ trước đầu xe buýt; không có xe con nào khác trong cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.862` do bị cột hầm che phần đuôi trái) và `person #3` (`vis=1.00`) có mask và box đúng phần nhìn thấy. Không bỏ sót đối tượng.
- Cần cải thiện kịch bản: Loại bỏ hoàn toàn các waypoint trong hầm đường bộ khỏi bộ sinh kịch bản S-01 và thêm kiểm tra va chạm với cột hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt thép ban đêm; bánh trước xe buýt (`bus #1`) leo hẳn lên vỉa hè bên phải sát mặt tiền cửa kính tòa nhà gạch đỏ, thân xe chắn ngang cả đường. `person #3` đi ngang trước thân xe buýt. Đường vắng hoàn toàn không có xe con hay người đi bộ khác; mặt đường ẩm nhưng không thấy mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.984`) và `person #3` (`vis=1.00`) có box và mask chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm gọn trong lòng đường, không trèo lên vỉa hè; bổ sung xe con phía trước/xung quanh, thêm người đi bộ đa dạng và tăng mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi spawn **phi vật lý nghiêm trọng** trong hầm đường bộ: một cột bê tông to của hầm đâm xuyên thẳng qua chính giữa thân xe buýt (`bus #1`), chia cắt thân xe thành hai nửa trái–phải. Ngoài ra `person #3` đứng ngay sát mảng tối của cột hầm nên bị tối sầm, rất khó thấy bằng mắt thường; bối cảnh trong hầm cũng không thể hiện được đêm mưa ngoài trời theo S-01.
- Nhận xét nhãn: Do bị cột hầm che chính giữa, `bus #1` chỉ còn `vis=0.66`, nhưng bounding box vẫn là một khung lớn `[109, 59, 628, 274]` trùm qua cả khối cột bê tông ở giữa. `person #3` (`vis=1.00`) đúng vị trí nhưng độ tương phản với nền quá thấp.
- Cần cải thiện kịch bản: Cấm spawn trong hầm đường bộ và bắt buộc chạy collision check với mọi vật thể tĩnh trước khi ghi frame; loại bỏ frame lỗi xuyên cột này khỏi dữ liệu huấn luyện.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư ban đêm có vạch kẻ người đi bộ (zebra crossing) và vạch dừng — rất hợp ngữ cảnh người băng qua đường, ánh sáng tối tự nhiên nhưng vẫn hầu như không thấy hạt mưa. Xe buýt (`bus #1`) nằm ngang ngay phía sau vạch qua đường, `person #3` bước sát mép trên vạch qua đường trước mũi xe buýt. Có 1 xe con đỏ (`car #6`) bị đầu xe buýt che nửa thân sau bên phải (ca che khuất hợp lý) và 1 xe (`car #2`) ẩn phía sau đuôi xe buýt hắt ánh đèn đỏ nhẹ.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.457`) gán nhãn rất chuẩn và giá trị. Tuy nhiên **`car #2` có `vis=0.002`, `px=7`, box `[294, 283, 3, 3]`** (chỉ 3×3 pixel sát lốp sau xe buýt) — cần phải lọc bỏ hoàn toàn vì không có giá trị thị giác.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn siêu nhỏ (`px < 200` hoặc `vis < 0.05` như `car #2`); giữ bối cảnh vạch qua đường như frame này nhưng thêm người đi bộ (kể cả người khuất sau xe buýt), thêm xe và làm rõ hạt mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Khung cảnh dưới gầm cầu vượt thép ban đêm; xe buýt (`bus #1`) chắn ngang lòng đường và bánh trước leo lên vỉa hè bên phải. `person #3` đi ngang trước thân xe buýt. Phía xa tít trên đường thẳng bên trái dưới gầm cầu có một đốm nhỏ xíu (`car #4`). Mặt đường lộ vân ô vuông lặp lại, gần như không thấy mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=1.00`) chuẩn. Tuy nhiên **`car #4` (`vis=1.0`, `px=27`, box `[113, 230, 9, 4]` — chỉ 9×4 pixel)** nằm quá xa đến mức mắt thường gần như chỉ thấy 1 vệt chấm xanh mờ, dưới ngưỡng kích thước tối thiểu để học/đánh giá detector nên cần lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng bộ lọc kích thước tối thiểu (ví dụ `min(w, h) >= 12–15 px` hoặc `visible_pixels >= 200`) cho nhãn ở xa; giữ bánh trước xe buýt không leo vỉa hè; sửa texture ô vuông mặt đường và tăng mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bối cảnh đoạn dốc ra vào hầm/tường chắn có mảng tường tối lớn bên trái che khuất toàn bộ phần đuôi xe buýt (`bus #1`) và làm nửa trái khung hình tối đen. Đầu xe buýt sát tường chắn bê tông bên phải. `person #3` đứng sát mép tường tối bên trái nên người bị tối chìm vào nền, rất khó nhìn thấy bằng mắt thường. Đường vắng xe con, mặt đường chỉ hơi ẩm và không thấy mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.797` do tường bên trái che mất ~20% đuôi xe) và `person #3` (`vis=1.00`) có mask và box bám sát phần nhìn thấy, nhưng `person #3` tương phản quá thấp với nền tường tối. Không sót nhãn nào khác.
- Cần cải thiện kịch bản: Không đặt camera ở góc bị vách tường sát bên che mất một phần lớn khung hình; đảm bảo ánh sáng đèn đường/đèn pha chiếu tới người đi bộ; bổ sung xe con và hiệu ứng mưa ngoài trời.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố ban đêm trước tòa nhà chung cư bên phải; xe buýt (`bus #1`) nằm ngang chắn gần hết hai làn, đầu xe sát mép vỉa hè phải. Điểm tích cực là có **2 người đi bộ**: `person #3` đi ngang trước đầu xe buýt và `person #29` (mặc áo sơ mi kẻ caro, quần dài) đứng trên vỉa hè ở mép phải khung hình. Tuy nhiên vẫn không có xe con nào xuất hiện, mặt đường chỉ hơi ẩm nhẹ và thiếu mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=0.999`, box `[904, 207, 40, 92]`) đều có mask và box khớp sát. Không phát hiện vật thể bị bỏ sót.
- Cần cải thiện kịch bản: Khai thác nhân vật đa dạng như `person #29` cho tham gia băng qua đường hoặc xuất hiện từ phía sau xe buýt thay vì đứng quay lưng trên vỉa hè; bổ sung xe con và làm rõ hạt mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu giao thông ban đêm (đèn xanh bên trái, đèn đỏ phía trên đầu xe buýt), mặt đường ẩm phản chiếu nhẹ dưới vệt đèn pha xe buýt nhưng không thấy hạt mưa rơi rõ. Xe buýt (`bus #1`) nằm ngang chắn đường, bánh trước sát mép vỉa hè phải; `person #3` đi ngang trước thân xe buýt. Dù là ngã tư lớn nhưng hoàn toàn không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.982`) và `person #3` (`vis=1.00`) có box và mask bám sát chính xác. Không sót đối tượng nào.
- Cần cải thiện kịch bản: Bổ sung các xe con chạy qua hoặc chờ đèn đỏ tại ngã tư, thêm người đi bộ phụ (bao gồm ca bị che khuất sau xe buýt), và tăng cường hiệu ứng mưa rơi + vũng nước.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đoạn đường có tường chắn bê tông bên phải (tương tự ảnh 02, 13, 15): đầu xe buýt (`bus #1`) hắt đèn pha thẳng vào tường bê tông phải, đuôi xe chạm sát mép vỉa hè trái. `person #3` đi ngang trước đầu xe buýt. Dưới gầm đuôi xe buýt lộ 2 bánh xe và ánh đèn đỏ của một xe con (`car #2`) bị xe buýt che khuất gần hết phía sau. Mặt đường có vân ô vuông nhẹ và không thấy hạt mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.00`) gán chuẩn. Riêng `car #2` có `vis=0.094`, `px=428`, box `[295, 278, 81, 11]` (cao chỉ 11 px dưới gầm đuôi bus): bị che hơn 90% thân xe nên không nhìn ra hình dáng xe rõ ràng, nên lọc bỏ theo ngưỡng visibility/chiều cao.
- Cần cải thiện kịch bản: Tránh lặp lại vị trí spawn sát tường chắn bê tông; lọc bỏ nhãn che khuất cực đoan như `car #2`; thay bằng xe con lộ phần đầu/thân hợp lý hơn, thêm người đi bộ phụ và tăng hạt mưa rơi.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Kịch bản lặp lại đơn điệu và sai lệch mật độ S-01:** Cả 30/30 ảnh đều dùng đúng một mẫu xe buýt nằm ngang vuông góc trước camera và lặp lại y nguyên một nhân vật người đi bộ chính (`person #3` mặc đồ kaki) với tư thế hầu như giống hệt nhau. Chỉ 2/30 ảnh (ảnh 16, 28) có thêm người thứ hai (đều đứng trên vỉa hè) và 21/30 ảnh không có chiếc xe con nào hiển thị (mặc dù metadata ghi có nhiều actor ẩn `null`), hoàn toàn thiếu mật độ "tối đa 40 xe, 20 người đi bộ" và "xe con phía trước" như S-01 mô tả; nhiều góc đường cũng bị lặp (đoạn tường chắn bê tông ở ảnh 02, 04, 13, 15, 30; trong hầm ở ảnh 08, 22, 24).
  2. **Lỗi spawn xuyên vật thể, leo vỉa hè và chọn sai môi trường (trong hầm):** Có 3 ảnh đặt kịch bản ngay trong hầm đường bộ (08, 22, 24) làm vô hiệu hóa điều kiện thời tiết đêm mưa ngoài trời. Nghiêm trọng hơn là lỗi không kiểm tra va chạm (collision): cây đâm xuyên đuôi xe buýt (ảnh 02), cột hầm đâm xuyên giữa thân xe buýt (ảnh 24), đầu/gương xe đâm vào trụ cầu (ảnh 20), hoặc xe buýt trèo lên vỉa hè/bãi cỏ và đâm sát tường chắn (ảnh 02, 04, 06, 07, 09, 10, 13, 14, 15, 18, 23, 26, 30).
  3. **Hiệu ứng mưa/sương chưa đạt và nhiễu nhãn bị che quá mức / quá nhỏ:** Dù kịch bản đặt mưa 42, sương 12 nhưng đa số ảnh chỉ có mặt đường hơi ẩm bóng đèn (và một số ảnh bị lộ ô vuông texture lặp trên mặt đường như 11, 12, 17, 20, 26, 30), gần như không thấy hạt mưa rơi hay sương mù giảm tầm nhìn. Về nhãn (`objects.json`), dù mask/box của `bus #1` và `person #3` bám sát, có tới 8 ảnh chứa nhãn `car` quá nhỏ ở xa (`27 px`, `9×4` ở ảnh 26) hoặc chỉ lộ dải gầm 2–18 px dưới gầm xe buýt (`vis` từ `0.001` đến `0.183` ở ảnh 05, 07, 08, 13, 21, 25, 30) gây nhiễu nếu đưa thẳng vào huấn luyện.
- Tình huống còn thiếu:
  - **Người đi bộ bị xe buýt che khuất một phần** (`visibility` khoảng `0.2–0.7`) rồi bất ngờ bước ló ra từ mũi hoặc đuôi xe buýt — trong 30 ảnh hiện tại `person #3` luôn đạt `visibility ≈ 1.00`, đứng hoàn toàn lộ thiên trước thân xe buýt nên chưa đánh giá/huấn luyện được ca khuất tầm nhìn nguy hiểm nhất.
  - **Đa dạng đối tượng và phương tiện:** Thiếu trẻ em, người cao tuổi, người mặc đồ tối/áo mưa/cầm ô ban đêm; thiếu xe máy/xe đạp, xe tải nhỏ, xe con phía trước bật đèn phanh rõ hoặc xe buýt đỗ dọc lề đường (góc `0°–45°`) thay vì chỉ chắn ngang `90°`.
  - **Mưa nặng hạt và điều kiện tầm nhìn xấu thực tế:** Thiếu hạt mưa rơi trên ảnh, vệt nước bắn từ bánh xe, ánh đèn pha lóa trên mặt đường ướt ban đêm.
- Đề xuất kịch bản cho lần chạy sau:
  - **Lọc waypoint & kiểm tra va chạm:** Chỉ chọn waypoint trên đường ngoài trời (loại trừ tunnel và đoạn dốc sát vách hầm), bật kiểm tra va chạm/ranh giới lòng đường (collision + sidewalk margin) để xe buýt không đâm xuyên cây, cột hay trèo vỉa hè.
  - **Điều chỉnh thời tiết & ánh sáng:** Giữ `sun_altitude = -8°` (hoặc thay đổi trong khoảng `-5°` đến `-12°`), tăng `rain` lên `70–85`, `fog_density` lên `25–40`, tăng vũng nước (`wetness`/`puddles`) và thêm hiệu ứng hạt mưa rơi rõ; sửa shader mặt đường để tránh lặp ô vuông.
  - **Đa dạng actor & động học kịch bản:** Randomize ngoại hình/chiều cao người đi bộ (gồm cả trẻ em, người mặc đồ tối), hướng đi (trái↔phải) và vị trí bắt đầu **từ phía sau mũi/đuôi xe buýt** để tạo chuỗi frame có độ che khuất tăng/giảm dần; thay đổi góc đỗ/chạy của xe buýt (`15°–90°`) trong khoảng `10–14 m`; ép mật độ phương tiện (`15–30` xe) và người (`8–15` người) thực sự xuất hiện trong vùng nhìn thấy của camera thay vì toàn bộ bị ẩn `null`.
  - **Hậu xử lý lọc nhãn:** Tự động lọc/gắn cờ ignore các nhãn có `visibility < 0.15` hoặc `visible_pixels < 200` hoặc `min(width, height) < 12` px để loại bỏ các dải gầm xe/chấm xe quá xa (như `car #2` ở ảnh 21, 25 hay `car #4` ở ảnh 26), đồng thời giữ lại các ca che khuất có hình khối rõ ràng như `car #17` (ảnh 13) hay `car #6` (ảnh 25).
