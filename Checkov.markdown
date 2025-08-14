# BÁO CÁO KIỂM TRA BẢO MẬT IaC VỚI CHECKOV

**Ngày thực hiện:** [DD/MM/YYYY]  
**Môi trường:** AWS/Azure/GCP (vui lòng điền cụ thể môi trường được kiểm tra)  
**Công cụ:** Checkov ([vui lòng điền phiên bản cụ thể, ví dụ: 3.2.1])

## 1. Tổng quan
Checkov được sử dụng để quét tự động các file Terraform (*.tf/tf.json) nhằm phát hiện các lỗ hổng bảo mật, cấu hình sai và vi phạm best practices.


## 2. Phương pháp thực hiện

### 2.1. Quy trình scan
Quy trình kiểm tra bảo mật IaC được thực hiện như sau:

1. **Tạo Terraform Plan:**
   ```sh
   terraform init
   terraform plan -out tf.plan
   terraform show -json tf.plan | jq '.' > tf.json
   ```

2. **Chạy Checkov:**
   ```sh
   checkov -f tf.json --output-file report.csv --output csv
   ```

### 2.2. Phạm vi kiểm tra
Checkov tập trung vào các khía cạnh sau:

- **Bảo mật:**  
  - Kiểm tra mã hóa dữ liệu (encryption).  
  - Quản lý khóa (key management).  
  - Chính sách IAM (Identity and Access Management).  

- **Tuân thủ:**  
  - Đánh giá theo CIS Benchmark.  
  - Tuân thủ AWS/GCP/Azure Best Practices (tùy thuộc vào môi trường).  

- **Cấu hình mạng:**  
  - Security Groups (nhóm bảo mật).  
  - Network Access Control Lists (NACLs).  
  - Kiểm tra quyền truy cập công khai (Public Access).  
