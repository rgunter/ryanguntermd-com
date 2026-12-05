# Product Requirements Document (PRD) — RyanGunterMD.com (`c:\code\ryanguntermd-com`)

**Domain:** `https://www.ryanguntermd.com`  
**Owner:** Ryan D. Gunter, MD, MPH (Double Board-Certified Colon & Rectal and General Surgeon — Houston Colon)  
**Repository Root:** `c:\code\ryanguntermd-com\`

---

## 0. PRD Master Roadmap & Phase Checklist (`[x]` Done / `[🟡]` In Progress / `[ ]` Remaining)
- `[x]` **Phase 1 — Blazing-Fast Static HTML5/CSS3 Patient Acquisition Site (`index.html`):** `<0.2s` mobile load, Sticky Mobile Call/Healow Bar, Pearland & Sugar Land Google Maps iframes, ABCRS/ABS/da Vinci/PubMed/5-Star Google Review badges, and Gunter Egg footer links to `GunterIndustriesLLC.com`.
- `[x]` **Phase 2 — 100% HIPAA / HHS OCR Compliance & AI Search Schema (`JSON-LD`):** Zero tracking pixels or PHI intake forms, authoritative `Physician` + `MedicalClinic` JSON-LD Schema (`NPI 1578099869`), and consolidated GA4 (`G-04P3JH42YD`) & Search Console ownership.
- `[x]` **Phase 3 — Live Custom Domain Cutover & Valid Let's Encrypt HTTPS SSL (`https://ryanguntermd.com`):** Active TLS certificate (`CN=ryanguntermd.com`) with instant `<head>` HTTP-to-HTTPS redirect.
- `[ ]` **Phase 4 (Optional / Deferred per Founder) — Future ReferralNet™ Verified Insurance Widget Integration:** Currently deferred so ReferralNet™ remains 100% standalone.

---

## 1. Executive Summary & Purpose
`RyanGunterMD.com` is the official patient-acquisition and clinical credential website for **Dr. Ryan Gunter, MD, MPH**, serving patients in **Pearland (`77584`)**, **Sugar Land (`77479`)**, and the **Greater Houston / Texas Medical Center** area. It replaces the legacy `214 KB` Google Sites build with a blazing-fast (`<0.2s` mobile load), custom-coded HTML5/CSS3 site featuring authoritative `Physician` and `MedicalClinic` JSON-LD Schema, 1-tap Healow online booking, and 100% HIPAA / HHS OCR web privacy compliance.

---

## 2. Core Functional & Clinical Requirements
1. **Above-the-Fold Trust & 1-Tap Conversion:**
   - Displays Dr. Gunter's white-coat portrait (`assets/dr-ryan-gunter-headshot.jpg`), Houston Colon branding (`assets/houston-colon-logo.jpg`), double board certification badges (**ABCRS** & **ABS**), personal care philosophy quote, and immediate **`Book an Appointment Online`** (`https://healow.com/apps/provider/ryan-gunter-3130062`) and **`Call to Schedule: (713) 790-0600`** CTAs.
2. **Sticky Mobile Bottom Action Bar:**
   - Pins **`📞 Call (713) 790-0600`** and **`📅 Book Online`** permanently to the bottom viewport on mobile devices for zero-friction patient conversion.
3. **Comprehensive Bio, Training & Personal Connection:**
   - Highlights fellowship and residency at **UT McGovern Medical School**, M.D. at **UT Medical School at Houston**, **M.P.H. in Epidemiology** and **B.S. in Biomedical Science** at **Texas A&M University**, board certifications (ABCRS, ABS), professional memberships (ASCRS, SAGES, AMA, TMA, HCMS), and Dr. Gunter's personal bio (wife Sarah, son John, dog Red, proud Texas A&M Aggie, shade-tree mechanic, amateur pit boss).
4. **Dual Clinic Locations & Hospital Affiliations:**
   - **Pearland Office:** HCA Pearland Medical Office Building, `10970 Shadow Creek Pkwy, Suite 250, Pearland, TX 77584`.
   - **Sugar Land Office:** Sugar Lakes Family Practice Pavilion, `16902 Southwest Fwy, Suite 100, Sugar Land, TX 77479`.
   - **Hospital Affiliations:** HCA Houston Healthcare Pearland, HCA Houston Healthcare Medical Center, Houston Methodist Hospital (Texas Medical Center).
5. **High-Intent Colorectal Conditions & Advanced Surgical Procedures:**
   - Structured clinical cards covering **Benign & Inflammatory Conditions** (Hemorrhoids, Anal Fissures/Fistulas/Abscesses, Pilonidal Disease / SiLaC Laser, Diverticulitis, IBD / Crohn's / Ulcerative Colitis), **Functional Bowel & Pelvic Floor Disorders** (Fecal Incontinence / Sacral Nerve Stimulation, Rectal Prolapse, Colonic Inertia), **Colorectal Cancer Screening & Treatment** (Colonoscopy, High-Resolution Anoscopy, Robotic Colon/Rectal/Anal Cancer Surgery), and **In-Clinic & Minimally Invasive Techniques** (da Vinci® Robotic Surgery, TAMIS / Natural Orifice Endoscopic Surgery, Rubber Band Ligation).
6. **Verified Third-Party Credential Badges:**
   - **5-Star Google Reviews Profile:** Links directly to Dr. Gunter's `"Ryan Gunter, MD"` Google Maps profile (`assets/google-reviews-5star.jpg`).
   - **Verified da Vinci® Robotic Surgeon:** Links directly to Intuitive Surgical's Physician Locator (`assets/intuitive-surgical-logo.jpg`).
   - **Peer-Reviewed Clinical Research:** Links directly to Dr. Gunter's National Library of Medicine PubMed bibliography (`assets/pubmed-logo.jpg`).
7. **HIPAA / HHS OCR Privacy Compliance & AI Search Schema (`JSON-LD`):**
   - Zero patient intake forms, zero symptom-tracking URLs, and zero Meta/Facebook or behavioral ad retargeting pixels. Retains only standard GA4 (`G-04P3JH42YD`).
   - Embeds full `Physician` + `MedicalClinic` JSON-LD Schema in `<head>` with NPI `1578099869`, both clinic addresses, board certifications, and `sameAs` verification URLs.
   - *(Note: The standalone `/insurance-accepted` page is intentionally omitted and reserved for future **ReferralNet™** embedded widget integration).*
