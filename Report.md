<div align="center">

# **MÔ HÌNH HÓA VÀ TỐI ƯU CHIẾN LƯỢC XÉT NGHIỆM TRONG BÀI TOÁN PHÁT HIỆN NGƯỜI NHIỄM BỆNH**

## Đặng Lê Anh Khôi

<br>
<div align="left">

# **I/ Dẫn nhập**
### Tháng 12 năm 2019, các trường hợp viêm phổi chưa rõ nguyên nhân đầu tiên được ghi nhận tại thành phố Vũ Hán, tỉnh Hồ Bắc, Trung Quốc. Sau đó, tác nhân gây bệnh được xác định là virus SARS-CoV-2, nguyên nhân gây ra bệnh COVID-19 [1]. Trước tốc độ lây lan nhanh chóng của dịch bệnh trên phạm vi toàn cầu, ngày 30 tháng 1 năm 2020, Tổ chức Y tế Thế giới (WHO) đã tuyên bố COVID-19 là Tình trạng Khẩn cấp về Sức khỏe Cộng đồng gây Quan ngại Quốc tế (PHEIC) [2].

### Tại Việt Nam, các trường hợp nhiễm COVID-19 đầu tiên được xác nhận trong khoảng thời gian từ ngày 23 đến ngày 29 tháng 1 năm 2020. Số ca mắc sau đó tiếp tục gia tăng, đạt 270 trường hợp sau 100 ngày kể từ thời điểm ghi nhận ca bệnh đầu tiên [3]. 

### Trước nguy cơ dịch lây lan rộng, việc truy vết và phát hiện sớm các ca nhiễm là cần thiết để tiến hành cách ly và kiểm soát dịch. Nhưng trong thực tế, khi cần xét nghiệm một quy mô lớn dân số, phương pháp xét nghiệm riêng lẻ từng cá nhân gây tốn kém về mặt thời gian, sinh phẩm, thiết bị và nhân lực. Do đó, khi nguồn lực y tế có hạn, việc nghiên cứu và phát triển các chiến lược xét nghiệm hiệu quả hơn là một vấn đề cấp thiết và thực tiễn.

### Một trong những hướng tiếp cận tiêu biểu là “xét nghiệm gộp mẫu” (group testing), trong đó nhiều mẫu được phối hợp và xét nghiệm chung. Nếu 1 nhóm mẫu cho kết quả âm tính thì có nghĩa là các mẫu trong nhóm đều âm tính, nếu 1 nhóm mẫu dương tính thì có ít nhất 1 mẫu dương tính.

### Bài nghiên cứu này tập trung tìm hiểu và phân tích các chiến lược xét nghiệm gộp, đồng thời đánh giá hiệu quả của chúng thông qua mô hình hóa và phân tích thuật toán nhằm tối ưu hóa tổng số xét nghiệm cần thực hiện.


<br>

# **II/ Một số chiến lược cho bài toán xét nghiệm**

## **II.1. Các giả thiết cơ bản**

### Giả sử có $N$ người cần được xét nghiệm. Mỗi người có thể bị nhiễm hoặc không bị nhiễm bệnh. 
 
### Một xét nghiệm gộp thực hiện dựa trên một nhóm mẫu sẽ cho kết quả: 
* ### Âm tính nếu tất cả các cá nhân trong nhóm đều không nhiễm bệnh. 
* ### Dương tính nếu có ít nhất một cá nhân trong nhóm bị nhiễm. 



## **II.2. Chiến lược ngây thơ**
### Chiến lược ngây thơ tiếp cận vấn đề theo cách đơn giản nhất. Chiến lược này phải biểu rằng: để xác định người bị nhiễm bệnh trong một tập thể, cần xét nghiệm tất cả các cá nhân một cách độc lập.

### **II.2.1. Mô hình toán**
### Gọi $N$ là số người cần được xét nghiệm, $T$ là số lần xét nghiệm, với $N,T  \in \mathbb{Z}^+$.

### Khi đó, để xét nghiệm $N$ người ta cần $N$ lần xét nghiệm. 
### Hay $T = N$.

### **II.2.2 Thuật toán**
### 1 người khi được xét nghiệm sẽ có 2 trạng thái: âm tính (không bị nhiễm bệnh) và dương tính (bị nhiễm bệnh). Ta sẽ biểu diễn 2 trạng thái này bằng 2 số: 0,1. Trong đó, 0 tương ứng với kết quả âm tính, và 1 tương ứng với kết quả dương tính.
### Ta sẽ dùng thuật toán vét cạn (Brute Force) để mô phỏng cách chiến lược ngây thơ hoạt động. 
### Logic của thuật toán: Thuật toán sẽ kiểm tra trạng thái của từng người. Nếu trạng thái hiện tại bằng 0, thuật toán sẽ bỏ qua và kiểm tra vị trí tiếp theo. Nếu trạng thái hiện tại bằng 1, thuật toán sẽ ghi nhận và kiểm tra vị trí tiếp theo.
### *[Xem phần đoạn mã code của thuật toán này ở **Phụ lục 1**]*, chưa có mã hihi.

### **II.2.3 Phân tích và đánh giá**
### Nhận thấy rằng chiến lược ngây thơ có nhiều điểm yếu. Chiến lược này có số lần xét nghiệm cao nhất có thể đạt được. Điều này trong thực tế có thể gây mất thời gian và công sức khi tiến hành xét nghiệm. Đối với các dịch bệnh mang tính lây lan cao, đặc biệt nguy hiểm đến sức khỏe con người thì việc khoanh vùng dịch bệnh nhanh chóng là cách có thể ngăn chặn sự lây nhiễm bùng phát trên quy mô lớn. 