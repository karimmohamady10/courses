# SQL وقواعد البيانات من الصفر

> 8 دروس: الجداول، SELECT والفلترة، التجميع، JOIN، التعديل الآمن، التصميم، Views، ومشروع تحليل متجر

| | |
|---|---|
| **المستوى** | مبتدئ |
| **عدد الدروس** | 8 |
| **المدة الكلية** | 8 دروس · ~60 دقيقة فيديو · 12–16 ساعة تطبيق |
| **المتطلبات** | كمبيوتر وأداة SQLite، ومفيش حاجة تانية |
| **آخر تحديث** | 28 ديسمبر 2026 |

## الكورس ده لمين

- مبتدئ في قواعد البيانات
- محلل بيانات مبتدئ
- مسؤول تشغيل أو مبيعات
- ومبرمج عايز يبني على أساس صح

## هتطلع منه بإيه

1. تفهم الجدول
2. تكتب SELECT
3. تجمّع وترتب
4. تربط جداول
5. تعدل بأمان
6. تصمم علاقات
7. تعمل View
8. تحلل متجر

## محتويات الحزمة

- 🎬 فيديو لكل درس (1080p) + شرائح PDF — في [صفحة الإصدار](https://github.com/karimmohamady10/courses/releases/tag/sql-basics-v2)
- 📓 ورك بوك PDF: ورقة عمل لكل درس + قوالب + خطة 30 يوم + رِبرِك تقييم
- ✅ كويز لكل درس (5 أسئلة) + مفتاح إجابة بشرح (`quiz.pdf` / `quiz.json`)
- 🖼️ غلاف الكورس (`cover.png`) + خطة النشر (`marketing.md`)
- 📝 نص كل درس مكتوب في `lessons/` — تقدر تقراه بدل الفيديو

## خريطة الكورس

| # | الدرس | المدة | فيديو | شرائح | نص |
|---|---|---|---|---|---|
| 1 | قاعدة البيانات والجداول | 9 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-01.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-01-slides.pdf) | [نص](lessons/01-الجداول.md) |
| 2 | SELECT والفلترة | 9 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-02.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-02-slides.pdf) | [نص](lessons/02-الفلترة.md) |
| 3 | الترتيب والتجميع | 9 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-03.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-03-slides.pdf) | [نص](lessons/03-التجميع.md) |
| 4 | JOIN بين الجداول | 9 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-04.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-04-slides.pdf) | [نص](lessons/04-الربط.md) |
| 5 | التعديل وأمانه | 9 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-05.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-05-slides.pdf) | [نص](lessons/05-التعديل.md) |
| 6 | العلاقات والتصميم البسيط | 9 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-06.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-06-slides.pdf) | [نص](lessons/06-التصميم.md) |
| 7 | Views ووظائف | 9 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-07.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-07-slides.pdf) | [نص](lessons/07-views.md) |
| 8 | مشروع: تحليل بيانات متجر | 10 د | [فيديو](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-08.mp4) | [شرائح](https://github.com/karimmohamady10/courses/releases/download/sql-basics-v2/sql-basics-lesson-08-slides.pdf) | [نص](lessons/08-المشروع.md) |

## إزاي تدرس الكورس

1. اتفرج على فيديو الدرس مرة، وبعدين اقرا النص لو حبيت تراجع.
2. افتح ورك بوك الكورس واعمل ورقة الدرس.
3. حل الكويز، وراجع مفتاح الإجابة.
4. ما تعديش درس قبل ما تحقق معيار نجاح التمرين.

## التقييم

- كويز كل درس: 5 أسئلة (20% من التقييم).
- تمارين الورك بوك: 40%.
- المشروع النهائي: 40%.

## المشروع النهائي

سلّم مشروع تحليل متجر: أربع جداول (عملاء، طلبات، بنود، منتجات) بمفاتيح وعلاقات، وخمس استعلامات (إجمالي المبيعات، أفضل عميل، الشهر الأقوى، منتج بلا مبيعات، متوسط الطلب)، وملخص بأرقام مفسرة، ورقم واحد على الأقل متحقق بحساب يدوي.

## المصادر العامة


> المعلومات والأرقام اتأكدت من المصادر الرسمية بتاريخ ديسمبر 2026، وبتتغير مع الوقت. راجع الموقع الرسمي قبل أي قرار.
