# COD & RTO Profit Calculator — आसान हिंदी गाइड

यह आपका अलग, साफ़-सुथरा प्रोजेक्ट फ़ोल्डर है: **`D:\Antigravity\COD-RTO-Calculator`**

## 1. फ़ोल्डर का ढाँचा (आसान भाषा में)
- `src/components/CodRtoCalculator.astro` — मुख्य कैलकुलेटर (फ़ॉर्मूला, स्लाइडर, प्रीपेड तुलना, CSV डाउनलोड, शेयर लिंक)।
- `src/pages/index.astro` — होम पेज (हेडर, FAQ, SEO स्कीमा)।
- `src/pages/about.astro`, `privacy.astro`, `contact.astro` — AdSense के लिए ज़रूरी पेज।
- `src/pages/404.astro`, `500.astro` — एरर पेज।
- `src/layouts/Layout.astro` — हेडर, फ़ूटर, लाइट/डार्क मोड और मेटा टैग।
- `public/` — `favicon`, `robots.txt`, `sitemap.xml`, `_headers`।
- `dist/` — फ़ाइनल बनी हुई वेबसाइट (Cloudflare Pages पर यही अपलोड होती है)।

## 2. लोकल कंप्यूटर पर कैसे चलाएँ / चेक करें
इस फ़ोल्डर में टर्मिनल खोलें और चलाएँ:
- **डेवलपमेंट (लाइव बदलाव देखने के लिए):** `npm run dev`
- **प्रोडक्शन बिल्ड (फ़ाइनल वेबसाइट बनाने के लिए):** `npm run build`
- **बिल्ड का प्रीव्यू देखने के लिए:** `npm run preview`

## 3. Cloudflare Pages पर फ़्री लाइव करने से पहले क्या बदलें
नीचे की फ़ाइलों में अभी प्लेसहोल्डर डोमेन `https://codprofitcalculator.in` लिखा है — अपना असली `.com` डोमेन खरीदने के बाद उसे यहाँ बदल दें:
1. `src/layouts/Layout.astro` (`siteUrl`)
2. `public/robots.txt`
3. `public/sitemap.xml`
