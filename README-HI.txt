ASRAF FASHION - वेबसाइट प्रोजेक्ट

इस ZIP में:
- मोबाइल-फ्रेंडली वेबसाइट (public/index.html)
- Men/Women के लिए storefront ढांचा
- खाली product catalogue (आपके कहने के अनुसार अभी कपड़े नहीं डाले)
- Shopping bag और checkout UI
- Express backend API
- Orders को data.json में सेव करने का शुरुआती सिस्टम
- Admin API: login, products add/remove, orders देखना और status बदलना

महत्वपूर्ण सीमाएँ:
1. यह तैयार source-code project है, अभी इंटरनेट पर live website नहीं है।
2. इसे चलाने के लिए Node.js hosting/server चाहिए; केवल HTML खोलने से backend काम नहीं करेगा।
3. Admin API उपलब्ध है, लेकिन अभी अलग admin dashboard स्क्रीन नहीं बनी है। Admin API को dashboard से जोड़ना अगला विकास चरण है।
4. Online payment अभी चालू नहीं है। Payment gateway merchant account, KYC, server-side integration और live credentials की जरूरत होगी।
5. डेटा अभी JSON file में सेव होता है। असली व्यापार के लिए managed database, secure admin authentication, HTTPS, backups और order notifications सेटअप करना जरूरी है।
6. Admin password को .env.example से लेकर hosting के Environment Variables में ADMIN_PASSWORD नाम से सेट करें। इसे किसी से साझा न करें।
7. WhatsApp नंबर 8173832648 footer में रखा गया है; backend order notification अभी WhatsApp से connect नहीं है।

चलाने के लिए:
- Node.js 18+ install करें
- project folder में: npm install
- ADMIN_PASSWORD environment variable सेट करें
- npm start
- फिर browser में http://localhost:3000 खोलें

Public launch से पहले hosting, domain, database, payment gateway और security setup पूरा करें।
