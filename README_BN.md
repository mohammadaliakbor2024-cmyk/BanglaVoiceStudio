# Bangla Voice Studio

এটি একটি Android starter project + নিরাপদ Node.js backend। ElevenLabs API key Android অ্যাপের মধ্যে রাখা হয় না; backend environment variable-এ রাখতে হবে।

## গুরুত্বপূর্ণ
- Voice ID: `OHhJ32z5ulznaiTfV1cI`
- Default model: `eleven_multilingual_v2`
- Output: MP3
- ElevenLabs-এর usage/credits এবং plan limits প্রযোজ্য। এটি unlimited বা free bypass করে না।
- এই ZIP একটি source project; এখানে compiled/tested APK নেই।

## Backend চালু করা
1. `backend` ফোল্ডার আলাদা Node.js hosting-এ deploy করুন (যেমন Render)।
2. Environment variables সেট করুন:
   - `ELEVENLABS_API_KEY` = আপনার গোপন API key
   - `ELEVENLABS_VOICE_ID` = `OHhJ32z5ulznaiTfV1cI`
   - `PORT` = hosting সাধারণত নিজে দেয়
3. `backend`-এর public HTTPS URL নোট করুন।

## Android অ্যাপে backend URL বসানো
`android/app/src/main/java/com/banglavoicestudio/MainActivity.kt`-এ `BACKEND_URL` পরিবর্তন করে আপনার backend URL দিন, যেমন `https://your-service.onrender.com/`।

## APK build
GitHub-এ project push করে Actions চালাতে পারেন, অথবা Android Studio-তে `android` ফোল্ডার খুলে Build > Build APK(s) ব্যবহার করতে পারেন।
GitHub Actions workflow `.github/workflows/android-apk.yml` APK artifact তৈরি করবে।

## নিরাপত্তা
API key কখনো Android source code, APK, GitHub repository, chat বা screenshot-এ রাখবেন না। Hosting-এর Environment/Secrets-এ রাখবেন।
