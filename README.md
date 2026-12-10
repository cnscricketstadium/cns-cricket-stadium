# CNS – Chaudhary Nawab Singh Cricket Stadium website

A responsive static website prepared for free hosting on GitHub Pages.

## Included
- Responsive homepage and navigation
- Stadium story and legacy section
- Inauguration event details: Monday, 14 December 2026; Havan & Puja at 9:00 AM; Opening Match at 1:00 PM
- Photo gallery using the supplied CNS logo, banner and invitation images
- News and announcements section
- Location section with a Google Maps search link
- Booking/enquiry form interface (front-end only; it does not send or store submissions yet)

## Publish on GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `cns-cricket-stadium`.
2. Upload all files and the `assets` folder from this project to the repository root. Keep the folder structure unchanged.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish. Your site URL will be shown in the Pages settings and will usually look like `https://YOUR-USERNAME.github.io/cns-cricket-stadium/`.

## Before public launch
Please add/confirm:
- Official contact mobile/WhatsApp number
- Official email address
- Whether the listed legacy names and spellings should appear exactly as shown
- Real photographs of the actual ground, pavilion, pitch and facilities (the current gallery uses the supplied design/invitation artwork)
- Confirmed match fixtures/results and any facilities/booking rules

## Enquiry form
The current form is intentionally a safe visual front-end. It does not transmit personal information. To receive enquiries, connect it to a form provider (for example Formspree) or a backend, or add a confirmed official WhatsApp number and configure the form to open a WhatsApp message.

## Editing
- `index.html`: page text and sections
- `styles.css`: colours, layout and responsive styling
- `script.js`: menu, gallery lightbox and enquiry form behavior
- `assets/`: supplied stadium images

The site uses no build tools or package installation. It is plain HTML, CSS and JavaScript.
