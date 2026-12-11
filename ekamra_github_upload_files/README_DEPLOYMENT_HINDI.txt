EKAMRA FOOD BOX, CUSTOMER ORDERING + DELIVERY PRODUCTION PACKAGE

IS PACKAGE MEIN
1. admin.html: Aapka current Staff Admin Dashboard, existing sales/profit/coupon/spin features preserved. Delivery panel mein duplicate rider link fix aur Customer Order Inbox / Customer Website links add kiye gaye. Legacy manual dispatch panel mein PIN ab display nahi hota.
2. rider.html: Aapka current Rider Portal. Rider login, staff approval, GPS online/offline, nearest dispatch, pickup aur customer se 4-digit PIN lekar delivery complete karna.
3. order.html: Customer website. Menu browse, cart, customer details, GPS location, order place, private tracking link aur pickup ke baad Customer PIN display.
4. staff_orders.html: Staff-only Customer Order Inbox. New orders, accept/reject, preparing, ready, nearest rider dispatch/retry, menu add/edit/availability.
5. customer_orders_production.sql: Supabase migration for menu, customer orders, tracking, staff actions, dispatch and PIN privacy.
6. production_patch.sql: Existing rider profile/GPS helper migration.

IMPORTANT SECURITY DESIGN
- Delivery PIN staff dashboard ya staff RPC mein return nahi hota.
- Customer ko private tracking URL order place karne ke baad milta hai.
- Customer PIN tracking page par tabhi dikhta hai jab Rider PICKED UP mark karta hai.
- Rider customer se PIN leta hai. Supabase server PIN verify karta hai. Sahi PIN ke baad hi Delivered status set hota hai.
- Rider portal ke current RPC ko migration update karta hai, pickup/delivery status Customer tracking ke saath sync hoga.
- Supabase Service Role key kisi HTML file mein nahi hai. Existing publishable key use hoti hai.

DEPLOYMENT ORDER, DHYAN SE FOLLOW KAREIN
STEP 0, BACKUP
GitHub repository ki current admin.html, rider.html aur index.html ki local backup bana lein. Existing index.html Spin & Win page hai, use replace nahi karna.

STEP 1, SUPABASE MIGRATIONS
Aapke Supabase project mein delivery_setup.sql aur production_patch.sql pehle se installed hone chahiye. Aapke recent screenshots ke mutabik rider/delivery tables aur helper RPCs maujood hain.
1. Supabase > SQL Editor > New query.
2. Is package ka customer_orders_production.sql poora paste karein.
3. RUN karein.
4. Verification result mein 11 RPC function names aane chahiye.
5. Agar error aaye to us error ke baad remaining SQL run na karein. Error screenshot bhejein.

NOTE: Migration legacy ekamra_staff_create_delivery_order RPC ko DROP/CREATE karta hai, kyunki uska purana return shape staff ko delivery_pin deta tha. Naya RPC delivery_pin return nahi karta. Existing admin.html is change ke hisab se update hai.

STEP 2, GITHUB ROOT FILES
Repository: ekamra-food-box-spin, branch main.
Root folder mein in files ko add/replace karein:
- admin.html, replace existing admin.html with package admin.html
- rider.html, replace existing rider.html with package rider.html
- order.html, add new file
- staff_orders.html, add new file
- ekamra-logo.png, existing root logo ko rehne dein, replace karne ki zarurat nahi
- index.html ko as-is rakhein, ye aapka Spin & Win page hai
Commit changes to main.

STEP 3, MENU ADD KAREIN
GitHub Pages deploy hone ke baad staff_orders.html kholein.
Staff email se login karein. Menu Management section mein har actual dish ka name, description, category, exact selling price aur optional image URL add karein. Available checkbox on rakhein. Customer website par sirf available items dikhenge.
Is package mein koi guessed menu price seed nahi kiya gaya hai. Aapke final menu/prices humein nahi mile, isliye actual prices aap enter karein.

STEP 4, CUSTOMER ORDER FLOW TEST
1. order.html customer phone par open karein.
2. Menu item add karein, customer name/phone/address bharein.
3. Customer ke phone se USE MY CURRENT LOCATION dabayein. GPS location allow karein.
4. PLACE ORDER karein. Tracking link ko save karein.
5. Staff staff_orders.html mein order dekhega.
6. Staff ACCEPT ORDER kare, phir START PREPARING, phir MARK FOOD READY.
7. Staff FIND NEAREST RIDER & DISPATCH dabaye. Rider approved, ONLINE aur last 3 minutes ka GPS fresh hona chahiye.
8. Rider rider.html mein order dekhe, MARK FOOD PICKED UP kare.
9. Ab Customer ke private tracking page par 4-digit PIN dikhega.
10. Rider customer ke doorstep par customer se PIN maange, PIN enter karke CONFIRM DELIVERY kare. Wrong PIN se delivery complete nahi hogi.

WHATSAPP BUSINESS
Customer website mein WhatsApp chat support button diya gaya hai. Staff inbox se customer ko WhatsApp chat open kar sakta hai. Isse manual WhatsApp Business conversation start hogi.
Automatic WhatsApp order/dispatch messages abhi activate nahi hain. Uske liye Meta WhatsApp Business Platform / Cloud API ka Phone Number ID, WhatsApp Business Account ID, permanent access token, approved message templates aur webhook setup chahiye. Ye credentials user se nahi mile hain. Kisi HTML file mein WhatsApp token paste na karein. WhatsApp Business mobile app akela website ke backend se automatic message send nahi karta.

PRODUCTION CHECKS / LIMITATIONS
- Customer location browser GPS se capture hoti hai. Customer ka device GPS permission allow kare aur page HTTPS par ho.
- Dispatch rider ko customer ke coordinates ke hisab se straight-line distance par select karta hai. Road distance/time Google Maps Directions mein alag hoga.
- Delivery fee abhi 0 rakhi gayi hai. Staff menu page ke order workflow mein displayed total menu subtotal hai. Agar delivery charge lena hai, migration ke agle version mein area-based delivery fee rules configure karein, ya abhi staff se phone/WhatsApp par confirm karein. Customer checkout mein payment gateway/online payment nahi hai.
- Menu items add karne se pehle customer page par menu empty message dikh sakta hai.
- Existing coupon/Spin & Win functionality aur index.html is migration se change nahi hote.
- Humne aapke Supabase ya GitHub par directly deploy nahi kiya. Pehle test order aur test rider se complete flow verify karein, uske baad real orders start karein.
