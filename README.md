# Sanjeevani Family Clinic – test website (Healthcare Facility)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Healthcare Facility** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-healthcare-facility/
- Industry template: `Clinics_Healthcare_SEO_Strategy_Bible.xlsx`
- Business schema type: `MedicalClinic`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Practice |
| Doctors | `doctors.html` | Doctors / Team |
| General medicine | `treatments/general-medicine.html` | Treatments - Primary Specialty |
| Child care | `treatments/paediatrics.html` | Treatments - Secondary |
| Book | `book-appointment.html` | Book Appointment |
| Fees | `insurance-pricing.html` | Insurance / Pricing |
| Contact | `contact.html` | Contact |
| Health tips | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- The home page FAQPage schema leaves out the last visible question (5 shown, 4 in schema).
- `doctors.html` has no canonical tag.
- `insurance-pricing.html` links to `cashless-hospitals.html`, which does not exist (404).
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
