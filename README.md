# تطبيقات أحمد سراج

الصفحة دي هي الفهرس: كل تطبيق، آخر نسخة، ولينك الـAPK مباشرة.

| التطبيق | النسخة | الـAPK |
| --- | --- | --- |
| مكتبتي | 1.1.32 | [maktabati-1.1.32.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/maktabati-1.1.32/maktabati-1.1.32.apk) |
| كنترول (الصفين الأول والثاني الإعدادي) | 1.4.92 | [Control-1.4.92.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/control-1.4.92/Control-1.4.92.apk) |
| أعمال سنة / النتائج | 1.32.17 | [Results-1.32.17.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/results-1.32.17/Results-1.32.17.apk) |
| نوت | 1.3.0 | [Note-1.3.0-ce398d46.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/note-v1.3.0/Note-1.3.0-ce398d46.apk) |
| شؤون المعلمين | 1.0.33 | [shoun-moallemin-1.0.33.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/shoun-1.0.33/shoun-moallemin-1.0.33.apk) |
| Linkati | 1.8 | [links-1.8.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/linkati-1.8/links-1.8.apk) |
| شاتنج | 1.5.19 | [chatting-1.5.19-build39.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/chatting-1.5.19/chatting-1.5.19-build39.apk) |
| شطرنج | 1.0.4 | [Chess-1.0.4.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/chess-v1.0.4/Chess-1.0.4.apk) |
| x-o | 2.0 | [x-o-2.0.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/xo-2.0/x-o-2.0.apk) |
| كروت الحصص | 1.73 | [lessoncards-1.73-5072362a.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/lessoncards-1.73/lessoncards-1.73-5072362a.apk) |
| حصص زيادة | 1.0.14 | [hosas-zaeda-1.0.14.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/hosas-zaeda-1.0.14/hosas-zaeda-1.0.14.apk) |
| Quick | 1.26 | [Quick.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/quick-v1.26/Quick.apk) |
| AI Maker | 3.9.21 | [AI-Maker-3.9.21.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/aimaker-3.9.21/AI-Maker-3.9.21.apk) |
| SuperCam | لا يوجد APK عام حتى الآن | لا يوجد إصدار عام |
| حرب يوسف وياسين | 2.0 | [youssef-war-2.0.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/youssef-war-2.0/youssef-war-2.0.apk) |
| الساقية — إعدادي | 1.3.48 | [Sagia-1.3.48-75a3d36c.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/sagia-1.3.48/Sagia-1.3.48-75a3d36c.apk) |
| الساقية — ابتدائي | 1.0.48 | [sagia-primary-1.0.48-a37569b3-b6b5e640.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/sagia-primary-1.0.48/sagia-primary-1.0.48-a37569b3-b6b5e640.apk) |

## الكود والمفاتيح

- كود كل تطبيق في ريبوه الخاص (الجدول فوق — نفس الريبو).
- مفاتيح التوقيع في ريبو خاص منفصل: [app-build-keys](https://github.com/ahmedserag818-cloud/app-build-keys) — الباسوردات في الخزنة بس، مش في أي ريبو.

## كتالوج مكتبتي

- `maktabati/catalogue.json` — كتالوج كتب تطبيق «مكتبتي» (85 كتابًا: العنوان، القسم، السعر، اللينك، رابط الملف، الغلاف).
- `maktabati/covers/` — أغلفة الكتب.
- `maktabati/stats.json` — مشاهدات ومبيعات كل كتاب لكل متجر ({"updated":"YYYY-MM-DD","books":[{"title":"...","stores":{"gumroad":{"views":0,"sales":0}}}]})؛ التطبيق يعرضها تحت السعر لو موجودة.
- التطبيق بيقرأ الملف ده أول ما يفتح؛ لو `version` أحدث من اللي عنده بيطبق الكتب الجديدة تلقائيًا من غير APK جديد.
- لتحديث الكتالوج: عدّل `books_seed.json` في ريبو مكتبتي وشغّل `python3 publish_catalogue.py --push`.
