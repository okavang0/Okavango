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

## Botswana Payment / payout providers

Research pending; payments are research only.

## Botswana Notes

Use official or primary sources and distinguish sandbox from production access. A listing is not a recommendation.

## Botswana Open questions

See the linked research issue.
