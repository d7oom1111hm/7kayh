حكاية — نسخة الفريق

1. افتح https://console.firebase.google.com/ وأنشئ مشروعًا.
2. من Build > Authentication > Get started > Sign-in method فعّل Email/Password.
3. من Build > Realtime Database > Create Database اختر Locked mode.
4. افتح تبويب Rules، والصق محتوى database.rules.json كاملًا ثم Publish.
5. من Project settings > General > Your apps أضف تطبيق Web، وانسخ كائن firebaseConfig. افتح firebase-config.js واستبدل null بالكائن فقط (من { إلى }). أضف databaseURL من أعلى تبويب Data إذا لم يكن موجودًا. لا تضع كلمات مرور أو مفاتيح حساب الخدمة في الملفات.
6. من Authentication > Users > Add user أنشئ حسابًا منفصلًا لكل عضو، وانسخ User UID لكل منهم.
7. في Realtime Database > Data أضف عقدة members من الجذر، ثم داخلها مفتاحًا يساوي UID لكل عضو وقيمته true من نوع Boolean (ليست النص "true"). لا تستورد ملفًا يستبدل جذر قاعدة بيانات تحتوي بيانات أخرى.
   مثال لشكل البيانات فقط:
   members
      UID_عضو_1: true
      UID_عضو_2: true
8. ارفع index.html و firebase-config.js إلى جذر مستودع GitHub. Settings > Pages > Deploy from a branch > main > / (root) > Save.
9. في Authentication > Settings > Authorized domains أضف نطاق موقعك USERNAME.github.io (دون https أو مسار).
10. افتح رابط Pages وأدخل حسابك. اطلب من عضو آخر الدخول بحسابه من متصفح آخر، وأضف شخصية للتأكد من ظهورها لديه.

إذا لم تضبط firebase-config.js يعمل الموقع محليًا فقط. بعد ضبطه، يتطلب الدخول المصرح به. جميع الأعضاء المصرح لهم يمكنهم إضافة وتعديل وحذف كل مشاريع الفريق؛ لا توجد صلاحيات تحرير منفصلة. لا تُعطِ أعضاء الفريق صلاحيات إدارة Firebase. لإلغاء دخول عضو احذف UID من members. التغييرات في عناصر مختلفة تندمج، وعند تعديل نفس العنصر يظهر تنبيه عند اكتشاف تغيير سابق، لكن لا يوجد محرر حرفي تعاوني مثل Google Docs. عند فقد الاتصال لا تغلق الصفحة قبل اكتمال المزامنة؛ صدّر نسخة احتياطية دوريًا.
