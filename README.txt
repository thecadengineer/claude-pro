Reforge 3D — deployment package
================================

Brand: Reforge 3D
Domain (canonical): https://reforge3d.co.uk/
Contact: contact@reforge3d.co.uk
Location: Stokesley, North Yorkshire, United Kingdom

WHAT THIS PACKAGE INCLUDES
--------------------------
Full static site for photo-to-CAD reverse engineering and UK custom part manufacturing.

Pages:
  index.html              – Main site (multi-step quote form, pricing, materials, FAQ, schema)
  how-to-photograph.html  – Educational guide (SEO + conversion)
  materials.html          – Materials & processes
  privacy.html, terms.html, accessibility.html
  media/                  – hero video (hero.mp4, hero.webm) + poster.webp
  favicon.svg, sitemap.xml, robots.txt, ai.txt, llms.txt
  .nojekyll (for GitHub Pages)

KEY FEATURES
------------
- Multi-step quote form (email + files + project details + consent)
- Separate path for customers who already have a 3D file
- Pricing guidance, trust bar, ForgeCheck review checklist, Make-it-right guarantee
- FAQPage + LocalBusiness schema
- Long-tail SEO content for reverse engineering from photos, obsolete parts, etc.

DEPLOYMENT
----------
1. Point reforge3d.co.uk (or your chosen domain) to hosting with HTTPS.
2. Upload all files in this folder to the web root.
3. If using GitHub Pages: set Pages to Deploy from branch main / (root).
4. Set window.REFORGE3D_API_URL in index.html when you have a secure upload backend
   (or wire Formspree / Getform / Netlify Forms).

BEFORE PUBLIC LAUNCH
--------------------
- Complete legal entity details in privacy.html and terms.html
- Decide whether to add real, customer-approved case studies later (none are published now)
- Optional: WhatsApp or calendar booking link for high-intent leads
- Optional: custom OG image (1200×630)

Brand note: "Reforge 3D" emphasises rebuilding / remaking physical parts from evidence
(photos or files) with human-reviewed CAD and UK manufacturing.

COLOUR SCHEME ("Forge")
  Ink/black  #0f172a / #02040a   backgrounds, headings
  Ember      #ff8a1f             accent on dark (matches the slab glow)
  Burnt      #c2410c             accent text on light backgrounds (readable contrast)
  Paper      #f7f8f2             light sections
  CSS variables --lime / --lime-d now hold the ember colours (name kept to avoid risky renames).

PROOF SECTION (#proof)
  Three placeholder job cards sit before the pricing. For each: swap the dashed photo boxes for <img> tags
  (media/jobN-before.jpg / jobN-after.jpg), overwrite the [bracketed] text, then delete the amber
  "Placeholder section" line (class tpl-flag). Do not publish with placeholders showing.

PROOF v2: each card now has a "Demo job" tag, an Original-supplier vs Reforge 3D comparison and a 4-step timeline
  (Photo, CAD OK, Printed, Fitted). Fill the [brackets] with real times. Delete the "Demo job" tag
  (class pc-tag) only for genuine customer jobs. Suggested first jobs: control knob, sensor bracket, trim clip.

PROOF v3 (simplified): each card = Before/After photos, part name, (price and time lines removed). One customer quote sits under the cards.
  Photo rule: same angle, same light, plain background, a coin or ruler for scale in the Before shot.

BEFORE/AFTER SLIDER: each proof card uses a drag slider (.ba). Photos: media/jobN-before.jpg and jobN-after.jpg
  (same size and angle, 4:3). Works with mouse, touch and keyboard (arrow keys).

ANALYTICS: Microsoft Clarity (project znu8fa0y42) is in the <head> of every page. The quote form is masked
  (data-clarity-mask). privacy.html has a "Website analytics" section. UK law (PECR) expects consent before
  analytics cookies; add a cookie banner and load Clarity only after "Accept" before relying on it.

DESIGN PASS (Dec 2026, Hallmark + Unslop rules applied by hand)
  Type: IBM Plex Sans + IBM Plex Mono (Google Fonts). Warm neutral palette, ember orange as the only accent.
  Removed: uppercase tracked labels, emoji icons, check-mark runs, orange glows and washes, the pill badge.
  Signature: the dimension line under the hero video. All colours live as tokens at the top of index.html.
  How it works: js/rebuild.js draws the "rebuild" line figure (Hairline engine by Lucas Marques, MIT).
  Hovering a step moves the figure; it plays one lap when first scrolled into view (not with reduced motion).
  Backup of the previous homepage is not in this pack; ask if you need it.
