
---

# 🛡️ Homomorphic Encryption Credit Scoring — BFV (Pyfhel)

A **privacy-preserving credit scoring system** using the **BFV homomorphic encryption scheme** (via Pyfhel).
The server computes a credit score **without ever seeing user financial data** — all values remain encrypted end-to-end.

This project demonstrates **real applied cryptography**, **secure architecture**, **cloud-ready deployment**, and **client–server HE workflows** — perfect for showcasing intermediate-to-advanced system design skills.

---

## 📘 Architecture (Full PDF)

➡️ **Download full technical architecture PDF:**
**`docs/architecture.pdf`**
(This includes system diagrams, threat model, parameters, HE math, data flow, and deployment topology.)

---

## 🧠 Core Idea

Clients encrypt their financial attributes locally using BFV:

* income (int)
* debt (int)
* utilization (scaled int, e.g., 45 = 0.45)

Server computes:

```
score = 300 + (income * 0.3) - (debt * 0.2) - (utilization * 500)
```

**All operations occur on ciphertexts.**
Server never sees plaintext, private keys, or raw data.

Client decrypts the final encrypted score.

---

## 🔐 Cryptography Parameters (BFV)

| Parameter           | Value                       |
| ------------------- | --------------------------- |
| Polynomial degree   | **4096**                    |
| Plain modulus t     | **2048**                    |
| Coeff modulus (qi)  | **[60, 40, 40, 60] bits**   |
| Scheme              | **BFV**                     |
| Scaling for weights | Fixed-point integer scaling |

These values strike a balance between:

* performance
* noise budget
* ciphertext size
* security (≈128-bit)

---

## 📂 Project Structure

```
he-credit-score/
│── client/
│   └── client.py
│── server/
│   └── app.py
│── docs/
│   └── architecture.pdf
│── Dockerfile
│── requirements.txt
│── README.md  ← you’re reading it
```

---

## 🚀 Quickstart

### 1. Install Requirements

```bash
pip install -r requirements.txt
```

### 2. Start Server

```bash
python server/app.py
```

Server runs on **[http://localhost:5000](http://localhost:5000)**

### 3. Run Client

```bash
python client/client.py 50000 20000 45
```

Expected decrypted output (approx):

```
Score ≈ 720
```

---

## 🧩 How It Works (Data Flow)

```
+---------+       Encrypt        +-----------+      HE Compute      +---------+
| Client  | -------------------> |  Server   | -------------------> | Client  |
| (owns   |   CT_income          | (stateless|   CT_score           | (decrypt|
|  keys)  |   CT_debt            |   compute)|                      |  score) |
+---------+   CT_util            +-----------+                       +---------+
```

Server sees **only ciphertexts**, never keys or raw data.

---

## 🔌 Server API

### `POST /score`

**Request JSON**

```json
{
  "context": "<hex>",
  "pk": "<hex>",
  "enc_data": {
    "income": "<hex>",
    "debt": "<hex>",
    "util": "<hex>"
  }
}
```

**Response JSON**

```json
{
  "enc_score": "<hex>"
}
```

---

## 🐳 Docker Deployment

### Build

```bash
docker build -t he-score-server .
```

### Run

```bash
docker run -p 5000:5000 he-score-server
```

---

## 🔒 Security Model (Short Version)

* **HE (BFV) ensures semantic security** — server learns nothing about user data.
* **Client holds private key only** — server cannot decrypt anything.
* **Server is stateless** — ideal for horizontal scaling.
* **TLS recommended** — avoid traffic analysis attacks.
* **No sensitive data at rest** — ciphertexts only.

Full threat analysis is in the PDF.

---

## 🧪 Test Example

Input:

```
income = 50000
debt = 20000
util = 45   (0.45)
```

Plaintext math:

```
300 + 50000*0.3 - 20000*0.2 - 45*500
= 300 + 15000 - 4000 - 22500
= 720
```

Decrypted homomorphic result ≈ **720** (integer scaled).

---
