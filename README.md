<div dir="rtl">

<p align="center">
  <img src="branding/logo.svg" width="96" alt="شعار Nakhla Tweak">
</p>

<h1 align="center">Nakhla Tweak</h1>

<p align="center">
  أداة عربية لتحسين ويندوز والرام والألعاب، تشتغل من PowerShell بأمر واحد.<br>
  كل تعديل ينحفظ قبل ما يتغيّر، وتقدر ترجّعه بضغطة.<br>
  كانت تسمى Blazma Tweak سابقاً.
</p>

<p align="center">
  <a href="https://github.com/mr-kateba/Blazma-Tweak/releases/latest"><img src="https://img.shields.io/github/v/release/mr-kateba/Blazma-Tweak?label=%D8%A7%D9%84%D8%A5%D8%B5%D8%AF%D8%A7%D8%B1&color=F5C518" alt="الإصدار"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/mr-kateba/Blazma-Tweak?label=%D8%A7%D9%84%D8%AA%D8%B1%D8%AE%D9%8A%D8%B5" alt="الترخيص"></a>
</p>

---

## التشغيل

افتح **PowerShell كمسؤول** (كليك يمين على زر ابدأ ← **Terminal (Admin)**) والصق:

```powershell
irm mr-kateba.github.io/tweak | iex
```

أو نزّل الملف من [آخر إصدار](https://github.com/mr-kateba/Blazma-Tweak/releases/latest)، أو ثبّته من [مشغّل Nakhla](https://github.com/mr-kateba/blazma-launcher-releases/releases/latest).

## وش فيه؟

- **100 تحسين** في 9 أقسام (الألعاب، الأداء، الرام، الخصوصية، الواجهة، الشبكة، التحديثات، الخدمات، الطاقة)، كل واحد بزر تشغيل وإطفاء ودرجة خطورة.
- **«افحص جهازي»:** يقترح التحسينات المناسبة لرامك وقرصك ونوع جهازك.
- **تحسين بضغطة:** أساسي وآمن، للألعاب، أقصى أداء.
- **التطبيقات وبدء التشغيل:** احذف تطبيقات ويندوز الزايدة (وترجّعها من المتجر)، وطفّ البرامج اللي تشتغل مع الجهاز بدون حذف.
- **الرام، الطاقة، التنظيف، الشبكة:** تنظيف الرام بضغطة أو تلقائياً، خطة «الأداء الأقصى»، تنظيف الملفات المؤقتة، DNS وقياس البنق.
- **النسخ والتراجع:** نقطة استعادة قبل أول تعديل، وزر يرجّع كل شي مثل ما كان.
- **عربي أو إنجليزي.**

## أوامر بدون واجهة

```powershell
$bt = [ScriptBlock]::Create((irm mr-kateba.github.io/tweak))
& $bt -Preset recommended          # المقترح لجهازك (أو basic / gaming / max)
& $bt -Apply gaming.dvr,ui.ext     # تحسينات بالاسم
& $bt -Undo all                    # تراجع عن كل شي
& $bt -Config my-settings.json     # ملف صدّرته من البرنامج (يقبل ملفات Blazma Tweak القديمة)
& $bt -List                        # كل التحسينات وحالتها
```

## صور

<p align="center"><img src="docs/screenshots/home_ar.png" width="760" alt="الرئيسية"></p>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/tweaks_ar.png" alt="التحسينات"><br>التحسينات</td>
    <td align="center"><img src="docs/screenshots/memory_ar.png" alt="الرام"><br>الرام</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/apps_ar.png" alt="التطبيقات"><br>التطبيقات</td>
    <td align="center"><img src="docs/screenshots/clean_ar.png" alt="التنظيف"><br>التنظيف</td>
  </tr>
</table>

## الخصوصية والأمان

- البرنامج ما يرسل أي بيانات، وكل الكود مفتوح هنا.
- كل تعديل يحفظ القيمة القديمة في `%LOCALAPPDATA%\NakhlaTweak\backup.json`، والتراجع يرجّعها بالضبط. السجل في `log.txt` بنفس المجلد.
- لو كنت تستخدم Blazma Tweak، أول تشغيل **ينسخ** نسخك الاحتياطية وإعداداتك من `%LOCALAPPDATA%\BlazmaTweak` (ما يحذف المجلد القديم)، فالتراجع عن تعديلاتك القديمة يشتغل عادي.
- التحسينات «الخبير» تطلب تأكيد قبل التطبيق.

## البناء من المصدر

```powershell
./tests/run.ps1                                    # يبني ويفحص (ما يغيّر شي في الجهاز)
./build.ps1                                        # dist/NakhlaTweak.ps1 + نسخة مطابقة BlazmaTweak.ps1
./dist/NakhlaTweak.ps1 -DryRun -NoElevate          # تشغيل تجريبي: يسجّل بدل ما يطبّق
./dist/NakhlaTweak.ps1 -DryRun -NoElevate -Shot shots   # يصوّر كل الصفحات
```

`src/core.ps1` المحرك، `src/main.ps1` و`src/ui.xaml` الواجهة (WPF)، `config/tweaks.json` التحسينات، `config/strings.json` النصوص.

## الترخيص

MIT. قائمة التطبيقات مستوحاة من [Win11Debloat](https://github.com/Raphire/Win11Debloat) وبعض التحسينات من [Sophia Script](https://github.com/farag2/Sophia-Script-for-Windows) (MIT) — التفاصيل في [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

</div>

---

## English

**Nakhla Tweak** (formerly Blazma Tweak) is a free, open-source Windows tuning tool with an Arabic and English interface: 100 reversible tweaks, a PC scan that recommends what fits your hardware, app removal, a startup manager, a live RAM page, power plans, cleanup, DNS and network tools, restore points and full undo. Nothing is sent anywhere.

Run `irm mr-kateba.github.io/tweak | iex` in an administrator PowerShell, or download `NakhlaTweak.ps1` from the [latest release](https://github.com/mr-kateba/Blazma-Tweak/releases/latest) (`BlazmaTweak.ps1` there is the same file, kept for old links).

<p align="center"><img src="docs/screenshots/home_en.png" width="760" alt="Home"></p>

Data lives in `%LOCALAPPDATA%\NakhlaTweak`. On first start it copies `backup.json`, `apps.json` and `settings.json` from `%LOCALAPPDATA%\BlazmaTweak` (the old folder is left as is); if both folders have a backup, they are merged and the older snapshot of each tweak is kept, so undo restores the original values. Settings files exported by Blazma Tweak can still be imported.

Build: `./tests/run.ps1` (builds and checks; changes nothing on the PC). MIT licence.
