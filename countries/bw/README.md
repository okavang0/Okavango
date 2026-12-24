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

## System Integration & Inter-Agency Workflows

1. **Breeder Linkage:** Birth registration establishes the initial **UID**, which automatically populates the National Identification System (NIS) when a citizen turns 16 [3, 4].
2. **Real-Time Death Lifecycle:** When a death is registered with the DCNR, the status in the central database changes from **'Live' to 'Deceased'**, automatically updating interfaced government databases (e.g., payroll, transport, electoral rolls) [3, 4].
3. **Social Protection Services:** Programs under the Department of Social Protection (such as Old Age Pensions and Destitute Persons Programs) utilize **smart cards** (issued via Botswana Post / Smartswitch) that verify identity using biometrics stored against the recipient's Omang profile [30, 31].

## 2. Verification providers
# Botswana KYC & Identity Verification Software Guide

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
## 3. Payment rails

| Rail (bank transfer, mobile money, card…) | Operator | Cross-border? | Docs |
|---|---|---|---|
| | | | |

## 4. Compliance

- **Data protection law:**
- **Regulator:**
- **Consent requirements:**
- **Data retention rules:**
- **Sources:**

## 5. Open questions

-
