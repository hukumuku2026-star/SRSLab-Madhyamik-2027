SRSLab Madhyamik 2027 — APK Build

এই ZIP-এ মূল Android project-এর সঙ্গে GitHub Actions build workflow যোগ করা হয়েছে।
এই পরিবেশে Android SDK/Gradle নেই এবং build server download করার network access-ও নেই,
তাই এখানে সরাসরি APK compile করা সম্ভব হয়নি।

APK পাওয়ার সহজতম উপায়:
1. https://github.com এ sign in করুন।
2. New repository তৈরি করুন (Public বা Private)।
3. এই ZIP extract করে ভেতরের সব ফাইল repository-তে upload/commit করুন।
   .github ফোল্ডারটিও অবশ্যই upload করবেন।
4. GitHub repository-র Actions tab খুলুন।
5. "Build Android APK" workflow নির্বাচন করে "Run workflow" চাপুন।
6. Build শেষ হলে নিচে Artifacts-এ "SRSLab-Madhyamik-2027-APK" পাবেন।
7. Artifact download করে ZIP extract করুন। ভেতরে app-debug.apk থাকবে।
8. APK ফোনে পাঠিয়ে install করুন। ফোনে unknown-app install permission চাইলে অনুমতি দিন।

নোট: এটি debug APK। Play Store release-এর জন্য আলাদা signed release build প্রয়োজন।
