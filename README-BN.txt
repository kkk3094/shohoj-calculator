সহজ ক্যালকুলেটর — Android APK Build Project

APK বানানোর সহজ পদ্ধতি:
১) GitHub-এ নতুন repository তৈরি করুন (যেমন: shohoj-calculator)।
২) এই ZIP extract করে ভেতরের সব ফাইল ও ফোল্ডার repository-র main branch-এ upload করুন।
৩) GitHub repository-র Actions ট্যাবে যান।
৪) 'Build Android APK' workflow চালু/সম্পন্ন হলে workflow run খুলুন।
৫) নিচের Artifacts অংশ থেকে 'Shohoj-Calculator-APK' ডাউনলোড করুন।
৬) ZIP extract করে app-debug.apk ফোনে ইনস্টল করুন। প্রথমবার Android Settings থেকে 'Install unknown apps' অনুমতি দিতে হতে পারে।

নোট:
- এটি unsigned debug APK; নিজের ফোনে পরীক্ষা/ইনস্টল করার জন্য।
- Play Store-এ প্রকাশের জন্য আলাদা signed release build ও Play Console সেটআপ লাগবে।
- GitHub account/repository ব্যবহারকারীর নিজের হতে হবে; এই project ZIP একাই APK নয়।
