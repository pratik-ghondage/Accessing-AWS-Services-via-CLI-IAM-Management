# Case Study: Accessing AWS Services via CLI — IAM Access Keys vs IAM Roles

## Introduction

In AWS, secure access to services is a critical responsibility. While AWS provides multiple ways to authenticate and authorize users, misusing credentials can lead to serious security risks.

In this case study, I practically explored:

- Why AWS CLI cannot access resources without credentials  
- How IAM users with access keys work in CLI  
- Why storing access keys in the .aws folder is not a best practice  
- How IAM Roles provide a secure and recommended approach for EC2 access  

This hands-on implementation compares IAM User Access Keys vs IAM Roles for EC2.

## Project Objective

- Understand AWS CLI authentication behavior  
- Demonstrate access using IAM User (Access Key & Secret Key)  
- Analyze security risks of local credential storage  
- Implement IAM Role-based access for EC2  
- Compare both approaches and identify best practices  

## Architecture Overview

![Myimage](./images/Archi.png)  
img 1

### Case 1: IAM User via Access Keys

EC2 Instance → AWS CLI → IAM User (Access Key + Secret Key) → S3

### Case 2: IAM Role for EC2 (Recommended)

EC2 Instance → IAM Role → Temporary Credentials → S3

## Prerequisites

- AWS Account  
- EC2 instance (Amazon Linux)  
- AWS CLI installed  
- Basic knowledge of IAM and EC2  

---

## Step-by-Step Implementation

### Step 1: EC2 Instance Creation

1. Created an EC2 instance named Roles_Practical  
2. Used Amazon Linux AMI  
3. Allowed SSH access (Port 22)  
4. Logged into EC2 via SSH  

```
ssh -i key.pem ec2-user@<public-ip>
```

![Myimage](./images/instance.png)

---

### Step 2: Trying AWS CLI Without Credentials

Executed the following command:

```
aws s3 ls
```

**Output:**

Unable to locate credentials.  
You can configure credentials by running “aws configure”.

![Myimage](./images/Aws_CLI.png)  

**Explanation:**

AWS CLI cannot access any AWS service without authentication.  
This confirms that credentials are mandatory for CLI access.

---

### Step 3: Creating IAM User with Limited Permissions

Created an IAM user named:

`s3fullAccess_user`

Attached policies:

- AmazonS3FullAccess  
- IAMReadOnlyAccess  

At this stage, CLI access was still not possible because IAM users do not automatically have access keys.

---

### Step 4: Creating Access Key for IAM User

**Steps:**

1. IAM → Users → s3fullAccess_user  
2. Security credentials tab  
3. Created Access Key  
4. Downloaded Access Key & Secret Access Key  

---

### Step 5: Configuring AWS CLI with Access Keys

Ran on EC2 instance:

```
aws configure
```

Entered:

- Access Key  
- Secret Access Key  
- Region (example: ap-south-1)  
- Output format (json)  

![Myimage](./images/roles_internal.png)  

---

### Step 6: Verifying .aws Folder Creation

Checked hidden files:

```
ls -a
```

**Output:**

`.aws`

Navigated inside:

```
cd .aws
ls
cat credentials
```

**Observation:**

- Access Key and Secret Key are stored in plain text  
- If this instance is compromised, credentials are exposed  

Security Risk Identified.

![Myimage](./images/verifing_folder.png)  


---

### Step 7: Accessing S3 Using IAM User Credentials

Executed:

```
aws s3 ls
```

**Result:**

Successfully listed S3 buckets.

Even after deleting the `.aws` folder:

- IAM user remains valid  
- But CLI access fails without credentials  

---

## Security Concern with Access Keys

- Credentials are long-term  
- Stored locally in .aws folder  
- Risk of accidental exposure (GitHub, logs, backups)  
- Not recommended for EC2-based access  

---

### Step 8: Creating IAM Role for EC2 (Best Practice)

Created an IAM Role:

- Role name: `s3_fullaccess_toec2`  
- Trusted entity: EC2  
- Permission attached: AmazonS3FullAccess  

![Myimage](./images/roles_internal.png)
---

### Step 9: Attaching IAM Role to EC2 Instance

**Steps:**

1. EC2 → Instances → Roles_Practical  
2. Actions → Security → Modify IAM Role  
3. Attached role: s3_fullaccess_toec2  
4. Saved changes  

  

---

### Step 10: Verifying Role-Based Access

Checked hidden files again:

```
ls -a
```

**Observation:**

No `.aws` folder created.

Executed:

```
aws s3 ls
```

**Result:**

S3 buckets listed successfully.

![Myimage](./images/Listen_succesful.png )  

---

## How IAM Roles Work Behind the Scenes

- AWS automatically provides temporary credentials  
- Credentials are rotated automatically  
- Retrieved securely via Instance Metadata Service (IMDS)  
- No local storage required  



### Comparison: Access Keys vs IAM Roles

| Feature | IAM User Access Keys | IAM Roles |
|-------|----------------------|-----------|
| Credential Type | Long-term | Temporary |
| Storage Location | .aws folder | No local storage |
| Rotation | Manual | Automatic |
| Security | Risky | Secure |
| Recommended for EC2 | No | Yes |

---

## Final Conclusion

This case study clearly shows that:

- AWS CLI cannot function without credentials  
- IAM User Access Keys work, but are not secure for EC2  
- .aws folder exposes sensitive credentials  
- IAM Roles are the safest and recommended approach  
- AWS best practice is:  

**Never store access keys on EC2 — use IAM Roles instead**


