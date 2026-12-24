DEAR TEETH WEBSITE — NETLIFY DEPLOYMENT

CONTENTS
- index.html: home page
- about.html: clinic and dentist profile
- services.html: treatment overview
- general-dentistry.html: general dentistry page
- cosmetic-dentistry.html: cosmetic dentistry and smile designing page
- root-canal-treatment.html: root canal information page
- contact.html: clinic contact, WhatsApp and map
- assets/: styles, navigation script and favicon
- robots.txt and sitemap.xml: search engine discovery
- netlify.toml: Netlify static-site settings

DEPLOY
1. Extract this ZIP file on your computer.
2. Go to https://app.netlify.com/drop and sign in or create a Netlify account.
3. Drag the extracted folder named dear_teeth_website onto the Netlify Drop area. Upload the folder itself, not the ZIP.
4. Netlify will publish the site and give you a temporary address ending in .netlify.app.
5. Open the temporary address and test the navigation, phone, WhatsApp and map links.
6. Rename the site in Netlify Site configuration / Domain management if you want a cleaner Netlify subdomain (if available).

SEO SETUP AFTER DEPLOYMENT
1. Open robots.txt and sitemap.xml in this folder.
2. Replace every instance of YOUR-NETLIFY-SITE with the exact Netlify site name (without .netlify.app), then upload the updated folder again.
3. Add the deployed website to Google Search Console and verify ownership.
4. Submit https://YOUR-NETLIFY-SITE.netlify.app/sitemap.xml in Search Console.
5. Add the website URL to the Dear Teeth Google Business Profile.
6. When you purchase a custom domain, connect it in Netlify Domain management, then update the sitemap URL to that domain and resubmit it.

IMPORTANT
- The website is a static website and does not include a patient login, online payment, appointment database or patient-record storage.
- WhatsApp appointment links open a pre-filled message; they do not automatically confirm an appointment.
- Please verify clinic phone, hours, qualifications, services and address before public launch.
- No patient testimonials, ratings, before/after claims or guaranteed treatment outcomes have been invented.
- Add your real clinic photographs, logo and social media URLs before launch for stronger branding and trust.


PHOTO UPDATE: Real clinic reception and Dr. Shruti photographs are in assets/dear-teeth-reception.webp and assets/dr-shruti-mahapure.webp. Add future photos to assets and update the relevant image src in the HTML.
