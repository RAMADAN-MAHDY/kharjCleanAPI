# خرج كلين API — نظام حجز خدمات تنظيف بمساعد ذكي | KharjClean API

واجهة خلفية (API) لمنصة حجز خدمات تنظيف في مدينة الخرج، مع شات بوت ذكاء اصطناعي ياخد الحجز من العميل باللهجة السعودية من غير أي تدخل يدوي.

Backend API for a cleaning-services booking platform in Al-Kharj, with an AI chatbot that completes bookings in Saudi dialect with no manual intervention.

---

## المشكلة والحل بالأرقام | Problem & Solution in Numbers

**المشكلة:** الحجوزات كانت بتتم يدويًا برسايل متفرقة: بيانات ناقصة، ردود متأخرة، وحجوزات ضايعة.

**الحل:** شات بوت بيفهم رسالة العميل ويكمّل الحجز لوحده:

- **4 بيانات حجز بيستخرجها تلقائيًا** من الكلام: الخدمة، التاريخ، الموقع، رقم الجوال — وميأكدش الحجز إلا لما تكتمل كلها.
- **ردود تفاعلية باللهجة السعودية** عبر OpenAI API، مع حفظ تاريخ المحادثة لكل عميل.
- **4 طبقات حماية** على كل الطلبات: Helmet، منع XSS، منع NoSQL Injection، وRate Limiting ضد هجمات DDoS.
- **تتبع نقرات المستخدمين** لتحسين تجربة الاستخدام.

**Problem:** bookings were handled manually over scattered messages: missing details, slow replies, lost bookings.

**Solution:** a chatbot that understands the customer and completes the booking itself: it auto-extracts 4 booking fields (service, date, location, phone) and never confirms until all are present, replies in Saudi dialect via the OpenAI API, keeps per-customer chat history, and sits behind 4 security layers (Helmet, XSS, NoSQL-injection sanitizing, rate limiting), plus click analytics.

---

## التقنيات | Tech Stack

- **Node.js + Express.js**
- **MongoDB + Mongoose**
- **OpenAI API** للدردشة الذكية
- **JWT Authentication**
- **Helmet, XSS-Clean, Mongo-Sanitize, Rate-Limit** للحماية

## التشغيل محليًا | Run Locally

```bash
npm install
# أنشئ ملف .env فيه: MONGO_URI و OPENAI_API_KEY و JWT_SECRET
npm run dev
```

## أهم المسارات | Main Endpoints

- `POST /api/chat` — الدردشة الذكية واستكمال الحجز
- إدارة المستخدمين وطلبات الحجز مع تخزين تاريخ المحادثات
- تتبع وتحليل نقرات المستخدمين
