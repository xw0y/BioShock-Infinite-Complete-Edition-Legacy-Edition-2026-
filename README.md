# BioShock Infinite — Complete Edition (Legacy Edition 2026) | التعريب العربي الاحترافي

<div align="center">

**تعريب عربي احترافي شامل للعبة BioShock Infinite: Complete Edition (Legacy Edition 2026)**  
**اللعبة الأساسية + Clash in the Clouds + Burial at Sea (Ep 1 & Ep 2) + الحزم الإضافية**

إعداد وإخراج: **X_w0y**

</div>

---

## المميزات
- **دعم عربي أصيل بدقة فائقة (`DefineFont3 — 20480 EM`):** بدون أي تبكسل أو مربعات مفقودة.
- **نظام طباعي ثنائي (Dual-Font Typography):**
  - العناوين والأهداف: **Amiri Bold**
  - القوائم والحوارات والترجمات: **Noto Sans Arabic Bold** (بميلان سينمائي خفيف ووضوح عالٍ)
  - مع الحفاظ التام على الخط اللاتيني الأصلي **`Steelfish`**.
- **تكبير تلقائي لترجمة الحوارات على شاشات 1080p / 2K / 4K / Ultrawide** (مدمج عبر `DefaultUI.ini` + أداة `Enable_Subtitle_Scale.bat` بضغطة زر).
- **توحيد المصطلحات مع ثلاثية BioShock (1 & 2 & Infinite):** عبر معجم موحّد يراعي الفارق بين **كولومبيا (1912)** و**رابتشر (1958–1968)**.
- **معالجة RTL/BiDi متكاملة لـ Unreal Engine 3:** حماية كاملة لجميع هياكل `(Subtitle=(...))` و`(Field="...")` والمتغيرات (`%s`, `%d`, `<...>`, `{...}`, `[Enter]`, `[Esc]`)، مع ترتيب أسطر سليم من الأعلى إلى الأسفل للفوكسوفونات واللافتات وأوصاف الفصول والأهداف.
- **تغطية فعلية شاملة (`99.93%` من ملفات `.int`):**

| المحتوى | التغطية الموثقة | الحالة |
|---|---:|---|
| **القوائم والإعدادات والواجهات (`base_core_ui`)** | `1,282 / 1,295` | ✅ *(الباقي `GFxUI.int`)* |
| **حوارات وترجمات الأساسية (`base_vo_sub`)** | `2,281 / 2,281` | ✅ **100%** |
| **الأسلحة والفيجور والعتاد والمراحل (`base_other`)** | `9,311 / 9,311` | ✅ **100%** |
| **Clash in the Clouds (`DLCA`)** | `4,944 / 4,954` | ✅ **99.8%** |
| **Burial at Sea — Episode 1 (`DLCB`)** | `5,133 / 5,133` | ✅ **100%** |
| **Burial at Sea — Episode 2 (`DLCC`)** | `9,022 / 9,022` | ✅ **100%** |
| **الحزم الإضافية الفرعية (`dlc_bonus`)** | `5 / 5` | ✅ **100%** |
| **رسائل المحرك والنظام (`Engine`)** | `907 / 907` | ✅ **100%** |
| **فحص الجودة الآلي (`10/10`)** | **`32,885` سطراً / `705` ملفات** | **`0` أخطاء / `0` محارف مفقودة** ✅ |

---

## التوافق
- **الإصدار المستهدف حصراً:** `BioShock Infinite — Complete Edition (Legacy Edition 2026)` — `Changelist=29795` (`Nov 12 2026`, `CookedPCConsole_FR`).
- **لا يُنصح باستخدامه على إصدار 2013 القديم** دون تحقق منفصل من تطابق الحزمة `GFxFonts_INT_SF.xxx`.

---

## طريقة التثبيت
1. فُكّ ضغط ملف **`BioShock_Infinite_Legacy_Arabic_by_X_w0y.zip`** مباشرةً داخل مجلد اللعبة الرئيسي:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\BioShock Infinite\
   ```
2. وافق على استبدال الملفات عند الطلب *(الحزمة تتضمن تلقائياً `XGame\Config\DefaultUI.ini` مفعّلاً عليه تكبير الترجمة)*.
3. *(فقط إذا كنت قد شغّلت اللعبة مسبقاً قبل تثبيت التعريب)*: اضغط ضغطتين على ملف **`Enable_Subtitle_Scale.bat`** داخل مجلد اللعبة لتحديث إعداداتك القديمة (`XUI.ini`) تلقائياً بضغطة زر.
4. شغّل اللعبة واستمتع!

## طريقة الاستعادة للأصل
من Steam: كليك يمين على اللعبة ← **Properties** ← **Installed Files** ← **Verify integrity of game files**.

---

## ملاحظات شفافة
- **نصوص الـ 17 مقتنىً سردياً جديداً (Legacy 2026):** مضمّنة داخلياً في الحزمة الثنائية `XGame\CookedPCConsole_FR\Startup.xxx` (رسائل الالتقاط الخاصة بها معرّبة بالكامل في `Arc_NarrCollectibles_Pickup.INT`).
- **خط ترجمات فيديوهات Bink في *Burial at Sea Ep 2*:** `DLCCSubtitleFont_INT_SF.xxx` (أطلس نسيج `PF_DXT5` منفصل عن Scaleform).
- **بعض الكتابات الجدارية المنحوتة كأجسام/أنسجة 3D** في بيئة اللعبة تبقى كما هي للحفاظ على الأصل الفني.

---

## الحقوق والشكر
- **التعريب والإشراف:** `X_w0y`
- **الخطوط المستخدمة:** [Amiri](https://github.com/aliftype/amiri) و[Noto Sans Arabic](https://fonts.google.com/noto/specimen/Noto+Sans+Arabic) (رخصة SIL Open Font License 1.1).
- جميع حقوق اللعبة الأصلية وملفاتها محفوظة لـ **Irrational Games / 2K Games / Take-Two Interactive**.
