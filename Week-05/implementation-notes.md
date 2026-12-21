# Week 05 — Implementation Notes (Certificates Presentation Review)

## 1. Location & Heading
- **Component:** `frontend/src/components/scenes/SceneCertificates.jsx` (`id="certificates"`).
- **Parent Page:** `frontend/src/pages/AboutPage.jsx` (Scene 6).
- **Heading:** `Our Certificates / Legal Attachments` (`.sec-title`).
- **Subheading:** `Verified documents supporting our quality promise. Select a certificate to view it.` (`.sec-sub`).

## 2. Certification Badges (`CERTS` Array)
Six certificates are arranged in a 60-degree circular orbit (`tok-0` through `tok-5`):
1. **HACCP Certification** — `ACI HACCP – Food Safety Management · 2026–2029` (seal `#3F6231`)
2. **ISO 22000** — `Food Safety Quality System · 2026` (seal `#DE510A`)
3. **Halal Certification** — `IHC Halal Certified · 2026–2029` (seal `#3F6231`)
4. **SECP** — `Securities and Exchange Commission of Pakistan` (seal `#3F6231`)
5. **Chamber of Commerce** — `Mardan Chamber of Commerce & Industry` (seal `#3F6231`)
6. **Islamabad Chamber of Commerce** — `Islamabad Chamber of Commerce` (seal `#3F6231`, local `/images/certificates/islamabad-chamber-commerce.webp`)

## 3. Badge Dimensions, Geometry & Contrast
- **Desktop Stage (`.cert-stage`):** `560px x 560px`, `--cert-size: 148px`, `--ring: 176px`.
- **Center Hub (`.cert-hub`):** `168px x 168px`, white background, `3px solid #3F6231` border, `Award` icon in `#3F6231` circle, label `Certified` + `click a badge`.
- **Seal SVG (`CertSeal`):** `120x120` viewBox with outer `#3F6231` ring, dashed inner ring, colored core (`#3F6231` or `#DE510A`), `#F8B44A` spark ring, and `66px x 66px` circular logo image.
- **Typography & Contrast:** Badge title `.tok-name` uses `Space Grotesk`, `11.5px`, `font-weight: 700`, `#111111` on `#FBF7F0` cream background.

## 4. Responsive Presentation
- **`<= 700px`:** `.cert-stage` scales to `360px x 360px` (`--cert-size: 104px`, `--ring: 132px`); `.cert-hub` scales to `118px x 118px`; `.tok-name` reduces to `10px`.
- **`<= 400px`:** `.cert-stage` scales to `300px x 300px` (`--cert-size: 88px`, `--ring: 108px`).

## 5. Frontend / Backend Boundary
- All certificate metadata (`CERTS` array) is **hardcoded statically in `SceneCertificates.jsx`**.
- PDF files are stored in `frontend/public/certificates/` (e.g., `ACI HACCP Certificate -YOUSAFZAI AGRI FOODS PVT LTD-2026-2029.pdf`, `IHC Halal Certificate-YOUSAFZAI AGRI FOODS PVT LTD-2026-2029.pdf`).
- No backend API call, database query, or server-side verification is performed by this component.
