# Botswana (`bw`)

The detailed KYC and payment provider baseline is pending. Follow [#74](https://github.com/okavang0/Okavango/issues/74) and reuse any existing drafts. See the [country README](README.md) for current research. No provider coverage or sandbox availability has been established in this file.

## Botswana KYC / ID verification providers

### **Executive Overview & Government Database Status in Botswana**

For identity verification covering the **Botswana National Identity Card (Omang)**, direct government ID database checks are **currently unavailable** across providers with explicit Botswana integration data (such as Didit and AttestID) [1-3]. Consequently, verification in Botswana relies primarily on **document-only workflows** (capturing front and back photos, OCR field extraction, liveness testing, and 1:1 facial matching) [4-7]. Smile ID and VerifyAfrica provide pan-African coverage, with Smile ID connecting to government ID databases across 30+ African countries generally [8-10].

---

### **Detailed Provider Breakdown**

#### **1. Didit**

* **Omang Verification Type:** **Document-only** (0 government database checks connected for Botswana as of late 2026) [1, 2, 11]. Requires capturing both the front and back of the Omang identity card [5, 12].
* **Supported Checks:**
  
  * ID document verification (reads Omang front/back, Passport, and Driver's Licence) [5, 13].
  * NFC chip reading (supported for Botswana Passports) [2, 5].
  * Passive liveness detection and 1:1 face match [1, 14].
  * Device & IP analysis, location verification, and phone verification [14-16].
  * AML screening against 1,300+ global lists and 11 local Botswana watchlists (including the Botswana National Assembly, Botswana Defense Force, High Commission in New Delhi, Ministry of Finance, Ministry of Health, and NBFIRA) [1, 16].
  * Company registry checks in Botswana (\$2.00 company details, \$5.00 shareholders, \$9.00 beneficial owners) [16].
* **Sandbox:** **Free sandbox** with daily allowances per application upon registration [17, 18].
* **Pricing:** **\$0.33 per full ID check** (\$0.15 document-only, \$0.10 passive liveness, \$0.05 1:1 face match, \$0.03 device & IP analysis) [5, 14]. AML screening is a \$0.20 optional add-on [14, 19].
* **Data Storage Location:** Processed in the EU by default under GDPR; local data processing is available for enterprise clients via sales [14, 20].
* **Official Documentation Links:** [Didit Developer Docs](https://docs.didit.me/) [21], [Didit API Reference](https://docs.didit.me/api-reference) [21], and [Didit Botswana Overview](https://didit.me/solutions/countries/botswana/) [11].

#### **2. AttestID (by Brimsage)**

* **Omang Verification Type:** **Document-only** [6, 7]. Photographs both front and back of the Omang, extracts printed fields, cross-validates the back against the front for tampering, and matches the ID photo against a live selfie [6, 7, 22].
* **Supported Checks:** Front & back Omang OCR, passport MRZ validation (ICAO 9303 standard), back-to-front match validation, selfie passive liveness detection, 1:1 biometric face matching, and cross-company fraud screening [6, 22, 23].
* **Sandbox:** Immediate sandbox API keys issued upon registration, including **20 free verifications** with no credit card required [6, 24, 25].
* **Pricing:** Starts at **R2.53 per successful verification** (~**BWP 2.12**; VAT included) on the Starter plan with no setup fees or monthly minimums [7, 24, 26].
* **Data Storage Location:** Developed and hosted within the SADC region (headquartered in Maseru, Lesotho) [27, 28].
* **Official Documentation Links:** [AttestID Developer Docs](https://brimsage.co.ls/developer_documentation) [29], [AttestID Setup Guide](https://brimsage.co.ls/developer_documentation/setup-guide) [30], and [AttestID Botswana Page](https://brimsage.co.ls/kyc/botswana) [27].

#### **3. Smile ID (Smile Identity)**

* **Omang Verification Type:** Supports onboarding for 5 ID types in Botswana (National ID/Omang, Driver's License, Passport, Resident ID, and Travel Documents) [31-33]. Includes government ID database access across 30+ African countries generally [8].
* **Supported Checks:** SmartSelfie™ biometric liveness detection and 1:1 face matching (99.8% accuracy on African faces), OCR document extraction (96% accuracy), duplicate account prevention (Smile Secure), and global AML screening (1,100+ lists) [8, 31, 34-36].
* **Sandbox:** Developer portal and free sandbox tier available [8, 9].
* **Pricing:** **Free tier available**; volume custom pricing [8].
* **Data Storage Location:** Regional African data hosting options include **ZA-Johannesburg**, **NG-Lagos**, and **KE-Nairobi** [37].
* **Official Documentation Links:** [Smile ID Developer Docs](https://docs.usesmileid.com/) [9, 38], [Smile ID Botswana Compliance](https://smile.id/countries/botswana) [9, 34], and [VektorIndex Smile ID Audit](https://www.vektorindex.com/compare/smile-identity-kyc-africa-verification) [37].

#### **4. Dojah**

* **Omang Verification Type:** Pan-African identity and document verification API (covers 3,000+ document types across 150+ countries) [39, 40].
* **Supported Checks:** Document OCR, liveness testing, biometric facial matching, AML watchlist screening, address verification, device/IP analysis, and no-code onboarding widgets [40, 41].
* **Sandbox:** **Free tier / trial available** [39, 42].
* **Pricing:** Starts from **\$0.04 per verification** [39].
* **Data Storage Location:** **NG-Lagos** and **EU-West** [39].
* **Official Documentation Links:** [Dojah Developer Docs](https://docs.dojah.io/) [43] and [VektorIndex Dojah Audit](https://www.vektorindex.com/compare/dojah-identity-verification-africa) [39].

#### **5. Youverify**

* **Omang Verification Type:** West Africa / Nigeria-focused identity verification and AML platform [37].
* **Supported Checks:** KYC document checks, 1:1 biometric liveness, and global sanction screening (OFAC, UN, EU, HMT) [37].
* **Sandbox & Pricing:** **Free tier available**; volume pricing [37].
* **Data Storage Location:** **NG-Lagos** [39].
* **Official Documentation Links:** [VektorIndex Youverify Audit](https://www.vektorindex.com/compare/youverify-kyc-aml-nigeria-africa) [39].

#### **6. VerifyAfrica (verify.africa)**

* **Omang Verification Type:** Pan-African AI-driven identity verification engine covering all 54 African countries [44]. Coverage depth varies between direct registry checks and document-level verification depending on the market [45].
* **Supported Checks:** Multi-document OCR extraction, MRZ & barcode parsing, AI tamper detection, liveness testing, registry verification where available, and AML/sanctions screening [46-49].
* **Sandbox & Pricing:** Developer sandbox API available; custom demo and pricing upon request [44, 49].
* **Data Storage Location:** Images discarded by default; extracted data stored on NDPR and GDPR compliant infrastructure [50].
* **Official Documentation Links:** [VerifyAfrica Developer Docs](https://docs.verifyafrica.io/) [44, 49] and [VerifyAfrica Features](https://verifyafrica.io/features) [44].

---

### **Provider Comparison Matrix**

| Provider | Botswana Omang Check Type | Base Pricing | Free Sandbox / Tier | Data Storage Location | Official Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Didit** | Document-Only [1] | **\$0.33** (Full ID Check) [5, 14] | Yes (Free Sandbox) [17, 18] | EU-West (Default) / Local Optional [14, 20] | [Didit Docs](https://docs.didit.me/) [21] |
| **AttestID (Brimsage)** | Document-Only [6, 7] | **R2.53 (~BWP 2.12)** [24] | Yes (20 Free Checks) [6, 24] | SADC Region (Lesotho HQ) [27, 28] | [AttestID Docs](https://brimsage.co.ls/developer_documentation) [29] |
| **Smile ID** | Document & Govt DB (Pan-Africa) [8, 31] | Free Tier / Custom [8] | Yes [8, 9] | ZA-Johannesburg, NG-Lagos, KE-Nairobi [37] | [Smile ID Docs](https://docs.usesmileid.com/) [9] |
| **Dojah** | Document OCR / Pan-Africa [39, 40] | From **\$0.04** [39] | Yes [39] | NG-Lagos, EU-West [39] | [Dojah Docs](https://docs.dojah.io/) [43] |
| **Youverify** | KYC & AML [37] | Free Tier / Custom [37] | Yes [37] | NG-Lagos [39] | [VektorIndex Audit](https://www.vektorindex.com/compare/youverify-kyc-aml-nigeria-africa) [39] |
| **VerifyAfrica** | Document & Registry (54 Countries) [44, 45] | Quote / Demo [44] | Yes [44] | NDPR / GDPR Compliant [50] | [VerifyAfrica Docs](https://docs.verifyafrica.io/) [44] |

---

## Botswana Payment / payout providers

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

### Official Sources & Documents

1. *Bank of Botswana — Electronic Payment Services (Amendment) Regulations, 2026 (Statutory Instrument No. 46 of 2026)* [3, 4, 30]
2. *Bank of Botswana — Regulatory Sandbox Guidelines* [5-7, 31, 32]
3. *Bank of Botswana — Enhancement to the Clearing and Settlement Framework for Electronic Funds Transfers Press Release (31 Dec 2025)* [16-18, 33]
4. *Bank of Botswana — Botswana Interbank Settlement System (BISS)* [1, 8-12]
5. *Bank of Botswana — Oversight of the National Payments System* [2, 13]
6. *Weblogic Botswana — Mobile Wallets in Botswana: Orange Money vs MyZaka vs Smega (2026)* [21-23]
7. *Omno — Accept Payments in Botswana: Cards, Bank Transfer, Mobile Money Wallets* [14, 15, 19, 20, 25-28, 34]
8. *Fintech News Africa — SmartSwitch Botswana Expands Biometric Payment System for Food Aid* [24]

---
## Botswana Notes

# Botswana Identity Verification and Payout Providers: Regulatory, Onboarding, and Access Analysis

---

## 1. Provider Analysis: Identity Verification & Payout Infrastructure

### Didit (Digital Identity & AML Screening)

**Didit** provides identity verification and anti-money laundering (AML) compliance services for individuals and businesses operating in Botswana [1-3].

* **Sandbox vs. Production Access**: 
  * **Sandbox Access**: Offers a free testing sandbox with a daily allowance per sandbox application [4]. Developers can test session creation (`POST /v3/session/`), workflow configurations, and webhook handling before going live [4, 5].
  * **Production Access**: Operates on a pay-per-check commercial model once live production keys are issued [4].
* **Supported Services**:
  * **Document Verification**: Supports 3 primary document types: Botswana National Identity Card (**Omang** - front and back), **Passport** (with NFC chip validation and government signature checks), and **Driving Licence** (*Teseletso ya go Kgweetsa* - front and back) [6-9].
  * **Biometric & Liveness Verification**: Passive liveness detection and 1:1 facial matching comparing selfies against ID photos [5, 6, 10].
  * **AML & Sanctions Screening**: Screens users against global watchlists and **11 local Botswana screening lists** (including the Botswana National Assembly, High Commission in New Delhi, Botswana Defense Force, Ministry of Finance, Ministry of Health, NBFIRA enforcement warnings, UN Security Council, OFAC SDN, Interpol Southern Africa, ESAAMLG, and the Basel AML Index) [5, 6, 11].
  * **Business Verification (KYB)**: Corporate registry, shareholder, and beneficial ownership verification [2, 11].
  * **Additional Capabilities**: Passive age estimation from selfies, device/IP analysis, and phone channel verification via WhatsApp, Viber, Telegram, SMS, and voice [6, 9-11].
* **Pricing Model**: Full ID verification costs **\$0.33 per check** (\$0.15 ID document check, \$0.10 passive liveness, \$0.05 face match, \$0.03 device/IP analysis) [3, 10]. AML screening costs **\$0.20 per check** [10]. WhatsApp phone verification costs **\$0.0235 per check** [11]. KYB checks start at \$2.00 for company details, \$5.00 for shareholders, and \$9.00 for beneficial owners [11].
* **Limitations**:
  * **No Direct Government Database Check**: No live government identity database lookup is currently connected for Botswana [6, 8, 10].
  * **No Live Digital IDs**: Digital ID integration is not currently supported in Botswana [6, 8].
* **Primary Source Link**: [Didit Identity Verification in Botswana](https://didit.me/solutions/countries/botswana/) | [Didit Developer Sandbox](https://business.didit.me/?ref=kyc) [1, 3, 4].

---

### Orange Money Botswana via Tingg (Mobile Money Payouts & Checkout)

**Orange Money Botswana** offers mobile wallet payment acceptance and payout flows integrated via Cellulant’s **Tingg** payment platform [12, 13].

* **Sandbox vs. Production Access**:
  * **Sandbox Access**: Tingg provides a dedicated User Acceptance Testing (UAT) and pre-production simulation environment for Orange Money Botswana [12, 13]. Testers access the [Orange Money UAT Portal](https://mpayment.orange-money.com/mpayment-otp/login) using specific UAT test credentials (`Login: 7701901284`, `Password: MerchantWP01284`) to retrieve dynamic payment authorization codes generated using `PIN: 1181` [13, 14].
  * **Production Access**: Requires completing production credentialing, merchant contract execution, and live API activation via Tingg Checkout 3.0 / 2.8 [12, 13].
* **Supported Services**:
  * **Payment Integration**: Express Checkout (Modal pop-up and Full-page redirect), Custom Checkout API, Direct Card API, and Dedicated Virtual Accounts [12, 15].
  * **Payout & Wallet Transactions**: Mobile wallet payment processing, collection, and bulk payout simulation flows for Orange Money accounts in Botswana [12, 13].
* **Limitations**:
  * The UAT simulation credentials and login flow apply strictly to test environments in Botswana and require generating a new OTP code for every single transaction request [13, 14].
* **Primary Source Link**: [Tingg Orange Money Botswana Integration Guide](https://docs.tingg.africa/docs/orange-money-botswana-simulation-flow) | [Orange Money UAT Portal](https://mpayment.orange-money.com/mpayment-otp/login) [12, 13].

---

### MyZaka Mascom Money (Mobile Wallet & Card Payouts)

**MyZaka** (operated by Mascom) provides mobile e-money and card-based payout and disbursement services in Botswana [16, 17].

* **Sandbox vs. Production Access**:
  * **Sandbox Access**: Developer sandbox documentation is not publicly detailed; onboarding requires direct commercial engagement with Mascom [17].
  * **Production Access**: Registrations and merchant account setups are completed through authorized MyZaka agents or Mascom shops [17].
* **Supported Services**:
  * **Mobile Wallet Services**: Person-to-Person (P2P), Person-to-Business (P2B), and Business-to-Person (B2P) disbursements [16, 17].
  * **MyZaka Physical Visa Card**: A 3-year valid physical Visa card linked to the wallet, supporting over-the-counter swipes at Points of Sale (m-POS), online ecommerce payments, and local/international ATM cash withdrawals [16, 17].
* **Onboarding & KYC Requirements**:
  * User must be a registered Mascom subscriber [17].
  * Required documentation: National ID (**Omang**) for Batswana citizens or **Passport** for foreign nationals, proof of residence (e.g., utility bill or lease agreement), and proof of income (e.g., pay slip or employment letter) [17].
  * If formal proof of residence or income is unavailable, applicants can submit an official Mascom affidavit form stamped by a recognized authority [17].
* **Limitations**:
  * Physical presence at a Mascom shop with identity documents and stamped affidavits is required for card issuance [17].
* **Primary Source Link**: [Mascom Official Portal](http://www.mascom.bw/) [17].

---

## 2. Bank of Botswana Regulatory Sandbox: Sandbox vs. Production Access

The **Bank of Botswana (BoB) Regulatory Sandbox** establishes a structured live-testing framework for fintech innovations before full commercial deployment [18, 19].

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        Bank of Botswana Regulatory Sandbox                             │
├───────────────────────────────────┬────────────────────────────────────────────────────┤
│         Sandbox Phase             │                  Exit & Production                 │
│ ───────────────────────────────── │ ────────────────────────────────────────────────── │
│ • Application via Sandbox Portal  │ • Evaluation of Final Test Report (30 days prior)  │
│ • Submit Business & Exit Plan     │ • Outcome A: Commercial Scalability                │
│ • Segregate Customer Funds        │ • Outcome B: Discontinuation / Winding Down        │
│ • No Deposit Insurance Coverage   │ • Graduation Paths: Full License / Waiver / Law    │
└───────────────────────────────────┴────────────────────────────────────────────────────┘
```

### Sandbox Access Requirements & Mechanics

* **Eligibility**: Open to unlicensed fintech start-ups (operating independently or in partnership with licensed local financial institutions) and existing financial institutions licensed under the *Banking Act*, *Electronic Payment Services (EPS) Regulations*, or *National Clearance and Settlement Systems (NCSS) Act* [18, 19].
* **Application Procedure**: Submissions are filed electronically through the Bank of Botswana Regulatory Sandbox Platform or submitted directly via email to `Sandbox@bob.bw` [20].
* **Required Application Documentation**:
  * Company profile registered with CIPA (Certificate of Incorporation, Company Extract, Shareholder Certificates, and IDs) [21].
  * Organogram detailing governance structure and CVs of directors, senior management, and compliance officers [21].
  * Realistic Business Plan, formal Exit Plan, testing parameters, and customer risk safeguards [19].
* **Operating Obligations in Sandbox**:
  * **Reporting**: Mandatory monthly compliance reports, monthly progress reports (milestones, KPIs, testing outcomes), and immediate incident/complaint reporting [22].
  * **Fund Safeguarding & Customer Disclosures**: Customer funds must be strictly segregated from operating assets [23]. Participants **must explicitly disclose to customers that sandbox losses are NOT covered by the Deposit Insurance Scheme of Botswana** [23].
  * **Governance Approval**: Changes in key personnel, directors, or controller shareholding require prior Bank of Botswana approval [22].

### Production Access & Graduation Pathways

* **Exit Evaluation**: Sandbox participants must submit a final testing report **30 calendar days before the testing period expires** [22].
* **Graduation Pathways to Production**:
  1. **Full Licensing**: Issuance of a formal license or authorization under the relevant statutory framework (e.g., EPS License) [24].
  2. **Exemption / Waiver**: Regulatory waiver or formal letter of no-objection issued at the Bank's discretion [24].
  3. **Legislative Update**: Initiation of statutory or regulatory changes to accommodate novel business models [24].
* **Primary Source Link**: Bank of Botswana Fintech Portal (`Sandbox@bob.bw`) [20].

---

## 3. Onboarding & Licensing Requirements to Go Live

To offer electronic payment services or payout solutions in production outside the sandbox, entities must obtain a formal license from the Bank of Botswana under the **Electronic Payment Services (EPS) Regulations** [16, 25].

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                   Bank of Botswana EPS Licensing Capital Tiers                         │
├───────────────────────────────────┬────────────────────────────────────────────────────┤
│ Category                          │ Minimum Initial Capital Required                   │
├───────────────────────────────────┼────────────────────────────────────────────────────┤
│ Electronic Money Issuance         │ BWP 2,000,000                                      │
│ Account-Based Payment Services    │ BWP 1,000,000                                      │
│ Non-Account-Based Remittances     │ BWP 100,000                                        │
└───────────────────────────────────┴────────────────────────────────────────────────────┘
```

### 1. Corporate Incorporation & Capital Requirements

* **Legal Entity**: Must be incorporated in Botswana as a corporate body under the *Companies Act* [26].
* **Initial Capital Tiers**:
  * **Electronic Money Issuance** (e-wallets, stored value): Minimum initial capital of **BWP 2,000,000** [16].
  * **Account-Based Payment Services** (credit transfers, direct debits, card issuance): Minimum initial capital of **BWP 1,000,000** [16].
  * **Non-Account-Based Payment Services** (money remittances): Minimum initial capital of **BWP 100,000** [16].
* **Capital Verification**: Supported by ordinary shares, retained earnings, or verifiable reserves, backed by 5-year financial projections and bank-verified liquidity statements [16, 26].

### 2. Fit and Proper Vetting & Governance

* **Security Vetting**: Directors, Ultimate Beneficial Owners (UBOs), Principal Officers, and Senior Managers must complete **Form C** and the *Botswana Government Security Vetting Consent and Authorisation Form* to permit background financial propriety checks [26].
* **Application Contact**: Complete application packages (Form A and attachments) are submitted to `epslicensing@bob.bw` [16, 26].
* **Governance Segregation**: Payment service operations must be maintained as a separate business unit with separate books of account and segregated management structures [26].

### 3. Safeguarding of Customer Funds

* **100% Float Safeguarding**: EPS providers must maintain **100% of the electronic money float** as cash balances in a dedicated cash account at a licensed commercial bank in Botswana [26].
* **Documentation**: Requires a formal account confirmation letter and a signed settlement agreement with the partner commercial bank [26].

### 4. Anti-Money Laundering (AML) & Customer Due Diligence (CDD)

* **Standard CDD**: Requires establishing customer identity, verifying beneficial owners, understanding account rationale, and executing ongoing transaction monitoring [27].
* **Simplified Due Diligence (SDD)**: Under Section 28 of the *Financial Intelligence Act 2022*, low-risk or low-income accounts qualify for reduced due diligence [28, 29]:
  * **Identity Verification**: Verified via Omang (citizens), Passport (foreigners), or Refugee ID [16, 29].
  * **Mobile Money Rule**: Mobile money providers must collect and verify a registered mobile phone number [30].
  * **Address & Income Relief**: For SDD, institutions **must not request documentary proof of residential address or income**; self-declaration is legally sufficient [30].
* **20-Year Record Retention Rule**: Transaction records, CDD archives, account files, and business correspondence **must be retained for 20 years** from the date a transaction or relationship is concluded under Sections 31–32 of the *Financial Intelligence Act 2022* [31].

### 5. Data Protection & Operational Resilience

* **Data Protection Act 2024**: Financial institutions processing personal data must establish a legal basis under the *Financial Intelligence Act*, appoint a Data Protection Officer (DPO) where applicable, and complete Data Protection Impact Assessments (DPIAs) for high-risk processing [32].
* **72-Hour Breach Notification**: Qualifiable personal data breaches must be reported to the Information and Data Protection Commission within **72 hours** [32].

---

## 4. Summary & Provider Comparison Matrix

| Feature / Criteria | **Didit** | **Orange Money (Tingg)** | **MyZaka Mascom Money** | **BoB Regulatory Sandbox** |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Domain** | Identity Verification & AML [1] | Mobile Money & Payout API [12] | E-Money Wallet & Visa Card [17] | Regulatory Innovation Sandbox [18] |
| **Sandbox Access** | Free sandbox with daily allowance [4] | Free UAT endpoint & test credentials [13, 14] | Engagement required via Mascom [17] | Formal sandbox platform (`Sandbox@bob.bw`) [20] |
| **Production Licensing** | API commercial agreement [4] | EPS License (BoB) / Commercial contract [12, 16] | Licensed E-Money Provider (BoB) [16, 17] | Exit approval → Full EPS/Banking License [24] |
| **Supported IDs / Methods** | Omang, Passport (NFC), Driver's License [6, 7] | Mobile OTP authorization [13, 14] | Omang, Passport, Stamped Affidavit [17] | Fits innovative fintech models [18] |
| **Local AML Screening** | 11 Botswana-specific lists [6, 11] | N/A (Handled at wallet level) | Standard FIA 2022 controls [17, 31] | Risk Management Framework required [33] |
| **Government DB Check** | Not connected currently [6, 8] | N/A | Local agent verification [17] | N/A |
| **Key Capital / Cost** | \$0.33 full check / \$0.20 AML [3, 10] | Transaction fee structure [12] | Standard wallet fees [17] | P100k – P2m capital for live exit [16] |

---

## 5. Primary and Official Source References

* **Bank of Botswana Regulatory Sandbox Guidelines**: [Bank of Botswana Fintech Portal](https://www.bankofbotswana.bw/) (`Sandbox@bob.bw`) [20, 34]
* **Bank of Botswana EPS Licensing Guidelines**: [Bank of Botswana EPS Licensing](https://www.bankofbotswana.bw/) (`epslicensing@bob.bw`) [26, 30]
* **Bank of Botswana SDD Guidelines**: Financial Intelligence Act 2022 & SDD Guideline [28]
* **Didit Identity Verification**: [Didit Botswana Overview](https://didit.me/solutions/countries/botswana/) [1, 3]
* **Orange Money Simulation Flow**: [Tingg Documentation](https://docs.tingg.africa/docs/orange-money-botswana-simulation-flow) | [Orange Money UAT Login](https://mpayment.orange-money.com/mpayment-otp/login) [12, 13]
* **MyZaka Mascom Guidelines**: [Mascom Official Website](http://www.mascom.bw/) [17]

--- 

## Botswana Open questions

See the linked research issue.
