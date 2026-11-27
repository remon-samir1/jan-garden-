# صور القاعة

حط صور القاعة الحقيقية هنا (WebP أو JPG):

- **صورة الـ Hero:** عرض حوالي 1600px، مثلًا `hero.webp`
- **صور المعرض:** مربعة، حوالي 800×800، مثلًا `gallery-1.webp` و `gallery-2.webp` …

بعدين افتح `index.html`، وفي آخر الملف هتلاقي `PHOTOS`. اكتب فيها مسارات الصور:

```js
var PHOTOS = {
  hero: 'images/hero.webp',
  gallery: ['images/gallery-1.webp', 'images/gallery-2.webp']
};
```

طول ما `PHOTOS` فاضية، الـ Hero بيظهر بخلفية متدرجة بألوان القاعة، وقسم المعرض وزرار "شوف الصور" بيفضلوا مستخبيين.
