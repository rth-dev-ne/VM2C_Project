<div align="center">

# **MÔ HÌNH HÓA VÀ TỐI ƯU CHIẾN LƯỢC XÉT NGHIỆM TRONG BÀI TOÁN PHÁT HIỆN NGƯỜI NHIỄM BỆNH**

## Đặng Lê Anh Khôi

<br>
<div align="left">

# **I/ Dẫn nhập**
### Trong các hệ thống y tế và kiểm soát dịch bệnh, việc xác định nhanh các cá thể nhiễm bệnh là một bài toán quan trọng. Tuy nhiên, phương pháp xét nghiệm từng cá thể riêng lẻ có thể tiêu tốn nhiều thời gian và chi phí, đặc biệt trong bối cảnh quy mô dân số lớn.

### Bài toán xét nghiệm gộp (group testing) là một hướng tiếp cận trong đó nhiều mẫu được gộp lại và xét nghiệm đồng thời, nhằm giảm số lượng xét nghiệm cần thiết nhưng vẫn đảm bảo khả năng phát hiện các trường hợp nhiễm bệnh.

### Báo cáo này xây dựng mô hình toán học cho bài toán xét nghiệm gộp, đề xuất một số chiến lược xét nghiệm và đánh giá hiệu quả của các phương pháp dựa trên mô phỏng. Mục tiêu chính là phân tích số lượng xét nghiệm cần thiết trong các chiến lược khác nhau dưới những điều kiện xác suất nhiễm bệnh khác nhau.

### Bài toán được phát triển dựa trên một đề mô hình hóa toán học VM²C, với việc xây dựng và triển khai mô hình, thuật toán và mô phỏng được thực hiện độc lập bởi tác giả.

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