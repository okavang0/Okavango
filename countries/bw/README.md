# Botswana (`bw`)

> **Status:🟡 **researching** 
+ adapters shipped
> **Lead:** @0xClumzzy

Every fact on this page needs a source link. Unsourced lines get the `needs-source` label.

## 1. ID TYPE
# Botswana Legal & Administrative Identity Frameworks

Botswana operates a **single foundational identity architecture** managed by the **Department of Civil and National Registration (DCNR)** [1, 2]. Under this framework, a **Unique Identification Number (UID)** assigned at birth registration is retained as the citizen's **Omang number** at age 16 [3-5]. This foundational ID serves as the mandatory breeder document for all functional credentials, including passports, driver's licences, voter registrations, tax reporting, and banking services [1, 6, 7].

---

## Identity Credentials Overview Table

| ID Type | Issuing Authority & Legal Basis | Document Structure & Format | Checksum & Technical Specs | Official Links & Portals |
|---|---|---|---|---|
| **Omang (National ID)** | **Department of Civil and National Registration (DCNR)**, Ministry of Labour and Home Affairs [1, 2, 8]. <br> *Legal Basis:* **National Registration Act (Cap. 01:02)** [9]. Compulsory for all citizens aged 16+ [2, 9, 10]. | **Barcoded paper laminated card** displaying the bearer's **Unique Identification Number (UID)**, full name, age, sex, place of birth, and eye color [5, 11, 12]. Valid for **10 years** [10, 13, 14]. First issuance is free [14, 15]. | **Checksum:** Not specified in sources. <br> *Features:* Includes 1st-level (visible) and 2nd-level (machine-readable barcoded) security features verified via Automated Fingerprint Identification System (AFIS) [5, 16]. | [Embassy Omang Portal](https://www.botswanaembassy.org/page/national-identity-card-omang) [10, 17] <br> [Botswana Government Portal](http://www.gov.bw/) [17] |
| **Passport** | **Department of Immigration and Citizenship**, Ministry of Labour and Home Affairs [18]. <br> *Legal Basis:* Issued via **Form PP1 Rev** (first-time applicants) [18, 19] or **Form PP2** (renewals) [19]. Requires a valid Omang card for applicants over 16 [20]. | **Electronic Passport (e-Passport)** [21]. Form PP1 Rev collects personal details, parentage, photo certifications, and sworn declarations before a Commissioner of Oaths [18, 19]. | **Checksum:** Not specified in sources. <br> *Features:* Contains embedded electronic chip compliant with international traveler identification standards [21, 22]. | [Embassy Passports Portal](https://www.botswanaembassy.org/page/e-passport-application) [17] |
| **Driver's Licence** | **Department of Road Transport and Safety (DRTS)** [6, 23, 24]. <br> *Legal Basis:* **Road Traffic Act (Cap. 69:01, Sec. 4)** via application **Form DL 1** [23, 24]. | **Driving licence card** capturing Omang ID (citizens) or Passport No. (non-citizens) [23]. Categorized by classes (**A1, A, B, C1, C, EB, EC1, EC, F, H**), driver restrictions (0–3), vehicle restrictions (0–4), and **Professional Driving Permits (PrDP)** for passengers ("P"), goods ("G"), or hazardous cargo ("H") [23, 24]. | **Checksum:** Not specified in sources. | [Embassy Driver's Licence Portal](https://www.botswanaembassy.org/page/authentication-of-drivers-license) [17] |
| **Voter Registration Card** | **Independent Electoral Commission (IEC)** [25, 26]. <br> *Legal Basis:* **Electoral Act (Cap. 02:09, Sec. 54(b))** [25, 27]. | **Paper barcoded card** issued for each election cycle (5-year roll cycle) [25, 26]. Issued strictly upon presentation of a valid Omang card [25, 27]. Voters must present both their voter card and Omang at polling stations [25, 27]. | **Checksum:** Not specified in sources. | [IEC Voter Information](https://www.botswanaembassy.org/page/useful-links) [17] |
| **Residence Permit** | **Department of Immigration and Citizenship**, Ministry of Labour and Home Affairs [18, 28]. <br> *Legal Basis:* **Immigration Act (Cap. 25:02, Reg. 15)** via **Form 15** [28]. | Official application form collecting file numbers, passport details, arrival date, residency history, marital status, and criminal record declarations [28, 29]. | **Checksum:** Not specified in sources. | [Embassy Residence Permit Portal](https://www.botswanaembassy.org/page/residence-permit-application) [17] |
| **Tax ID & Banking ID** | **No standalone card**; managed via **BURS** (tax) and commercial banks / **Botswana Post & Smartswitch** (social payments) [6, 30, 31]. | **Uses the foundational Omang UID directly** [1, 6]. Mandatory for opening bank accounts, obtaining loans/credit, reporting to tax authorities, and accessing social safety net transfers (OAP, DPP, OVC) [6, 7, 30-32]. | **Checksum:** N/A (uses Omang UID). | [Botswana Government Portal](http://www.gov.bw/) [17] |

---

## 2. Verification provider

| Provider | Botswana Omang Check Type | Base Pricing | Free Sandbox / Tier | Data Storage Location | Official Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Didit** | Document-Only [1] | **\$0.33** (Full ID Check) [5, 14] | Yes (Free Sandbox) [17, 18] | EU-West (Default) / Local Optional [14, 20] | [Didit Docs](https://docs.didit.me/) [21] |
| **AttestID (Brimsage)** | Document-Only [6, 7] | **R2.53 (~BWP 2.12)** [24] | Yes (20 Free Checks) [6, 24] | SADC Region (Lesotho HQ) [27, 28] | [AttestID Docs](https://brimsage.co.ls/developer_documentation) [29] |
| **Smile ID** | Document & Govt DB (Pan-Africa) [8, 31] | Free Tier / Custom [8] | Yes [8, 9] | ZA-Johannesburg, NG-Lagos, KE-Nairobi [37] | [Smile ID Docs](https://docs.usesmileid.com/) [9] |
| **Dojah** | Document OCR / Pan-Africa [39, 40] | From **\$0.04** [39] | Yes [39] | NG-Lagos, EU-West [39] | [Dojah Docs](https://docs.dojah.io/) [43] |
| **Youverify** | KYC & AML [37] | Free Tier / Custom [37] | Yes [37] | NG-Lagos [39] | [VektorIndex Audit](https://www.vektorindex.com/compare/youverify-kyc-aml-nigeria-africa) [39] |
| **VerifyAfrica** | Document & Registry (54 Countries) [44, 45] | Quote / Demo [44] | Yes [44] | NDPR / GDPR Compliant [50] | [VerifyAfrica Docs](https://docs.verifyafrica.io/) [44] |

---
## 3. Payment rails
# Botswana Payment Rails & Regulatory Framework for Fintechs

---

### 1. Bank of Botswana Licensing & Payment Systems Legal Framework

* **National Clearance and Settlement Systems (NCSS) Act, 2003 & Oversight Policy**: Central bank supervision over national financial infrastructure is governed by the NCSS Act and the Bank of Botswana’s National Payments System Oversight Policy [1, 2]. Systemically Important Payment Systems (SIPS) are continuously monitored against international Committee on Payments and Market Infrastructures (CPMI) and IOSCO principles [2].
* **Electronic Payment Services (Amendment) Regulations, 2026 (Statutory Instrument No. 46 of 2026)**: Mandates that no entity may operate an electronic payment or money/value transfer service in Botswana without a Bank of Botswana license [3]. Regulated activities explicitly include [4]:
  * Issuance of payment instruments (cards, prepaid instruments, e-money, digital assets) [4].
  * Payment intermediation, aggregation, routing, bill payments, and merchant acquiring [4].
  * Provision of payment gateways, e-commerce platform integrations, mobile applications, websites, and **Application Programming Interfaces (APIs)** [4].
  * Digital payment solutions (tokens, QR codes, NFC, IoT payments, white-label backend infrastructure) [4].
  * Money/value transfer services, e-money issuance, and virtual assets [3, 4].
  * **Ownership & Governance**: Defines a **significant shareholder** as any person or entity holding **10% or more** of voting rights or shares in a payment service provider, and mandates fit-and-proper vetting for senior management [3, 4].
* **Bank of Botswana Regulatory Sandbox Guidelines**: Establishes a controlled testing framework for fintech startups and licensed financial institutions introducing novel digital financial services or unregulated business models [5, 6]:
  * **Scope & Objectives**: Focuses on driving financial inclusion, expanding access, and lowering transaction costs [5, 6].
  * **Key Entry Criteria**: Requires fit-and-proper leadership, a defined testing plan with parameters, an orderly winding-down exit plan, sufficient human/technical infrastructure, customer journey simulations, and AML/CFT/KYC risk controls [6].
  * **Administration**: Registered participants receive formal approval letters specifying testing parameters, reporting frequencies, and mandatory consumer protection safeguards [7].

---

### 2. Core National Payment Rails & Operational Mandates

```
                  +-----------------------------------+
                  |          Bank of Botswana         |
                  +-----------------------------------+
                                    |
          +-------------------------+-------------------------+
          |                                                   |
          v                                                   v
+-------------------+                               +-------------------+
|    BISS (RTGS)    |                               |    BACH (EFT)     |
| Real-time Gross   | <--- Net Settlement Window -- | 4 Daily Windows   |
| Settlement (BoB)  |                               | (12.72M in 2025)  |
+-------------------+                               +-------------------+
          |                                                   |
          +-------------------------+-------------------------+
                                    |
                                    v
                  +-----------------------------------+
                  |   Commercial Clearing Banks (BW)  |
                  | Mandated Crediting SLA: < 60 Min  |
                  +-----------------------------------+
```

#### Real-Time Gross Settlement (RTGS)
* **System**: **Botswana Interbank Settlement System (BISS)** [8].
* **Operator**: **Bank of Botswana** [1].
* **Function**: Executes continuous, real-time, gross settlements for high-value and time-critical interbank and customer transactions in central bank money [8-10].
* **Access**: Restricted to licensed commercial clearing banks and the central bank [1].
* **Daily Operating Schedule** [11]:
  * **07:45 – 08:00**: System start and central bank start-of-day processes [11].
  * **08:00 – 15:30**: Main settlement window open for customer (third-party) and interbank traffic [11].
  * **15:30 – 17:00**: Final cut-off window; third-party payments closed, interbank transactions only [11].
  * **17:00 – 17:30**: End-of-day processing [11].

#### Electronic Funds Transfer (EFT)
* **Clearing House**: **Botswana Automated Clearing House (BACH)** [12, 13].
* **Scale**: Cleared **12.72 million EFT transactions in 2025** [14, 15].
* **Enhanced 4-Window Clearing & Settlement**: Effective **1 February 2026**, Bank of Botswana expanded daily clearing sessions across BISS and BACH from 3 to **4 daily weekday windows (09:00, 12:00, 15:00, and 17:00)** to eliminate transaction backlogs and improve market liquidity [16, 17].
* **Mandatory Crediting SLA**: Commercial banks are legally required to credit customer accounts immediately upon settlement completion, and **no later than 60 minutes** after receiving cleared funds or settlement confirmation [18].

---

### 3. Mobile Money & Retail Digital Payments

Statistics Botswana reported **1.19 million mobile money subscriptions**, 3.18 million internet subscriptions, and 4.20 million mobile cellular connections in early 2025 [19, 20].

#### Primary Mobile Money Operators
* **Orange Money** (*Orange Botswana*; USSD `*145#`): Offers mobile wallet transfers, merchant payments via Orange Money Web Payment API, and wallet-linked prepaid Visa cards [14, 20-22].
* **MyZaka** (*Mascom*; USSD `*167#`): Provides mobile transfer services, bill pay, bank-to-wallet transfers, and MyZaka Visa cards [22, 23].
* **Smega** (*BTC*; USSD `*173#`): Mobile wallet platform enabling transfers, bill payments, and linked Visa card access [21-23].
* **Poso Money** (*Botswana Post*): Postal mobile wallet dedicated to bill payments and remittances [14, 20].

#### 2026 Mobile Wallet Fee Comparison Matrix [22]

| Fee Category | Orange Money (`*145#`) | MyZaka (`*167#`) | Smega (`*173#`) |
| :--- | :--- | :--- | :--- |
| **Send to Registered User** | P6.00 flat [22] | **P5.00 flat** [22] | P5.09 flat [22] |
| **Cash Out P100** | P6.00 [22] | P6.00 [22] | P6.11 [22] |
| **Cash Out P400** | P13.00 [22] | **P12.00** [22] | P13.23 [22] |
| **Cash Out P1,800** | **P42.00** [22] | P45.00 [22] | P46.82 [22] |
| **Cash Out P3,500** | **P69.00** [22] | P85.00 [22] | P93.64 [22] |

---

### 4. Card Switches, Clearing Houses & Recognized Operators

The Bank of Botswana explicitly licenses and oversight-recognizes key payment operators [13]:

* **VISA (VISA CEMEA Holdings Limited)**: Operates the national and international retail card network connecting card issuers and acquirers across Botswana [13].
* **SmartSwitch Botswana (Pty) Ltd**: Operates biometric smartcard technology servicing over 75,000 beneficiaries for government food aid and unbanked populations [13, 24].
* **Morofin (Pty) Ltd**: Licensed payment operator delivering service aggregation, merchant acquiring, collections, and e-commerce clearing infrastructure [13].
* **Botswana Automated Clearing House (BACH)**: Operates net clearing for electronic funds transfers and cheque processing [12, 13].
* **Centralised Securities Depository (CSD)**: Provides electronic entry systems linking stockbrokers and the Botswana Stock Exchange [13].
* **Omno**: Payment orchestration platform integrating cards (Visa/Mastercard), EFT transfers, and Orange Money pay-ins via unified REST API endpoints and webhooks [19, 25-27].

---

### 5. API Access for Developers & Open Banking

* **Direct Central Bank Infrastructure (BISS/BACH)**: Direct settlement access in BISS and BACH clearing cycles is legally restricted to licensed commercial banks [1, 13].
* **Mobile Money APIs**:
  * **Orange Money Web Payment API**: Provides direct REST API integration for merchant e-commerce checkouts [14, 20, 28].
  * **MyZaka Merchant Services**: Supports merchant API integration and bank-to-wallet API interfaces [23].
* **Payment Aggregators & Orchestrators**: Fintech developers connect to licensed aggregators (e.g., **Morofin**) or payment orchestrators (e.g., **Omno**) to process cards, bank transfers, and mobile money using webhooks and cascading routing rules [13, 19, 26].
* **Statutory Recognition**: The *Electronic Payment Services (Amendment) Regulations, 2026* formalize APIs, open banking protocols, digital tokens, and backend infrastructure as regulated payment services supervised by the central bank [4, 29].



---

## 4. Compliance 
## 5. Open questions

-
