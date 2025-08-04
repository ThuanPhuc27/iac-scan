# Hướng dẫn Quét Bảo mật Cơ sở hạ tầng (IaC) với Snyk

## Mục đích
Hướng dẫn sử dụng Snyk CLI để quét và phát hiện lỗ hổng bảo mật trong các file cấu hình cơ sở hạ tầng (IaC) như AWS CloudFormation và Terraform, đồng thời xuất báo cáo HTML.

## Yêu cầu
- [Node.js](https://nodejs.org/) (v14 trở lên)
- [Snyk CLI](https://docs.snyk.io/snyk-cli/install-the-snyk-cli) (`npm install -g snyk`)
- [snyk-to-html](https://www.npmjs.com/package/snyk-to-html) (để xuất báo cáo HTML)
- Tài khoản [Snyk](https://snyk.io/) (để xác thực)
- File IaC (CloudFormation YAML/JSON hoặc Terraform HCL)

## Các bước thực hiện

### 1. Cài đặt công cụ
Cài đặt Snyk CLI và công cụ xuất báo cáo:
```bash
npm install -g snyk snyk-to-html
```

### 2. Xác thực Snyk
Đăng nhập để sử dụng Snyk CLI:
```bash
snyk auth
```
Mở liên kết được cung cấp trong trình duyệt để xác thực.

### 3. Quét file CloudFormation
Chuyển đến thư mục chứa file CloudFormation và quét:
```bash
cd /path/to/cloudformation
snyk iac test --json | snyk-to-html -o report.html
```

### 4. Quét file Terraform
Chuyển đến thư mục chứa file Terraform và quét:
```bash
cd /path/to/terraform
snyk iac test --json | snyk-to-html -o terraform-report.html
```

### 5. Xem báo cáo
Mở file HTML bằng trình duyệt:
```bash
# Windows
start report.html
# Mac
open report.html
# Linux
xdg-open report.html
```

## Giải thích kết quả
- **Critical/High**: Lỗ hổng nghiêm trọng, cần khắc phục ngay.
- **Medium/Low**: Cảnh báo bảo mật, xem xét tùy ngữ cảnh.
- **Ignored Issues**: Lỗ hổng bị bỏ qua (nếu có).


## Tùy chỉnh quét
- Quét thư mục cụ thể:
  ```bash
  snyk iac test ./path/to/files --json | snyk-to-html -o custom-report.html
  ```
- Bỏ qua lỗ hổng:
  ```bash
  snyk iac test --exclude='SNYK-CC-001,SNYK-CC-002'
  ```
- Sử dụng file `.snyk` để quản lý chính sách:
  ```yaml
  exclude:
    global:
      - SNYK-CC-001
  ```
