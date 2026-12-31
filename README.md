# طمأنينة — قناة التحديثات

مستودع الإصدارات العام لتطبيق **طمأنينة** (`com.tamaneena.app`).
التطبيق يقرأ ملف `version.json` من آخر إصدار هنا ويقارن `versionCode` مع النسخة المثبتة،
وإذا وُجد إصدار أحدث يعرض رسالة عربية للتنزيل ثم يسلّم ملف APK لمثبّت النظام.

## رابط الفحص

```
https://github.com/abdulrahman-tamaneena/tamanina/releases/latest/download/version.json
```

## صيغة version.json

```json
{
  "versionCode": 25,
  "versionName": "3.3",
  "apkUrl": "https://github.com/abdulrahman-tamaneena/tamanina/releases/download/v3.3/tamanina-3.3.apk",
  "notes": "نص قصير يظهر داخل رسالة التحديث",
  "publishedAt": "2026-12-31"
}
```

- `versionCode` هو الحاكم: يجب أن يكون أكبر من رقم النسخة المثبتة.
- `apkUrl` رابط مباشر لملف APK المرفق بنفس الإصدار.
- `notes` اختياري ويظهر في الرسالة.

## خطوات نشر أي إصدار جديد

1. أنشئ إصدارًا جديدًا (Release) بوسم مثل `v3.4` وارفع ملف APK الموقّع.
2. ارفع `version.json` كملف مرفق في نفس الإصدار، مع تحديث `versionCode` و`versionName` و`apkUrl`.
3. تأكد أن الإصدار ليس Draft ولا Pre-release، لأن رابط `latest` يتخطاهما.

## الإصدارات

| الإصدار | versionCode | الملف |
| --- | --- | --- |
| 3.2.1 | 24 | `Tamaneena-3.2.1-noads-effd6943.apk` (النسخة السابقة، بدون مُحدِّث) |
| 3.3 | 25 | `tamanina-3.3.apk` (يضيف فحص التحديثات تلقائيًا ويدويًا) |

## ملاحظة التوقيع

كل إصدار يجب أن يُوقَّع بنفس مفتاح التوقيع، وإلا رفض أندرويد تثبيته فوق النسخة المثبتة.
مفتاح الإصدار الحالي محفوظ في مساحة العمل الخاصة بالمساعد (`/workspace/tamanina/keystore/`)
وكلمة مروره في الخزنة، ولا يُرفع إلى هذا المستودع.
