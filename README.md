# 🗄️ aws-dynamodb-data-warehouse
### Project 3 — The Data Warehouse | Cloud Computing

---

## 📋 Project Requirement

**Scenario:** An e-commerce company was struggling to manage customer data using Excel sheets. As their user base grew, they needed a robust, scalable, and secure Cloud Database to store user records reliably.

**Mission:**
- Set up a managed cloud database system
- Provision a **NoSQL Database (DynamoDB)**
- Create a table named **Interns** with columns: Name, Role, Email
- Manually insert dummy records to test data persistence
- **Bonus:** Connect to the database using a local Python script

**Tools:** AWS DynamoDB / SQL Workbench

---

## ✅ What I Did

### 1. Set Up AWS CLI & Configured Credentials
Configured the AWS CLI with IAM credentials to interact with DynamoDB programmatically:

```bash
aws configure list
```

Output confirmed:
- **access_key:** stored in shared-credentials-file
- **secret_key:** stored in shared-credentials-file
- **region:** `eu-north-1`

Verified identity using:
```bash
aws sts get-caller-identity
```
```json
{
  "UserId": "235527546535",
  "Account": "235527546535",
  "Arn": "arn:aws:iam::235527546535:root"
}
```

### 2. Created DynamoDB Table — `Interns`
- Navigated to **AWS DynamoDB Console → Tables → Create table**
- Table name: **`Interns`**
- **Partition key:** `Email` (String)
- Status: **Active**
- Region: **Europe (Stockholm) eu-north-1**
- Indexes: 0 | Replication Regions: 0 | Deletion protection: Off

### 3. Inserted Dummy Records
Manually inserted 2 records via the DynamoDB Console to test data persistence:

| Email | Name | Role |
|-------|------|------|
| alice@example.com | Alice | Data Analyst |
| john@example.com | John | Developer |

The **Explore Items** view confirmed: **Items returned: 2** (Scan on June 07, 2026, 20:14:40)

### 4. Bonus — Connected via Python Script
Wrote a `test.py` script using **boto3** to read data from DynamoDB programmatically:

```bash
python3 test.py
```

Output:
```
{'Role': 'Data Analyst', 'Name': 'Alice', 'Email': 'alice@example.com'}
{'Role': 'Developer', 'Email': 'john@example.com', 'Name': 'John'}
```

Data was successfully retrieved from DynamoDB using the AWS SDK for Python (boto3), confirming end-to-end connectivity.

---

## 🛠️ Tech Stack
- **Cloud Provider:** AWS
- **Service:** Amazon DynamoDB (NoSQL)
- **Region:** Europe (Stockholm) — eu-north-1
- **SDK:** boto3 (Python)
- **CLI:** AWS CLI with IAM credentials
- **Partition Key:** Email (String)
