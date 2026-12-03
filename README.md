# Arena WebView (Android)

غلاف Android أصلي يفتح https://arena.ai/ في نافذة مستقلة بدون شريط متصفح.

## المواصفات
- الحزمة: `ai.arena.webview`
- minSdk 24 / targetSdk 34 / compileSdk 34
- Kotlin 1.9.22 / AGP 8.2.2 / JDK 17
- بدون أي اعتماديات خارجية (WebView من النظام)
- JavaScript + DOM storage + Database + mixed content
- إدارة زر الرجوع داخل صفحات الموقع
- دورة حياة WebView (onResume/onPause/onDestroy)

## البناء

### 1) GitHub Actions (بدون جهاز)
ارفع المشروع إلى مستودع GitHub ثم:
- تلقائياً عند push إلى `main`
- أو يدوياً: تبويب Actions ← `Build APK` ← Run workflow

الناتج: Artifact باسم `arena-apk` يحتوي `app-debug.apk`.

### 2) محلياً (يتطلب Android SDK)
```bash
export ANDROID_HOME=$HOME/Android/Sdk
./gradlew assembleDebug   # أو: gradle assembleDebug
```
الناتج: `app/build/outputs/apk/debug/app-debug.apk`

## التثبيت على الهاتف
```bash
adb install -r app-debug.apk
```
أو انسخ APK إلى الهاتف وفعّل "تثبيت من مصادر غير معروفة".

## تغيير الرابط
`app/src/main/java/ai/arena/webview/MainActivity.kt` ← الثابت `START_URL`.
