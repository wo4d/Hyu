ATOMI ANDROID BUILDER (PHONE-FRIENDLY)

এই kit দিয়ে GitHub Actions-এ Android APK এবং customized full source ZIP তৈরি হবে। আপনার ফোনে Android Studio/PC লাগবে না।

কী বদলাবে:
- Android app-এর নাম হবে Atomi।
- Android account menu থেকে YouTube Sign in, Token login, Channel switch এবং Logout অপশনগুলো লুকানো হবে।
- Music playback, player design, library, settings, statistics এবং অন্য integrations রাখা হবে।
- Original app icon ও source-এর LICENSE/copyright notice রাখা হবে।
- Debug APK-এর package id হবে com.metrolist.music.debug; এটি official Metrolist app-এর পাশাপাশি ইনস্টল হতে পারবে।

একবারের GitHub setup:
1. GitHub-এ নতুন repository তৈরি করুন, নাম দিন Atomi। (Public রাখলে GitHub Actions-এর ব্যবহার সহজ/ফ্রি হতে পারে।)
2. এই ZIP extract করুন।
3. আপনার Atomi repository-তে .github/workflows/atomi-build.yml path-এ workflow file upload করুন।
4. Repository root-এ apply_atomi.py file-টিও upload করুন।
5. GitHub repository-এর Actions tab খুলুন।
6. বাম পাশ থেকে “Atomi Android Build” নির্বাচন করে “Run workflow” চাপুন।
7. Build সফল হলে run-এর নিচে “Atomi-Android-and-Source” artifact download করুন।
8. Artifact ZIP-এর মধ্যে Atomi.apk এবং Atomi-source-code.zip থাকবে।

নোট:
- এই kit upstream MetrolistGroup/Metrolist-এর main branch থেকে build করে। Build সময় upstream source পরিবর্তিত হয়ে patch না মিললে workflow নিরাপদে fail করবে; ভুলভাবে code বদলাবে না।
- এটি Debug APK, release-signed APK নয়। Android-এ APK install করার সময় “Install unknown apps” অনুমতি চাইতে পারে।
- Metrolist GPL-3.0 licensed; customized source share করলে original LICENSE এবং copyright/attribution notice অক্ষত রাখবেন।
