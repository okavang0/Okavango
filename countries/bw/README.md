# Botswana (`bw`)

> **Status:** 🟡 **researching**
+ adapters shipped
> **Lead:** @0xClumzzy

## 1. ID TYPE
# Botswana Legal & Administrative Identity Frameworks

Botswana operates a **single foundational identity architecture** managed by the **Department of Civil and National Registration (DCNR)** [1, 2]. Under this framework, a **Unique Identification Number (UID)** assigned at birth registration is retained as the citizen's **Omang number** at age 16 [3-5]. This foundational ID serves as the mandatory breeder document for all functional credentials, including passports, driver's licences, voter registrations, tax reporting, and banking services [1, 6, 7].

---

## 📑 Identity Credentials Overview Table

| ID Type | Issuing Authority & Legal Basis | Document Structure & Format | Checksum & Technical Specs | Official Links & Portals |
|---|---|---|---|---|
| **Omang (National ID)** | **Department of Civil and National Registration (DCNR)**, Ministry of Labour and Home Affairs [1, 2, 8]. <br> *Legal Basis:* **National Registration Act (Cap. 01:02)** [9]. Compulsory for all citizens aged 16+ [2, 9, 10]. | **Barcoded paper laminated card** displaying the bearer's **Unique Identification Number (UID)**, full name, age, sex, place of birth, and eye color [5, 11, 12]. Valid for **10 years** [10, 13, 14]. First issuance is free [14, 15]. | **Checksum:** Not specified in sources. <br> *Features:* Includes 1st-level (visible) and 2nd-level (machine-readable barcoded) security features verified via Automated Fingerprint Identification System (AFIS) [5, 16]. | [Embassy Omang Portal](https://www.botswanaembassy.org/page/national-identity-card-omang) [10, 17] <br> [Botswana Government Portal](http://www.gov.bw/) [17] |
| **Passport** | **Department of Immigration and Citizenship**, Ministry of Labour and Home Affairs [18]. <br> *Legal Basis:* Issued via **Form PP1 Rev** (first-time applicants) [18, 19] or **Form PP2** (renewals) [19]. Requires a valid Omang card for applicants over 16 [20]. | **Electronic Passport (e-Passport)** [21]. Form PP1 Rev collects personal details, parentage, photo certifications, and sworn declarations before a Commissioner of Oaths [18, 19]. | **Checksum:** Not specified in sources. <br> *Features:* Contains embedded electronic chip compliant with international traveler identification standards [21, 22]. | [Embassy Passports Portal](https://www.botswanaembassy.org/page/e-passport-application) [17] |
| **Driver's Licence** | **Department of Road Transport and Safety (DRTS)** [6, 23, 24]. <br> *Legal Basis:* **Road Traffic Act (Cap. 69:01, Sec. 4)** via application **Form DL 1** [23, 24]. | **Driving licence card** capturing Omang ID (citizens) or Passport No. (non-citizens) [23]. Categorized by classes (**A1, A, B, C1, C, EB, EC1, EC, F, H**), driver restrictions (0–3), vehicle restrictions (0–4), and **Professional Driving Permits (PrDP)** for passengers ("P"), goods ("G"), or hazardous cargo ("H") [23, 24]. | **Checksum:** Not specified in sources. | [Embassy Driver's Licence Portal](https://www.botswanaembassy.org/page/authentication-of-drivers-license) [17] |
| **Voter Registration Card** | **Independent Electoral Commission (IEC)** [25, 26]. <br> *Legal Basis:* **Electoral Act (Cap. 02:09, Sec. 54(b))** [25, 27]. | **Paper barcoded card** issued for each election cycle (5-year roll cycle) [25, 26]. Issued strictly upon presentation of a valid Omang card [25, 27]. Voters must present both their voter card and Omang at polling stations [25, 27]. | **Checksum:** Not specified in sources. | [IEC Voter Information](https://www.botswanaembassy.org/page/useful-links) [17] |
| **Residence Permit** | **Department of Immigration and Citizenship**, Ministry of Labour and Home Affairs [18, 28]. <br> *Legal Basis:* **Immigration Act (Cap. 25:02, Reg. 15)** via **Form 15** [28]. | Official application form collecting file numbers, passport details, arrival date, residency history, marital status, and criminal record declarations [28, 29]. | **Checksum:** Not specified in sources. | [Embassy Residence Permit Portal](https://www.botswanaembassy.org/page/residence-permit-application) [17] |
| **Tax ID & Banking ID** | **No standalone card**; managed via **BURS** (tax) and commercial banks / **Botswana Post & Smartswitch** (social payments) [6, 30, 31]. | **Uses the foundational Omang UID directly** [1, 6]. Mandatory for opening bank accounts, obtaining loans/credit, reporting to tax authorities, and accessing social safety net transfers (OAP, DPP, OVC) [6, 7, 30-32]. | **Checksum:** N/A (uses Omang UID). | [Botswana Government Portal](http://www.gov.bw/) [17] |

---

## 2. Verification providers

See [Botswana provider research](providers.md) for the detailed research workstream and its status.

# Botswana KYC & Identity Verification Software Guide (2026)

### **Executive Overview & Government Database Status in Botswana**
For identity verification covering the **Botswana National Identity Card (Omang)**, direct government ID database checks are **currently unavailable** across providers with explicit Botswana integration data (such as Didit and AttestID) [1-3]. Consequently, verification in Botswana relies primarily on **document-only workflows** (capturing front and back photos, OCR field extraction, liveness testing, and 1:1 facial matching) [4-7]. Smile ID and VerifyAfrica provide pan-African coverage, with Smile ID connecting to government ID databases across 30+ African countries generally [8-10].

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
## 3. Payment rails
| Rail (bank transfer, mobile money, card…) | Operator | Cross-border? | Docs & API Integration |
|---|---|---|---|
| **RTGS (BISS)** | Bank of Botswana [1] | **No** (Domestic interbank settlement; aligned with SADC regional infrastructure vision) [1, 2] | Central bank settlement rules & NCSS Act 2003 (access restricted to licensed clearing banks) [1] |
| **EFT (Bank Transfer)** | Botswana Automated Clearing House (BACH) [3, 4] | **No** (Domestic BWP interbank clearing across 4 daily settlement windows) [5, 6] | Cleared via commercial clearing banks & payment aggregators (e.g., Omno, Morofin) [4, 7-9] |
| **Mobile Money (Orange Money)** | Orange Botswana [10, 11] | **Yes** (Transfers to Zambia, Zimbabwe, Kenya, Malawi, etc.) [12] | Orange Money Web Payment API (Orange Developer portal) & aggregator REST APIs [10, 13] |
| **Mobile Money (MyZaka)** | Mascom Wireless [10, 11] | **Yes** (International money transfers supported) [14] | MyZakaPay merchant API, bank-to-wallet interfaces & MyZaka Visa card [14, 15] |
| **Mobile Money (Smega)** | BTC (Botswana Telecommunications Corporation) [10, 11] | **Yes** (Transfers to Zimbabwe, Zambia, Kenya, etc.) [16] | Merchant API, bank-to-wallet integrations (Absa, Standard Chartered) & Smega Visa card [16] |
| **Card Networks (Visa & Mastercard)** | VISA CEMEA Holdings Limited / Commercial Acquiring Banks [4, 5] | **Yes** (International card clearing & global online merchant acceptance) [4, 17] | Merchant acquiring APIs, payment gateways & orchestrators (hosted checkout / card fields) [8, 15, 18] |
| **Biometric Smartcard Welfare Rail** | SmartSwitch Botswana (Pty) Ltd [4, 19] | **No** (Domestic welfare food aid & unbanked community payments) [4, 20] | Proprietary biometric smartcard system & POS terminal integration [4, 21] |
| **Payment Aggregation & Orchestration** | Morofin (Pty) Ltd / Omno [4, 18, 22] | **Yes** (Multi-currency routing & international e-commerce processing) [4, 18, 22] | Unified REST APIs, webhooks, smart routing & hosted checkout builder (`docs.omno.com`) [8, 18] |

---

## 4. Compliance
# Botswana Identity Verification (KYC) & Data Protection Compliance Framework

Identity verification and Customer Due Diligence (CDD) in Botswana are governed by the intersection of data privacy legislation and anti-money laundering / countering the financing of terrorism (AML/CFT) statutes [1-3].

---

### 1. Data Protection Act 2024 (DPA 2024)
* **Legislative Status & Scope**: The **Data Protection Act 2024** repealed and re-enacted the Data Protection Act 2018, entering into force on **January 14, 2025** [4, 5]. It aligns Botswana's data privacy framework closely with the EU's GDPR while establishing criminal penalties ranging from 3 to 12 years for specific violations [5, 6].
* **Application**: The DPA 2024 applies to both automated and non-automated processing of personal data [4, 7]. It binds controllers established in Botswana as well as foreign entities targeting data subjects or operating within Botswana [7-9].
* **Core Processing Principles**: The statute codifies strict conditions for lawful processing, including data minimization, accuracy, storage limitation, purpose limitation, and accountability [4, 10, 11].
* **Mandatory DPO & DPIA Obligations**:
  * **Data Protection Officer (DPO)**: Mandatory under Section 69 where processing is conducted by a public authority, where core activities require regular and systematic monitoring of data subjects on a large scale, or where core activities involve large-scale processing of sensitive personal data or criminal offense records [12-14]. Regulated entities must formally notify the Commission of their DPO appointment [12].
  * **Data Protection Impact Assessment (DPIA)**: Mandatory under Section 65 when deploying new technologies likely to pose high risks to data subjects, including automated profiling, large-scale biometric processing, or systematic public area monitoring [14, 15].

---

### 2. Key Regulatory Authorities
* **Information and Data Protection Commission**: The primary independent public enforcement body established to oversee, investigate, and enforce compliance under the DPA 2024 [1, 4, 11, 16].
* **AML/CFT Supervisory Authorities**:
  * **Bank of Botswana (BoB)**: Supervisory authority for commercial banks and payment institutions [17].
  * **Non-Bank Financial Institutions Regulatory Authority (NBFIRA)**: Supervisory authority overseeing non-bank financial entities under Section 53 of the NBFIRA Act 2023 and Section 49 of the FI Act 2022 [18].
  * **Financial Intelligence Agency (FIA)**: The central national agency responsible for receiving financial intelligence, receiving Suspicious Transaction Reports (STRs), and directing overall AML/CFT supervision [2, 19, 20].

---

### 3. Consent, Legal Basis & Biometric Verification

| Data Category | Legal Classification & Statutory Basis | Operational Compliance Requirements |
| :--- | :--- | :--- |
| **Biometric Data** | **Sensitive Personal Data** (DPA 2024, Section 30) [16, 21] | Requires **explicit consent** from the data subject; implied or presumed consent is legally invalid [21]. Large-scale biometric processing mandates a DPIA and a DPO appointment [12-15]. |
| **Standard Identity Documents** | **Legal Obligation** (DPA 2024, Section 26; FI Act 2022, Section 16 & 20) [1, 2, 22] | Grounded in statutory compliance duties under the FI Act 2022 [2, 3, 22]. Accepted identification documents include the national identity card (**Omang**) for citizens, valid **passports** for non-citizens, and **refugee identity cards** for recognized refugees [19, 23]. |

---

### 4. Cross-Border Data Transfers & Localisation Requirements
International personal data transfers are governed by Section 74 of the DPA 2024 and the **Transfer of Personal Data Order (SI No. 95 of July 2022)** [1, 24].

* **Data Localisation Mandate**: When transferring personal data outside Botswana, data controllers and processors **must store a complete, secure, and accessible copy of the personal data within Botswana** [1].
* **Three-Tier Transfer Framework**:
  1. **Adequacy Decisions**: Transfers permitted without further authorization to countries recognized by the Commission as affording an adequate level of data protection [1, 24].
  2. **Appropriate Safeguards**: In the absence of an adequacy decision, transfers require safeguards such as **Standard Contractual Clauses (SCCs)** adopted by the Commission or approved **Binding Corporate Rules (BCRs)** under Section 77 [1, 10, 24-26].
  3. **Statutory Derogations**: Under Section 78, transfers may occur under specific exceptions, such as explicit consent after being informed of specific transfer risks, contract performance, public interest, or defense of legal claims [1, 27].

---

### 5. Retention Periods & Legislative Precedence (DPA vs. FI Act)
* **Mandatory 20-Year AML Retention**: Section 32 of the Financial Intelligence Act 2022 mandates that regulated entities retain identity verification files, customer due diligence documentation, account records, and transaction data for **at least 20 years** [2, 28-30].
  * For business relationships, the 20-year period runs from the **termination of the business relationship** [2, 28, 30].
  * For occasional transactions, the 20-year period runs from the **date of the transaction** [28, 30].
* **Statutory Precedence of the FI Act**: Under Section 3 of the Financial Intelligence Act, in the event of any conflict or inconsistency between the FI Act and the DPA 2024 (or any other law regarding financial offenses), **the Financial Intelligence Act takes precedence** [3].
* **Exemptions & Tipping-Off Restrictions**:
  * The DPA’s "right to erasure" (right to be forgotten) **does not apply** to CDD and transaction records during the mandatory 20-year AML retention period [30].
  * The DPA right to information is restricted under Section 46 of the FI Act: entities are legally forbidden from informing a customer if a Suspicious Transaction Report (STR) has been submitted to the FIA ("tipping-off" offense) [19, 20].
* **Post-Retention Disposal**: Following the expiration of the 20-year statutory period, entities must enforce policies for the secure and irreversible deletion or destruction of personal data in accordance with DPA storage limitation principles [30].

---

### 6. Official Legal & Regulatory References
1. **Data Protection Act 2024** (Act No. 14 of 2024; commenced Jan 14, 2025) [4, 5, 31].
2. **Financial Intelligence Act No. 2 of 2022** (FI Act 2022) [3, 22, 28].
3. **Transfer of Personal Data Order** (Statutory Instrument No. 95 of July 2022) [1].
4. **NBFIRA Guidance Note**: *Reconciling Data Protection and Anti-Money Laundering/Countering the Financing of Terrorism (AML/CFT) Obligations for NBFIs* [2, 3, 18].
5. **Data Protection Regulations** (General, Registration, Complaints Handling, and Civil Registration) [32].



## 5. Open questions

-
