# 🏦 Temenos T24 – Quick Reference Guide

## 📌 What is T24?

**Temenos T24** is a real-time core banking system that manages banking operations like accounts, payments, loans, and customer data, with strong support for customization, integration, and batch processing.

### 🔹 Supported Banking Activities

* 💳 Account Management – Savings, Current Accounts
* 💸 Payments & Transfers – Local & International
* 🏦 Loans & Deposits – Retail & Corporate Lending
* 📊 Customer Data – KYC, Profiles, History
* 📅 Batch Processing (COB) – End-of-Day Processing
* 🌍 Multi-currency & Multi-country support

---

## 📦 Versions of T24

* Versions follow **Rxx format** → R10, R14, R18
* Older versions → **jBASE**
* Modern versions → **TAFJ (Java-based)**
* Latest → **Temenos Transact**

---

## ⚙️ Tech Stack

| Component            | Details                        |
| -------------------- | ------------------------------ |
| Database             | jBASE                          |
| Programming Language | jBC                            |
| Architecture         | Multi-tier (Client → App → DB) |
| Batch Processing     | COB                            |
| Integration          | APIs, OFS                      |

---

## 📖 Important Terminology

| Term         | Meaning                      |
| ------------ | ---------------------------- |
| TSA          | Temenos Service Architecture |
| TAFJ         | Java-based T24               |
| jBASE        | Legacy DB                    |
| EB.API       | Customization                |
| EB.JOB.LIST  | Batch jobs                   |
| EB.EOD.ERROR | COB errors                   |
| TSM          | Service Manager              |
| TCM          | Component Manager            |

---

## 🗄️ Important Tables

| Table           | Purpose          |
| --------------- | ---------------- |
| FBNK.CUSTOMER   | Customer details |
| FBNK.ACCOUNT    | Account details  |
| FBNK.STMT.ENTRY | Transactions     |
| EB.JOB.LIST     | Batch jobs       |
| EB.EOD.ERROR    | COB errors       |

---

## 💻 T24 Commands

```bash
# Batch Monitoring
LIST EB.JOB.LIST
LIST EB.JOB.TIMES
LIST EB.EOD.ERROR

# Failed Jobs
LIST EB.JOB.LIST WITH STATUS EQ FAILED

# Run Job
RUN EB.RUN <JOB_NAME>

# Locks
LIST-LOCKS
KILL <PORT>

# Logs
tail -f $TAFJ_HOME/logs/*.log
```

---

## ❗ Handling COB Errors (Interview Answer)

1. Check `EB.EOD.ERROR`
2. Verify job in `EB.JOB.LIST`
3. Check logs
4. Identify issue (data/lock/config)
5. Fix issue
6. Restart job
7. Validate completion
8. Share RCA

---

## 🧠 Key Concepts

| Component | Purpose       |
| --------- | ------------- |
| TSM       | COB execution |
| TSA       | APIs / OFS    |
| TCM       | Services      |
