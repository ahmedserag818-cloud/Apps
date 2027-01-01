# تطبيقات أحمد سراج

الصفحة دي هي الفهرس: كل تطبيق، آخر نسخة، ولينك الـAPK مباشرة.

| التطبيق | النسخة | الـAPK |
| --- | --- | --- |
| كنترول (الصفين الأول والثاني الإعدادي) | 1.4.92 | [Control-1.4.92.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/control-1.4.92/Control-1.4.92.apk) |
| أعمال سنة / النتائج | 1.31.9 | [Results-1.31.9.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/results-1.31.9/Results-1.31.9.apk) |
| نوت | 1.3.0 | [Note-1.3.0-ce398d46.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/note-v1.3.0/Note-1.3.0-ce398d46.apk) |
| شاتنج | 1.5.19 | [chatting-1.5.19-build39.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/chatting-1.5.19/chatting-1.5.19-build39.apk) |
| شطرنج | 1.0.4 | [Chess-1.0.4.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/chess-v1.0.4/Chess-1.0.4.apk) |
| x-o | 2.0 | [x-o-2.0.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/xo-2.0/x-o-2.0.apk) |
| كروت الحصص | 1.45 | [kort-elhosas-1.45.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/kort-elhosas-1.45/kort-elhosas-1.45.apk) |
| Quick | 1.26 | [Quick-1.26.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/quick-v1.26/Quick-1.26.apk) |
| AI Maker | 49 (debug) | [aimaker-debug-v49-f1c3a91f.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/aimaker-v49/aimaker-debug-v49-f1c3a91f.apk) |
| SuperCam | debug | [SuperCam-debug.apk](https://github.com/ahmedserag818-cloud/SuperCam/releases/latest) |
| حرب يوسف وياسين | 2.0 | [youssef-war-2.0.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/youssef-war-2.0/youssef-war-2.0.apk) |
| الساقية — إعدادي | 1.3.48 | [Sagia-1.3.48-75a3d36c.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/sagia-1.3.48/Sagia-1.3.48-75a3d36c.apk) |
| الساقية — ابتدائي | 1.0.48 | [sagia-primary-1.0.48-a37569b3-b6b5e640.apk](https://github.com/ahmedserag818-cloud/Apps/releases/download/sagia-primary-1.0.48/sagia-primary-1.0.48-a37569b3-b6b5e640.apk) |

## الكود والمفاتيح

- كود كل تطبيق في ريبوه الخاص (الجدول فوق — نفس الريبو).
- مفاتيح التوقيع في ريبو خاص منفصل: [app-build-keys](https://github.com/ahmedserag818-cloud/app-build-keys) — الباسوردات في الخزنة بس، مش في أي ريبو.

## ملاحظة عن التثبيت

- AI Maker وSuperCam النسخ المرفوعة منهم **debug**. أول نسخة موقّعة بمفتاح إصدار هتتثبت من جديد (حذف القديم مرة واحدة) — احفظ أي بيانات جوه التطبيقين قبل التثبيت.
- باقي التطبيقات موقّعة بمفاتيح إصدار ثابتة، فالتحديثات بتركب فوق بعضها.

## كتالوج مكتبتي

- `maktabati/catalogue.json` — كتالوج كتب تطبيق «مكتبتي» (85 كتابًا: العنوان، القسم، السعر، اللينك، رابط الملف، الغلاف).
- `maktabati/covers/` — أغلفة الكتب.
- `maktabati/stats.json` — مشاهدات ومبيعات كل كتاب لكل متجر ({"updated":"YYYY-MM-DD","books":[{"title":"...","stores":{"gumroad":{"views":0,"sales":0}}}]})؛ التطبيق يعرضها تحت السعر لو موجودة.
- التطبيق بيقرأ الملف ده أول ما يفتح؛ لو `version` أحدث من اللي عنده بيطبق الكتب الجديدة تلقائيًا من غير APK جديد.
- لتحديث الكتالوج: عدّل `books_seed.json` في ريبو مكتبتي وشغّل `python3 publish_catalogue.py --push`.
