# 🦷 Dental Market — سوق أجهزة الأسنان المستعملة

> **لأطباء الأسنان · بيع وشراء الأجهزة والأدوات المستعملة**

تطبيق ويب (PWA) لبيع وشراء أجهزة وأدوات طب الأسنان المستعملة، من طبيب لطبيب مباشرة.

الرابط المباشر: https://dental-old-store.vercel.app

---

## ✅ خطوة واحدة تفصلك عن التشغيل

### 1️⃣ ضع بيانات Firebase الخاصة بك

افتح ملف `index.html` وابحث عن قسم `firebaseConfig` وضع بيانات مشروعك:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

استبدله ببياناتك من:
**Firebase Console → Project Settings → Your Apps → Web App → firebaseConfig**

---

## 🔥 إعداد Firebase (مرة واحدة)

### في Firebase Console:

1. **Authentication** → Sign-in method → فعّل **Google**
2. **Firestore Database** → Create database → Start in **test mode**
3. **Storage** → Get started

### ضع قواعد الأمان:

- **Firestore Rules**: انسخ محتوى [`firestore.rules`](./firestore.rules)
- **Storage Rules**: انسخ محتوى [`storage.rules`](./storage.rules)

---

## 🚀 النشر على Vercel

المشروع مربوط بمستودع GitHub هذا، وأي Push على فرع `master` يتم نشره تلقائيًا على:
https://dental-old-store.vercel.app

---

## 📁 هيكل الملفات

```
dental-old-store/
├── index.html          ← الصفحة الرئيسية (التطبيق كامل)
├── style.css           ← التصميم
├── app.js              ← منطق إضافي
├── manifest.json       ← PWA (تثبيت على الهاتف)
├── sw.js               ← Service Worker
├── firestore.rules     ← قواعد أمان قاعدة البيانات
├── storage.rules       ← قواعد أمان التخزين
├── android_app/        ← غلاف تطبيق أندرويد (TWA)
└── README.md           ← هذا الملف
```

---

## ⭐ المميزات

- 🔐 تسجيل دخول بـ Google + دخول كضيف
- 📸 رفع حتى 5 صور لكل إعلان
- 💰 بيع بسعر ثابت أو مزاد
- 🔨 نظام مزاد في التعليقات مع عد تنازلي
- ❤️ لايك وشير لكل إعلان
- 💬 تعليقات في الوقت الحقيقي
- 📊 عداد زيارات ولوحة تحكم للإدارة
- 📱 PWA (يعمل كتطبيق موبايل)
- 🆓 مجاني 100% مع Firebase + Vercel

---

## 💡 خطوات مستقبلية

- [ ] إشعارات Push للمزايدات الجديدة
- [ ] شات داخلي بين البائع والمشتري
- [ ] تقييم البائعين
- [ ] نظام "تم البيع"
- [ ] تصفية بالسعر والمسافة
