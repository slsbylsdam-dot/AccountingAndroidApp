# تطبيق النظام المحاسبي الشامل (Android WebView)

## طريقة بناء ملف التثبيت (APK) من الجوال أو الكمبيوتر:

### الطريقة الأولى: من الجوال مباشرة عبر GitHub Actions (موصى بها ولا تحتاج كمبيوتر)
1. أنشئ مستودعاً جديداً على حسابك في **GitHub**.
2. ارفع محتويات مجلد `AccountingAndroid` إلى المستودع (وتأكد من وضع ملف `index (7).html` داخل المسار `app/src/main/assets/index.html`).
3. أضف ملف `.github/workflows/build-apk.yml` (مرفق جاهز داخل المشروع) ليقوم GitHub تلقائياً ببناء ملف `app-debug.apk` خلال دقيقتين وتحميله مباشرة على جوالك وتثبيته.

### الطريقة الثانية: عبر Android Studio على الكمبيوتر
1. افتح مجلد `AccountingAndroid` في برنامج **Android Studio**.
2. انسخ ملف `index (7).html` إلى `app/src/main/assets/index.html`.
3. من القائمة العلوية اختر: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. انقل ملف `app-debug.apk` الناتج إلى جوالك وقم بتثبيته.
