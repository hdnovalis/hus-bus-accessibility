# Đi xe buýt đến HUS thuận tiện đến đâu?

Chào bạn~

Đây là dự án GIS đầu tiên của tôi
Nếu bạn là người mới bắt đầu học GIS, tôi hy vọng dự án này có thể trở thành một nguồn tài liệu tham khảo khi bạn thực hiện những đề tài tương tự
Nếu bạn là nhà nghiên cứu, giảng viên hoặc người có kinh nghiệm trong lĩnh vực GIS, tôi rất mong nhận được những ý kiến đóng góp và phản biện, đặc biệt về phương pháp nghiên cứu, cách xây dựng mô hình và diễn giải kết quả

Với kinh nghiệm còn hạn chế, tôi hiểu rằng dự án này vẫn còn nhiều điểm cần cải thiện. Tôi quyết định lưu lại dự án trên GitHub để ghi nhận quá trình học tập của bản thân, chia sẻ những kiến thức đã tích lũy được và có cơ hội nhìn lại sự tiến bộ của mình trong những dự án sau

Cảm ơn bạn đã dành thời gian ghé thăm dự án đầu tiên của tôi!!! ╰(*°▽°*)╯


Tôi cùng các bạn trong nhóm nghiên cứu hành trình đến Trường Đại học Khoa học Tự nhiên, Đại học Quốc gia Hà Nội (HUS) từ ba phường Thanh Xuân, Khương Đình và Đại Mỗ

Điều tôi muốn tìm hiểu là **từ cùng một nơi xuất phát, khi nào đi xe buýt đến trường nhanh hơn đi bộ và những phương tiện khác?** Để trả lời, tôi phải tính cả thời gian đi bộ ra trạm, chờ xe và đi từ trạm xuống đến cổng trường. Phần việc tôi phụ trách là xử lý dữ liệu không gian, tính toán theo ô lưới và xây dựng bản đồ trong QGIS

![Bản đồ khả năng tiếp cận HUS bằng xe buýt. Các ô đỏ đậm tập trung gần trường và dọc trục Nguyễn Trãi. Nhiều ô tại Đại Mỗ có màu xám.](maps/tiep-can-hus.jpg)

*Đỏ càng đậm, chỉ số tiếp cận Aᵢ càng cao. Màu xám đánh dấu những ô mà mô hình chưa tìm được hành trình buýt đi thẳng đáp ứng điều kiện nghiên cứu. Bản đồ nền © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)

## Kết quả chính

- Mô hình tìm được hành trình buýt đi thẳng đến HUS tại **910 trong 1.621 ô**. Tỷ lệ này đạt 93,2% ở Thanh Xuân, 71,6% ở Khương Đình và 34,9% ở Đại Mỗ. Các tỷ lệ tính theo số ô lưới, chưa cho biết bao nhiêu sinh viên được phục vụ
- Trong **895 ô có đủ kết quả cho cả ba phương tiện**, xe buýt nhanh hơn đi bộ ở **527 ô (58,9%)**. Thời gian trung bình ước tính từ cùng tập điểm xuất phát là 7,55 phút bằng xe máy, 24,51 phút bằng xe buýt và 30,38 phút đi bộ
- Trong 24,51 phút đi buýt, trung bình có 9,27 phút đi bộ và 6,39 phút chờ. Hai phần này chiếm khoảng **64% tổng thời gian**. Khi tìm cách rút ngắn hành trình, tôi sẽ ưu tiên kiểm tra đường đến trạm và thời gian chờ cùng với thời gian xe chạy

## Tôi đã đóng góp gì?

Nhóm cùng xây dựng đề tài, thu thập thông tin và phân tích kết quả. Dưới đây là phần công việc GIS của tôi, từ dữ liệu đầu vào đến bản đồ

1. **Xây dựng lưới phân tích.** Tôi chuyển dữ liệu về WGS 84 / UTM vùng 48 Bắc (EPSG:32648), tạo lưới 100 × 100 m và cắt theo ranh giới ba phường. Tôi giữ một mã riêng cho từng ô để nối các bảng kết quả
2. **Xác định hành trình đến trường.** Tôi xử lý mạng đường đi bộ và xe máy, kiểm tra chiều tuyến cùng thứ tự điểm đón, điểm xuống của xe buýt. Với mỗi ô, tôi chọn phương án buýt đi thẳng có thời gian quy đổi thấp nhất trong các phương án hợp lệ.
3. **Lập bản đồ tiếp cận Aᵢ.** Tôi gắn kết quả tính toán với ô lưới, phân thành năm nhóm theo phân vị và ký hiệu riêng những ô chưa tìm được hành trình
4. **Tính mức cung xe buýt Sᵢ.** Tôi tổng hợp 16 tuyến với 31 chiều tuyến phù hợp trong khung 07:00–18:30. Tôi gộp các vùng đệm điểm đón theo từng tuyến và chiều, sau đó tính phần diện tích mỗi ô được phục vụ để phân bổ năng lực cung ứng theo lịch
5. **Đối chiếu với khảo sát.** Tôi gắn phiếu vào lưới, tổng hợp lượt đi buýt theo ô, lập bản đồ đối chiếu và kiểm tra các trường hợp kết quả mô hình khác với lời khai của sinh viên

## Một trường hợp khiến tôi phải kiểm tra lại mô hình

Ở Đại Mỗ, sáu ô có sinh viên khai đi buýt nhưng chỉ số cung Sᵢ lại bằng 0. Khi đối chiếu từng ô, tôi thấy hai trong số đó vẫn có phương án đến trường bằng tuyến 27 trên bản đồ Aᵢ

Tôi kiểm tra lại cách đo khoảng cách của hai bản đồ. Khi tính Sᵢ, tôi dùng vùng đệm bán kính 400 m quanh điểm đón. Khi tìm hành trình cho Aᵢ, mô hình cho phép đi bộ tối đa 800 m theo mạng đường ở mỗi đầu hành trình. Vì vậy, một vị trí nằm ngoài vùng đệm vẫn có thể có đường đi bộ hợp lệ tới trạm

Điều này giải thích vì sao hai bản đồ có thể cho kết quả khác nhau. Để biết sinh viên thực sự đi tuyến nào, tôi vẫn cần xác minh điểm lên xe và việc chuyển tuyến. Từ lần kiểm tra này, tôi học được cách đọc lại điều kiện của từng phép tính trước khi diễn giải một vùng trống trên bản đồ

## Tôi học được những gì qua dự án

Phần tôi tiến bộ nhiều nhất là biết chọn công cụ trong **QGIS Processing Toolbox** theo câu hỏi cần giải quyết và kiểm tra kết quả sau mỗi bước

| Công cụ | Tôi dùng để làm gì? | Điều tôi cần kiểm tra |
| --- | --- | --- |
| Create grid, Clip | Tạo lưới và giới hạn vùng nghiên cứu | Ô ở rìa có thể nhỏ hơn 10.000 m² |
| Buffer | Tạo vùng phục vụ quanh điểm đón | Hệ tọa độ có đơn vị mét và đúng bán kính |
| Dissolve | Gộp vùng đệm chồng lên nhau | Giữ riêng từng mã tuyến và chiều để tránh tính trùng |
| Intersection | Cắt vùng phục vụ theo từng ô | Tính tỷ lệ phủ bằng diện tích thực của ô sau khi cắt |
| Join attributes by field value | Nối bảng thời gian, cung và khảo sát theo mã ô | Kiểm tra khóa nối, số dòng và các giá trị trống |
| Extract by expression | Tách các ô cần đối chiếu | Phân biệt ô chưa có phiếu với ô có phiếu nhưng không ghi nhận lượt buýt |

Tôi cũng học cách dùng **Field Calculator** để tính chỉ số, **Symbology** để phân lớp và **Print Layout** để trình bày chú giải, lưới tọa độ và ranh giới phường

## Cách đọc các chỉ số

- **Aᵢ** mô tả mức thuận tiện khi đến HUS bằng xe buýt. Mô hình dùng trọng số 1 cho thời gian trên xe, 2 cho đi bộ và 3 cho chờ xe. Khi so sánh số phút giữa các phương tiện, tôi dùng thời gian chưa nhân trọng số
- **Sᵢ** phản ánh năng lực phục vụ theo lịch và mức bao phủ tại ô. Số chỗ còn trống khi xe đến trạm chưa được đo
- **Dᵢ** là số lượt đi buýt do sinh viên trong mẫu khai báo, quy đổi theo ngày học
- **GAPᵢ = Sᵢ chuẩn hóa − Dᵢ chuẩn hóa.** Tôi chuẩn hóa Min–Max riêng từng đại lượng trên cùng 26 ô khảo sát. Có 17 ô GAP âm và 9 ô GAP dương. Dấu của GAP giúp chọn nơi cần tìm hiểu thêm, chưa đủ để kết luận nơi nào thiếu hoặc thừa xe

## Tự kiểm tra kết quả

Bạn có thể mở [bảng thời gian theo ô](data/thoi-gian-theo-o.csv) bằng Excel hoặc QGIS. Mỗi dòng tương ứng với một ô lưới. Các cột thời gian có đơn vị phút. Ô trống cho biết thiếu kết quả của phương tiện tương ứng

1. Lọc cột `du_ca_3_phuong_tien` bằng 1. Bảng còn 895 dòng
2. So sánh `buyt_phut_chua_nhan_trong_so` với `di_bo_phut` trên từng dòng. Có 527 dòng thời gian buýt nhỏ hơn thời gian đi bộ
3. Tính trung bình hai cột trên và `xe_may_phut` trong tập đã lọc. Cột `buyt_phut_quy_doi_Ai` chỉ phục vụ phân tích tiếp cận

Bảng này cho phép kiểm tra phần so sánh thời gian. Để dựng lại toàn bộ mô hình cần thêm mạng đường, lịch xe, dữ liệu khảo sát và quy trình xử lý chi tiết

## Hạn chế của dự án 

Nhóm có 33 phiếu gắn được vị trí, trong đó 23 người đi buýt. **24 trong 26 ô khảo sát chỉ có một người trả lời.** Ở những ô này, lựa chọn của một người quyết định toàn bộ cơ cấu phương tiện quan sát được. Tôi giữ trống GAP ở các ô chưa có phiếu và giới hạn nhận xét về mức sử dụng trong phạm vi mẫu

Nếu tiếp tục dự án, tôi sẽ ưu tiên ba việc

- Thu thêm nhiều phiếu trong cùng một ô ở cả ba phường và hỏi lý do sinh viên chưa chọn xe buýt.
- Thử lưới 200 × 200 m và thay đổi bán kính phục vụ để xem nhận xét nào còn đúng khi điều kiện tính thay đổi.
- Bổ sung hành trình chuyển tuyến và đối chiếu thời gian chờ ước tính với quan sát tại trạm

## Nguồn tài liệu tham khảo

- Mạng đường và nền bản đồ từ [OpenStreetMap](https://www.openstreetmap.org/copyright). Thông tin điểm dừng, lộ trình và vận hành được nhóm tổng hợp từ [Tìm Buýt](https://timbus.vn/), [Transerco](https://transerco.com.vn/) và [VinBus](https://vinbus.vn/)
- Tahmasbi, B. & Haghshenas, H. (2019). [Public transport accessibility measure based on weighted door to door travel time](https://doi.org/10.1016/j.compenvurbsys.2019.05.002). *Computers, Environment and Urban Systems*, 76, 163–177
- Peungnumsai, A. và cộng sự (2020). [A grid-based spatial analysis for detecting supply–demand gaps of public transports](https://doi.org/10.3390/su122410382). *Sustainability*, 12(24), 10382




**Tôi hy vọng một ngày nào đó, khi quay lại đọc dự án này, tôi sẽ nhận ra mình đã tiến bộ đến mức nào kể từ những bước đi đầu tiên** 
