# C4 System Architecture — RyanGunterMD.com (`c:\code\ryanguntermd-com`)

## 1. Level 1: System Context
- **Visitors:** Self-referred colorectal surgery patients, primary care referring physicians, and AI/Google search crawlers.
- **System (`RyanGunterMD.com`):** Static zero-PHI HTML5/CSS3 site hosted on GitHub Pages (`www.ryanguntermd.com`).
- **External Destinations:**
  - **Healow Patient Portal (`https://healow.com/apps/provider/ryan-gunter-3130062`):** HIPAA-covered online appointment scheduling.
  - **Houston Colon Scheduling Line (`tel:7137900600`):** Direct telephone scheduling.
  - **Verified Credentials:** Google Business Profile Reviews (`Ryan Gunter, MD`), Intuitive Surgical da Vinci® Surgeon Locator, and NCBI PubMed Bibliography.

## 2. Level 2: Container & Component Layout
- `index.html`: Single-page responsive HTML5 document with inline critical CSS, `<script type="application/ld+json">` (`Physician` + `MedicalClinic` schema), top sticky navigation, Hero banner, About & Credentials section, Clinic Locations & Hospital Affiliations grid, 4-Pillar Conditions & Procedures section, 3-Card Verified Reviews & Research showcase, Footer, and Sticky Mobile Conversion Bar.
- `assets/`: Local high-resolution images (`houston-colon-logo.jpg`, `dr-ryan-gunter-headshot.jpg`, `google-reviews-5star.jpg`, `intuitive-surgical-logo.jpg`, `pubmed-logo.jpg`).
- `CNAME`: Custom domain binding (`www.ryanguntermd.com`).
