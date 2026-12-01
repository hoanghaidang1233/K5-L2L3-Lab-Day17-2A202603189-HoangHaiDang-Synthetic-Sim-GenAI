# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Nhãn gán đúng vật, vị trí hướng của xe bus khá phi thực tế
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cần chỉnh hướng của xe bus cho thực tế hơn

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Nhãn gán đúng vật, vị trí hướng của xe bus phi thực tế (Đang bị lẫn với cây và hướng vào tường), xe đang bị chồng lên cây
- Nhận xét nhãn: Nhãn đúng vật, đúng class 
- Cần cải thiện kịch bản: Cần chỉnh hướng của xe bus cho thực tế hơn, cải thiện lỗi bị lẫn/chồng vật thể

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe bus nằm ngang giữa ngã tư, người đi giữa hai bánh xe, đường khô, không thấy mưa, không có xe khác; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class, box sát
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; tăng mưa cho thấy rõ, thêm xe qua lại cho đúng mật độ

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây che một phần đuôi xe bus, đuôi xe lấn lên vỉa hè, có xe con đỏ phía sau bên phải; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class, mask bus bị cắt đúng chỗ cây che
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; đặt xe bus nằm trong làn, không lấn vỉa hè

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe bus quá gần camera, bánh trước leo lên vỉa hè, thân xe nghiêng; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #4 chỉ là dải mỏng dưới gầm xe (vis 0.01) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; giữ khoảng cách bus 10–12 m, đặt bus sát mặt đường

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe bus nằm ngang đường khu dân cư, đường khô, không thấy mưa, không có xe con phía trước; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; thêm xe con phía trước như kịch bản, tăng độ ướt mặt đường

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bánh sau xe bus đè lên vỉa hè, có xe Tesla đỗ trên vỉa hè bên trái, đường có phản chiếu đèn; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #7 dưới gầm xe (vis 0.18) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; chỉnh vị trí bus và xe đỗ cho đúng làn đường

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm, đuôi xe bus xuyên vào cột bê tông, đầu xe chạm tường, trong hầm mà đường lại ướt như mưa; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #2 quá nhỏ (vis 0.03) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; bỏ vị trí trong hầm, cần sửa lỗi xe bus xuyên vật thể

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đầu xe bus lấn lên vỉa hè, gần chạm vào nhà, không thấy mưa; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe bus nằm ở đoạn đường cong, đầu xe đè lên bãi cỏ, người đi trước bánh sau; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; tránh đặt xe bus ở khúc cua

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe bus nằm ngang đường, chỉ có 1 người và 1 xe bus, không có xe nào khác; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; tăng mật độ xe và thêm người khuất sau xe bus như kịch bản

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe bus quá gần, chiếm gần hết khung hình, người đứng trước bánh sau; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; đặt bus xa hơn (10–12 m) như kịch bản

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đầu xe bus xuyên vào tường đá, đèn pha lóa trên tường, bánh sau lơ lửng; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #2 dưới gầm xe (vis 0.03) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang, sửa lỗi xe xuyên tường

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Có xe con đỏ phía sau bên phải bị cắt ở mép ảnh, xe bus nằm ngang đường, đường khô; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class, box xe đỏ sát
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; thêm mưa để thấy phản chiếu đèn xe trên đường

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đầu xe bus xuyên vào tường kè, người đứng kẹt giữa xe và tường; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang, sửa lỗi xe xuyên tường

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm 1 người phụ nữ đứng trên vỉa hè, đầu xe bus sát lề cỏ, không thấy mưa; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class, cả 2 người đều có nhãn
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; thêm nhiều frame có nhiều người như ảnh này

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe bus bị nghiêng, đuôi cao hơn đầu, bánh xe không chạm đất đều; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; đặt xe bus sát mặt đường cho thực tế hơn

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe bus gần, chiếm gần hết khung, ảnh khá sáng chưa giống ban đêm; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; giảm độ sáng cho giống đêm, thêm xe con phía trước

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe bus nằm giữa ngã tư có đèn đỏ, bánh xe như lơ lửng, đường khô; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; cho xe bus dừng ở vạch dừng, thêm xe chờ đèn

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới đường sắt trên cao, đầu xe bus xuyên vào trụ bê tông; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; sửa lỗi xe xuyên trụ, đổi vị trí ra đường thoáng để thấy mưa

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Có xe con màu tối bị đuôi xe bus che một phần, người đi trước đuôi xe; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #2 quá nhỏ (vis 0.00) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; giữ kiểu che khuất này, thêm ca người bị che một phần

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm, cột bê tông che đuôi xe bus, đầu xe chạm tường; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class, mask bus bị cắt đúng chỗ cột che
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; bỏ vị trí trong hầm vì không có mưa

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đầu xe bus chạm vào cửa kính của nhà bên phải, ảnh khá sáng; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang, giảm độ sáng cho đúng chập tối

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ xe ngầm, cột lớn xuyên qua giữa thân xe bus, người đứng trong bóng tối gần như không thấy; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; người vis 1.0 nhưng thực tế rất khó thấy
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; bỏ vị trí bãi đỗ ngầm, sửa lỗi xe xuyên cột

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất lô, có vạch qua đường, có xe đỏ sau đầu xe bus, gần đúng không khí chập tối; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #2 quá nhỏ (vis 0.00) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; dùng mức sáng này cho cả lô, cho người đi trên vạch qua đường

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh dưới cầu cạn, đầu xe bus chạm góc tường gạch; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #4 quá nhỏ (9×4 px) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang, đặt ở đường thoáng

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, khối nhà che đuôi xe bus, người đứng trong bóng tối gần như không thấy; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; người vis 1.0 nhưng thực tế rất khó thấy
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; giữ làm ca khó ánh sáng nhưng sửa lỗi xe bus kẹt giữa hai khối nhà

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có thêm 1 người đứng trên vỉa hè bên phải, bánh sau xe bus như lơ lửng; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class, cả 2 người đều có nhãn
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; thêm nhiều người đi bộ hơn, đặt bus sát mặt đường

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đầu xe bus sát cột đèn tín hiệu, lấn lên vỉa hè, đường khô; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang; dời xe bus khỏi cột đèn, thêm xe con phía trước

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đầu xe bus xuyên vào tường kè, đèn pha lóa trên tường; hướng xe bus phi thực tế (nằm vuông góc chắn ngang đường)
- Nhận xét nhãn: Nhãn đúng vật, đúng class; car #2 dưới gầm xe (vis 0.09) nên lọc
- Cần cải thiện kịch bản: Cho xe bus chạy/đỗ dọc theo làn thay vì nằm ngang, sửa lỗi xe xuyên tường

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: Xe bus đặt phi thực tế (cả 30 ảnh đều nằm vuông góc chắn ngang đường, xuyên tường/cột, lơ lửng); không thấy mưa, ảnh sáng chưa giống đêm, có cảnh trong hầm; ít đa dạng (cùng 1 mẫu người, gần như không có xe khác)
- Tình huống còn thiếu: Người khuất sau xe bus rồi ló ra, trẻ em, nhiều người cùng băng qua, mưa to có vũng nước, xe chạy ra từ sau xe bus
- Đề xuất kịch bản cho lần chạy sau: Sửa kịch bản S-01: bỏ yêu cầu bus "nằm gần như ngang đường", thay bằng bus chạy/đỗ dọc theo làn (cho phép chéo khi rẽ) và kiểm tra va chạm, tăng mưa và giảm độ sáng, bỏ vị trí trong hầm, thêm nhiều mẫu người và xe, lọc nhãn vis < 0.2 hoặc nhỏ hơn 20 px
