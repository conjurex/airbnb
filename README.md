VACATION RENTAL SITE: how to finish and deploy

Files: index.html (all CSS inside) and the img folder. No build step.

1. FILL IN PLACEHOLDERS (search index.html for "[" )
   [Property Name]  (title, meta tags, header, footer, copyright)
   [Host name], [email address], [phone number]
   [8] guests (stats and rooms intro)
   [3:00 PM], [11:00 AM], [2 nights], [Policy]
   Neighborhood sentences in the welcome section
   Parking and pet policy note in the amenities section

2. BOOKING WIDGET
   Paste the embed code from Lodgify or OwnerRez inside <div id="booking-widget"> in the Book section, and delete the "Online booking opens soon" text.

3. BEFORE GOING LIVE
   Replace the Zillow front photo (img/front-1536.jpg) with a photographer-licensed one if the MLS watermark or license is a concern.
   Change og:image in the head to a full URL (https://yourdomain/img/living-room-1800.jpg).
   Add privacy policy and terms pages if the payment processor requires them.

4. DEPLOY
   Drag the whole folder onto Netlify, Cloudflare Pages or Vercel (static), then connect the domain.
