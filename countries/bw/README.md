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

See [Botswana provider research](providers.md) for the detailed research workstream and its status.

| Provider | ID types covered | Sandbox? | Docs |
|---|---|---|---|
| | | | |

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
