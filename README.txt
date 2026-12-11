MASHA PHOTO ONLINE — STORAGE UPLOAD VERSION

1. Weka Project URL na Publishable key kwenye config.js. Usitumie Secret/service_role key.
2. Weka mafaili yote matatu pamoja: config.js, index.html, admin.html.
3. Tumia hosting ya HTTPS wakati wa majaribio ya mtandaoni. Local test inaweza kufunguliwa kwa local server.
4. Bucket customer-photos ibaki PRIVATE.
5. Storage policies zilizowekwa lazima ziruhusu INSERT kwa anon ndani ya folder incoming na SELECT kwa authenticated admin_users pekee.
6. Admin UUID lazima iwe kwenye public.admin_users.
7. Oda za zamani zinaweza kuwa na photo_path tupu. Oda mpya zita-upload picha, kisha kuweka path kwenye orders.photo_path.

Usalama/kiutendaji:
- Upload hii ni public anonymous endpoint. Kabla ya uzinduzi wa umma ongeza rate limiting/CAPTCHA au edge function, quota na malware/content scanning inapowezekana.
- Upload huunda order kwanza, kisha picha. Upload ikishindikana, oda inaweza kubaki bila picha; admin anaweza kuona photo_path tupu.
- Signed photo links ni za muda mfupi (dakika 2).
- Bei inakokotolewa browser-side; kwa uzalishaji, thibitisha bei server-side/Edge Function.
- Usihifadhi taarifa za malipo za siri (PIN/OTP).
