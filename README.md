<div align="center">

<img width="2560" height="1600" alt="914948" src="https://github.com/user-attachments/assets/e335999c-f07e-4d0b-a267-02d483358652" />
<img width="2560" height="1600" alt="914949" src="https://github.com/user-attachments/assets/623c92a6-cc5c-48e1-9230-2d884bb467a0" />
<img width="2560" height="1600" alt="914945" src="https://github.com/user-attachments/assets/57b0065a-f84b-48f4-ae41-909bd6ff57bb" />
<img width="2560" height="1600" alt="914947" src="https://github.com/user-attachments/assets/df10bd15-10a3-4d18-835d-c4b5386a9261" />
<img width="2560" height="1600" alt="914946" src="https://github.com/user-attachments/assets/22c65f57-31f5-4cc6-b665-606e5ceb37b5" />
<img width="2560" height="1600" alt="914950" src="https://github.com/user-attachments/assets/9118c7b7-2abb-4cc3-a7d9-7f60da2bddaa" />
<img width="2560" height="1600" alt="914951" src="https://github.com/user-attachments/assets/a0ad4dd6-c375-477a-93d6-7f67a64bdde9" />


# 🌉 PaperBridge

### خرائطك الذهنية، بأسلوبك · Your mind maps, your way

**تطبيق خرائط ذهنية احترافي يعمل بدون إنترنت · A professional offline mind-mapping app**

[![Made with React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![License](https://img.shields.io/badge/License-MIT-green)](./LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Android-3DDC84?logo=android&logoColor=white)](#-android-apk)
[![Languages](https://img.shields.io/badge/Languages-العربية%20%7C%20English-blue)](#-keyboard-shortcuts)

</div>

---

## ✨ المزايا

<table>
<tr>
<td width="50%">

### 🗺️ محرك الخريطة
- سحب وإفلات حر للعقد
- تكبير/تصغير + تحريك اللوحة
- MiniMap للتنقل السريع
- 6 أنواع من العقد بألوان مميزة
- طي/توسيع الفروع بضغطة
- ترتيب تلقائي (أفقي، عمودي، دائري)

### ✍️ محرر نص غني
- **عريض** · *مائل* · <u>تحته خط</u> · ~~مشطوب~~
- قوائم نقطية ورقمية
- ألوان نص + تمييز
- روابط تشعبية
- إدراج صور (من الجهاز / لصق / إفلات)
- ضغط تلقائي للصور

### 🎨 أيقونات احترافية
- **90+** أيقونة متجهية (Lucide)
- **140+** رمز Emoji
- منتقي أيقونات بتبويبين

</td>
<td width="50%">

### 🗂️ خرائط متعددة
- إنشاء / تبديل / إعادة تسمية
- تكرار الخرائط
- حفظ تلقائي مستمر

### 📋 قوالب جاهزة
- **11 قالب** مدمج (عصف ذهني، SWOT، SMART، 5 لماذا، ...)
- حفظ خرائطك كقوالب مخصصة
- تطبيق القوالب بضغطة

### 💾 حفظ محلي بالكامل
- **IndexedDB** عبر Dexie.js
- حفظ تلقائي بعد كل تعديل
- لا خوادم، لا حسابات، لا تتبع

### 📤 تصدير / استيراد
- **تصدير**: PNG · PDF · JSON · Markdown
- **استيراد**: JSON · Markdown · XMind

### 🔍 مزايا إضافية
- بحث فوري (`Ctrl+F`)
- وضع التركيز (`F`)
- عرض تقديمي بالتنقل
- تراجع/إعادة (50 خطوة)
- ثيمات: فاتح / داكن / تلقائي
- عربي (RTL) + English (LTR)
- واجهة Mobile كاملة

</td>
</tr>
</table>

---

## 📱 Android APK

التطبيق قابل للتثبيت على أندرويد كـ APK

### ✅ المزايا في نسخة APK
- يعمل **بالكامل بدون إنترنت**
- بياناتك تبقى على جهازك فقط
- واجهة mobile مُحسّنة (FAB + Bottom Sheet)
- تصدير الملفات (PNG, PDF, JSON) مدعوم
- خطوط عربية (Cairo) مضمّنة محلياً

### 🏗️ بناء APK (3 طرق)

<details>
<summary><b>الطريقة 1 — WebToApp (الأسهل)</b></summary>

```bash
# 1. بناء الإنتاج
npm run build

# 2. نسخ dist إلى الجهاز
cp -r dist "/sdcard/Download/PaperBridge-dist"
```

**في WebToApp:**
- Mode: `IMPORT_DIST`
- المجلد: `/sdcard/Download/PaperBridge-dist`
- App Name: `PaperBridge`
- Package: `com.paperbridge.app`
- Icon: `public/icons/icon-512.png`
- ✅ فعّل: JS, DOM Storage, Database, File Download
- ❌ أطفئ: Clear cache on exit

</details>

<details>
<summary><b>الطريقة 2 — Capacitor + Android Studio</b></summary>

```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

ثم: `Build → Build Bundle(s)/APK(s) → Build APK(s)`

</details>

<details>
<summary><b>الطريقة 3 — Gradle Headless</b></summary>

```bash
cd android
./gradlew assembleDebug
# النتيجة: android/app/build/outputs/apk/debug/app-debug.apk
```

</details>

---

## 🚀 البدء السريع

### المتطلبات
- Node.js **20+**
- npm **10+**

### التثبيت

```bash
git clone https://github.com/YOUR_USERNAME/paperbridge.git
cd paperbridge
npm install
```

### التطوير

```bash
npm run dev
# → http://localhost:5173
```

### البناء

```bash
npm run build       # إلى dist/
npm run preview     # معاينة dist/
```

---

## ⌨️ Keyboard Shortcuts

| المفتاح | الوظيفة |
|---------|---------|
| `Tab` | إضافة عقدة فرعية |
| `Enter` | إضافة عقدة شقيقة |
| `Delete` / `Backspace` | حذف العقدة المحددة |
| `Ctrl + Z` | تراجع |
| `Ctrl + Y` / `Ctrl + Shift + Z` | إعادة |
| `Ctrl + F` | فتح البحث |
| `F` | وضع التركيز (ملء الشاشة) |
| `Esc` | إغلاق المحرر / القوائم |
| `Ctrl + Enter` | حفظ في المحرر |
| `→` / `←` / `Space` | تنقل في العرض التقديمي |
| `Ctrl + V` | لصق صورة داخل المحرر |

---

## 🛠️ التقنيات المستخدمة

| الطبقة | التقنية | الدور |
|--------|---------|-------|
| **Framework** | React 18.3 + TypeScript 5.6 | واجهة المستخدم |
| **Bundler** | Vite 5.4 | بناء سريع + HMR |
| **الخريطة** | [@xyflow/react](https://reactflow.dev) 12.3 | محرك العقد والحواف |
| **المحرر** | [TipTap](https://tiptap.dev) 2.7 | محرر نصوص غني |
| **الحالة** | [Zustand](https://zustand-demo.pmnd.rs) 5.0 | إدارة الحالة |
| **التخزين** | [Dexie](https://dexie.org) 4.0 | IndexedDB wrapper |
| **الترجمة** | [i18next](https://www.i18next.com) 23 + react-i18next | i18n + RTL |
| **الأيقونات** | [Lucide](https://lucide.dev) 0.451 | أيقونات متجهية |
| **تصدير الصور** | html-to-image | DOM → PNG |
| **تصدير PDF** | jsPDF | PDF بدون سيرفر |
| **استيراد XMind** | JSZip | فك ملفات ZIP |
| **الترتيب** | Dagre | Layout algorithm |
| **APK** | Capacitor 6.1 | أندرويد |
| **الخطوط** | @fontsource | Cairo + Inter محلياً |

---

## 📁 بنية المشروع

```
PaperBridge/
├── public/
│   ├── favicon.svg              ← أيقونة SVG رئيسية
│   └── icons/                   ← PNG بأحجام مختلفة
│
├── scripts/
│   └── generate-icons.mjs       ← توليد PNG من SVG
│
├── src/
│   ├── app/                     ⚙️  إعدادات + Providers
│   ├── locales/                 🌍  ar/ + en/ (4 ملفات لكل لغة)
│   ├── styles/                  🎨  tokens + themes
│   ├── shared/                  🧩  مشترك بين الميزات
│   └── features/                🎯  الميزات (Feature-first)
│       ├── mindmap/             ←   الخريطة (قلب التطبيق)
│       ├── editor/              ←   محرر TipTap
│       ├── templates/           ←   11 قالب + مخصصة
│       ├── export-import/       ←   4 تصدير + 3 استيراد
│       ├── storage/             ←   IndexedDB (Dexie)
│       ├── maps/                ←   إدارة الخرائط المتعددة
│       ├── search/              ←   البحث
│       └── presentation/        ←   وضع العرض التقديمي
│
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── capacitor.config.ts
├── README.md
└── DEVELOPER_GUIDE.md           ← 📚 دليل المطورين الشامل
```

📖 **للتفاصيل الكاملة** — انظر [`DEVELOPER_GUIDE.md`](./DEVELOPER_GUIDE.md)

---

## 🎯 المعمارية — Feature-first

بدل تنظيم الملفات حسب النوع، نُنظّمها **حسب الميزة**:

```
❌ تقليدي:                    ✅ PaperBridge:
src/                          src/features/
├── components/               ├── mindmap/
├── hooks/                    │   ├── components/
└── utils/                    │   ├── hooks/
                              │   ├── store/
                              │   └── utils/
                              ├── editor/...
                              ├── templates/...
                              └── ...
```

**الفائدة:** تجد كل ما يخص "الخريطة" في مجلد واحد — لا تشتت.

---

## 🏗️ التطوير

### إضافة قالب جديد

```typescript
// src/features/templates/templates.ts
{
  id: 'my-template',
  icon: '🎨',
  color: '#ec4899',
  build: () => ({
    nodes: [node('root', 'موضوعي', 0, 0, 'root')],
    edges: [],
  }),
}
```

### إضافة نوع عقدة

```typescript
// 1. src/features/mindmap/store/types.ts
export type NodeStyle = '...' | 'milestone';
milestone: { bg: '#8b5cf6', border: '#7c3aed', text: '#fff' },

// 2. ToolbarContent.tsx — أضف للـSTYLE_KEYS
// 3. locales/ar/mindmap.json + en/mindmap.json — أضف الترجمة
```

### إضافة لغة

```bash
cp -r src/locales/en src/locales/fr
# ترجم الملفات الأربعة
# عدّل src/locales/index.ts → supportedLngs
```

📖 **التفاصيل الكاملة** — [DEVELOPER_GUIDE.md](./DEVELOPER_GUIDE.md)

---

## 🔐 الخصوصية

**PaperBridge يَحترم خصوصيتك بشكل مطلق:**

- ✅ **لا حسابات** — لا تسجيل دخول
- ✅ **لا سيرفرات** — كل شيء يعمل محلياً
- ✅ **لا تتبع** — لا Google Analytics، لا شيء
- ✅ **لا سحابة** — بياناتك في جهازك فقط
- ✅ **يعمل offline** — بعد التثبيت، لا يحتاج إنترنت

**أين تُحفظ بياناتك؟**
- **IndexedDB** (خرائط + قوالب)
- **localStorage** (ثيم + لغة)

**ماذا لو حذفت التطبيق؟**
- كل شيء يُمسح (سلوك متوقع)
- **احفظ نسخة** عبر: تصدير → JSON

---

## 🤝 المساهمة

نرحّب بالمساهمات! 🎉

### الإبلاغ عن خطأ

افتح [issue](../../issues/new) يحتوي على:
1. وصف المشكلة
2. خطوات إعادة الإنتاج
3. ما توقّعته vs ما حدث
4. لقطة شاشة (إن أمكن)
5. المتصفح + نظام التشغيل

### إرسال تحسين

```bash
# 1. Fork + clone
git clone https://github.com/YOUR_USERNAME/paperbridge.git

# 2. أنشئ branch
git checkout -b feature/my-feature

# 3. طوّر
npm run dev

# 4. اختبر
npm run build

# 5. افتح Pull Request
```

### قواعد الكود

| القاعدة | الوصف |
|---------|-------|
| **TypeScript strict** | لا `any` إلا للضرورة |
| **Feature-first** | الميزات في `features/` |
| **CSS Variables** | لا ألوان مباشرة |
| **i18n** | كل نص في `locales/` |
| **RTL-safe** | `inline-start` بدل `left` |
| **No breaking changes** | لـIndexedDB schema — استخدم migration |

---

## 🗺️ خارطة الطريق

### ✅ v2.0 (الحالي)
- [x] محرك الخريطة (React Flow)
- [x] محرر نص غني (TipTap) + صور
- [x] خرائط متعددة
- [x] قوالب جاهزة + مخصصة
- [x] تصدير/استيراد (PNG/PDF/JSON/MD/XMind)
- [x] بحث + وضع تركيز + عرض تقديمي
- [x] أيقونات احترافية (Lucide + Emoji)
- [x] طي الفروع + Auto Layout
- [x] تراجع/إعادة
- [x] ثيمات + i18n
- [x] Mobile UI + APK

### 🔜 v2.1 (قادم)
- [ ] مزامنة سحابية اختيارية (WebDAV / Dropbox)
- [ ] مشاركة كرابط (URL encoded)
- [ ] تعاون فوري (WebRTC)
- [ ] لغات إضافية (FR, ES, TR)
- [ ] مظهر PWA (تثبيت من المتصفح)

### 🚀 v3.0 (أفكار)
- [ ] ذكاء اصطناعي للاقتراحات
- [ ] Timeline mode
- [ ] Kanban view
- [ ] iOS build (Capacitor)
- [ ] Desktop app (Tauri)

---

## 📊 إحصائيات المشروع

| المقياس | القيمة |
|---------|--------|
| **ملفات TypeScript** | ~60 |
| **أسطر الكود** | ~12,000 |
| **ملفات CSS** | ~30 |
| **قوالب جاهزة** | 11 |
| **أيقونات Lucide** | 90+ |
| **رموز Emoji** | 140+ |
| **اللغات** | 2 |
| **ثيمات** | 3 |
| **سيرفرات** | 0 |

---

## 📄 الترخيص

هذا المشروع مرخّص تحت **MIT License** — انظر [`LICENSE`](./LICENSE)

**يمكنك:**
- ✅ الاستخدام التجاري
- ✅ التعديل
- ✅ التوزيع
- ✅ الاستخدام الخاص

**بشرط:**
- 📋 حفظ حقوق النشر + الترخيص

---

## 🙏 شكر وتقدير

هذا المشروع لم يكن ليُنجز بدون:

- 💙 **[React Flow](https://reactflow.dev)** — محرك الخريطة الرائع
- ✍️ **[TipTap](https://tiptap.dev)** — المحرر القابل للتمديد
- 🎨 **[Lucide](https://lucide.dev)** — أيقونات متسقة
- 🌍 **[i18next](https://www.i18next.com)** — دعم RTL سلس
- 💾 **[Dexie](https://dexie.org)** — IndexedDB بلا ألم
- 🔤 **[Cairo Font](https://fonts.google.com/specimen/Cairo)** — الخط العربي الأنيق

---

<div align="center">

### 🌉 PaperBridge

**صُنع بـ ❤️ للعالم العربي**

[⬆ العودة للأعلى](#-paperbridge) · [📖 دليل المطورين](./DEVELOPER_GUIDE.md) · [🐛 الإبلاغ عن خطأ](../../issues/new)

---

**"خرائطك، بياناتك، جهازك — لا شيء يغادرك."**

</div>
 
