صرف Android موبائل سے APK بنانے کا طریقہ

1) ZIP کو extract کریں۔
2) GitHub پر مفت اکاؤنٹ بنائیں/سائن اِن کریں: https://github.com
3) New repository بنائیں، نام N9999-Signal-Tool رکھیں، Public یا Private منتخب کرکے Create repository دبائیں۔
4) Add file > Upload files کھولیں۔ ZIP کو extract کرنے کے بعد N9999_Android_Project فولڈر کے اندر کی تمام فائلیں اور .github فولڈر سمیت اپ لوڈ کریں۔ صرف ZIP اپ لوڈ نہ کریں۔ Commit changes دبائیں۔
5) Repository میں Actions ٹیب کھولیں۔ Build N9999 APK workflow منتخب کریں اور Run workflow دبائیں۔
6) Build مکمل ہونے پر اسی workflow run کو کھولیں۔ نیچے Artifacts میں N9999-Signal-Tool-APK ڈاؤنلوڈ کریں۔
7) ڈاؤنلوڈ ZIP کھول کر app-debug.apk نکالیں، اس پر ٹیپ کریں اور Android کے Install unknown apps اجازت دے کر انسٹال کریں۔

اگر فائل اپ لوڈ کرتے وقت .github فولڈر نظر نہ آئے تو GitHub موبائل براؤزر میں Desktop site آن کریں۔

اہم: یہ صرف موجودہ ہسٹری/اعدادوشمار والے ٹول کی Android ایپ بناتا ہے۔ گیم کا خفیہ/غیر دستیاب ڈیٹا نہیں پڑھتا اور اگلا crash multiplier یقینی طور پر نہیں بتا سکتا۔
