---

# Terraform – Create an S3 Bucket

This repository contains Terraform configuration files that provision an **AWS S3 bucket**.  
The setup is minimal and requires updates **only in the `variables.tf` file** before deployment.

---

## 📌 Overview

- Creates an AWS S3 bucket using Terraform  
- Bucket name can be controlled through a variable  
- Region and tags are fully customizable  
- **Only the `variables.tf` file requires changes**

---

## 🔧 Required Changes (variables.tf)

Update the following variables based on your environment:

### 1. **AWS Region**

```hcl
variable "region" {
  description = "AWS region"
  type        = string
}
```

### 2. **Tags**

```hcl
variable "tags" {
  description = "Resource tags"
  type        = map(string)
}
```

### 3. **S3 Bucket Name**

This variable controls the bucket name (or prefix, depending on your main.tf logic).

```hcl
variable "s3-bucket" {
  default = "aws-s3-1234322312"
  type    = string
}
```

You may update the default value to match your naming standards.

---

## ▶️ How to Deploy

```bash
terraform init
terraform plan
terraform apply
```

---


