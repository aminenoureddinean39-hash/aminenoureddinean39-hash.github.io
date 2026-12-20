# aminenoureddinean39-hash.github.io

جذر النطاق لتطبيق «مُرتقى» (https://aminenoureddinean39-hash.github.io/murtaqa/).

- `.well-known/assetlinks.json`: ربط تطبيق أندرويد `app.murtaqa` بالموقع (Digital Asset Links)، ليفتح بلا شريط متصفّح.
  يحمل بصمتَي SHA-256: مفتاح الرفع، ومفتاح توقيع Google Play (من Play Console ← سلامة التطبيق ← توقيع التطبيق).
- `.nojekyll`: كي ينشر GitHub Pages مجلّد `.well-known` (Jekyll يتجاهل المجلّدات التي تبدأ بنقطة).
- `index.html`: يحوّل جذر النطاق إلى التطبيق.
