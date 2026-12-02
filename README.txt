MAFOY AFRICA SAFARIS — WEBSITE
==============================

OPEN IN VISUAL STUDIO CODE
--------------------------
File > Open Folder... > choose the "mafoy-africa-safaris" folder.
All pages appear in the left panel (Explorer), grouped in folders.

FOLDERS AND PAGES
-----------------
mafoy-africa-safaris/
  index.html                 Home page
  about.html                 About Us
  contact.html               Contact
  plan.html                  Plan Your Trip (enquiry form)
  zanzibar-tours.html        Zanzibar Holidays
  privacy.html, terms.html, credits.html

  destinations/              all-destinations.html  + one file per destination
                             (serengeti.html, ngorongoro.html, zanzibar.html ...)
                             region-north.html, region-south.html ... (filtered lists)
  tours/                     all-tours.html  + one file per tour (45 tours)
                             (5-days-northern-circuit-midrange-safari.html, safari-blue.html ...)
                             type-budget.html, type-midrange.html, type-luxury.html,
                             type-daytrip.html, type-trekking.html (hiking), type-zanzibar.html
  safari-tours/              day-trips.html, budget.html, midrange.html, luxury.html
  kilimanjaro-trekking/      all-routes.html + route guides (machame.html, marangu.html ...)
  travel-guide/              all-articles.html + one file per article
  experiences/               all-experiences.html + one file per experience
  gallery/                   all-photos.html + north.html, south.html, coast.html, culture.html

  assets/
    img/logo.png             company logo (header and footer) — replace with a new logo of the same name
    img/favicon.png          small logo shown in the browser tab
    css/style.css            design: colours (at the top, under :root), fonts, spacing
    js/config.js             PHONE, WHATSAPP, EMAILS, SOCIAL LINKS  (edit here once)
    js/app.js                builds menu, footer, sliders, photo viewer, forms (no need to edit)
    js/data/*.js             lists used by the menu and the enquiry form

EDIT THE TEXT OF A PAGE
-----------------------
1. Open the page from the Explorer panel.
2. Press Ctrl+F and search:  PAGE CONTENT START
   Everything between PAGE CONTENT START and PAGE CONTENT END is that page's text.
3. Change the words between the tags, e.g.  <p>Old sentence.</p> -> <p>New sentence.</p>
   Keep the < > tags.
4. Save with Ctrl+S.

Tip: Alt+Z turns on word wrap so long lines are easier to read.

SEE YOUR CHANGES WHILE YOU EDIT
-------------------------------
In VS Code, open Extensions (Ctrl+Shift+X), install "Live Server".
Right-click index.html > "Open with Live Server". The site opens in your browser
and refreshes every time you save.

PHONE, WHATSAPP, EMAIL, SOCIAL LINKS
------------------------------------
Change them only in assets/js/config.js. The top bar, menu and footer on every
page update automatically.

CHANGE A TOUR PRICE EVERYWHERE AT ONCE
--------------------------------------
A price appears on the tour's own page and on tour cards in list pages.
Press Ctrl+Shift+H (Replace in Files), type the old price (e.g. $1,500) and the
new price, check the list of matches, then click "Replace All".
Also change it in assets/js/data/tours.js (used by the enquiry form list).

UPLOAD TO YOUR HOSTING
----------------------
Upload everything inside the "mafoy-africa-safaris" folder (all .html files,
all folders and the assets folder) into public_html, keeping the same folders.

IMPORTANT — FINISH EACH TOUR PAGE
---------------------------------
The tours, categories and "from" prices come from mafoyafricasafaris.com. That site
has no itineraries, inclusions or exclusions, so every tour page currently says
"Day-by-day itinerary on request" and "Ask us for the full list of what is included".
Open each file in the tours/ folder and replace those parts with the real details:
search (Ctrl+F) for  "on request"  and  "Ask us for the full list".
Also check the parks listed for tours whose title does not name the parks (they say
"Northern Tanzania parks — ask us for the parks visited").




TOUR DETAILS
------------
All 44 tours now have the real details from mafoyafricasafaris.com:
overview, day-by-day itinerary (with stay and meals), rates (group /
private), what is included, what is not included and end-of-tour notes.
To change a tour, open assets/js/data/tours.js and search for its title.

PHOTOS AND PHONE VIEW
---------------------
Each tour's photos match the places it visits, day by day (for example
Tarangire elephants on the Tarangire day, the crater floor on the
Ngorongoro day, Barranco Wall on the Barranco day). Photo names are set
in "img" on each itinerary day and in "hero", "card" and "photos" for
each tour in assets/js/data/tours.js. The list of available photos is in
assets/js/data/images.js.
On phones the site shows a bar at the bottom with Call, WhatsApp and
Enquire buttons, and each itinerary day shows its photo first.
