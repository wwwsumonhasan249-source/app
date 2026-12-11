SBU Mini Browser v5.4
=====================
1. Upload the WHOLE folder to your hosting (keep the folder structure) and open index.html.
2. This is a normal website: visitors can add a SHORTCUT to the home screen from the browser menu,
   but there is no "Install app" feature (no manifest / service worker).
3. Add / remove sites in assets/js/data.js (SITES list). Everything else is automatic.
4. Gallery photos: PHOTOS list in assets/js/data.js. Put your own pictures in assets/img/ and add a line with url: "assets/img/your-file.jpg".
5. News articles come live from RSS_FEEDS (data.js). Each article card shows its photo on top and the first lines of the article below.

IMAGE MAP (where each picture is shown)
---------------------------------------
assets/img/app-icon-192.png ........ browser tab icon, top-left logo (mobile + desktop sidebar), Settings header, PIN lock screen
assets/img/app-icon-512.png ........ icon used when someone adds a shortcut on iPhone/iPad (apple-touch-icon)
assets/img/about-developer-photo.png  round photo in the "About developer" window
assets/img/wallpaper-classic.png ... the "Classic" background in Settings > Wallpaper
assets/img/brand/slide-1-freelancer-logo.jpg ............. Home banner slide 1  (+ Gallery > My Designs)
assets/img/brand/slide-2-green-glow-sumon.gif ............ Home banner slide 2  (+ Gallery)
assets/img/brand/slide-3-sumon-creation-crown.jpg ........ Home banner slide 3  (+ Gallery)
assets/img/brand/slide-4-bangla-butterfly-sumon.jpg ...... Home banner slide 4  (+ Gallery)
assets/img/brand/slide-5-fire-text-sumon.gif ............. Home banner slide 5  (+ Gallery)
assets/img/brand/slide-6-bangla-sumon-khan.jpg ........... Home banner slide 6  (+ Gallery)
assets/img/brand/slide-7-bangla-flower-sumon.jpg ......... Home banner slide 7  (+ Gallery)
assets/img/brand/slide-8-developer-profile-card.jpg ...... Home banner slide 8  (+ Gallery)
To change the order of the banner slides edit the "files" list in assets/js/app.js (search for "slide-1-freelancer-logo").
