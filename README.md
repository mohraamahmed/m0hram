# 🎓 نظام الامتحانات الإلكتروني

نظام إلكتروني متكامل لإدارة الامتحانات والاختبارات عبر الإنترنت.

## ✨ المميزات

- ✅ إدارة كاملة للأسئلة (اختيار من متعدد، صح وخطأ، أسئلة مقالية)
- ✅ تصحيح تلقائي للأسئلة المقالية مع إجابة نموذجية
- ✅ تصحيح يدوي للأسئلة المقالية من لوحة الأدمن
- ✅ مؤقت زمني للامتحان مع تحذيرات
- ✅ إحصائيات شاملة للنتائج
- ✅ تصدير النتائج إلى Excel
- ✅ واجهة عربية متجاوبة (تعمل على الموبايل والتابلت)
- ✅ تخزين مركزي على Supabase (يدعم 1000+ طالب)
- ✅ رسائل مخصصة حسب الدرجات
- ✅ نظام حذف واسترجاع النتائج

## 📁 الملفات

- `admin.html` - لوحة تحكم الأدمن (إدارة الأسئلة، النتائج، الإحصائيات)
- `student.html` - صفحة الطالب (الدخول وعمل الامتحان)
- `whatsapp.png` - أيقونة التواصل

## 🚀 الروابط السريعة

إذا كان المشروع مرفوع على GitHub Pages:

- **صفحة الأدمن:** `https://YOUR_USERNAME.github.io/REPO_NAME/admin.html`
- **صفحة الطالب:** `https://YOUR_USERNAME.github.io/REPO_NAME/student.html`

## ⚙️ الإعداد

### 1. إنشاء مشروع Supabase

1. اذهب إلى [Supabase](https://supabase.com) وأنشئ حساب
2. أنشئ مشروع جديد
3. من Settings > API انسخ:
   - Project URL
   - anon public key

### 2. إنشاء الجداول

في SQL Editor، نفّذ:

```sql
-- جدول الامتحانات
create table exams (
  id uuid primary key default gen_random_uuid(),
  title text,
  duration_minutes int,
  is_active boolean default false,
  created_at timestamp default now()
);

-- جدول الأسئلة
create table questions (
  id uuid primary key default gen_random_uuid(),
  exam_id uuid references exams(id) on delete cascade,
  type text check (type in ('mcq','tf','essay')),
  question text not null,
  options jsonb,
  correct_answer text,
  model_answer text,
  created_at timestamp default now()
);

-- جدول النتائج
create table results (
  id uuid primary key default gen_random_uuid(),
  exam_id uuid references exams(id) on delete cascade,
  student_name text,
  student_id text,
  score int,
  total int,
  answers jsonb,
  essay_grades jsonb,
  final_score int,
  final_total int,
  created_at timestamp default now()
);

-- تفعيل Row Level Security
alter table exams enable row level security;
alter table questions enable row level security;
alter table results enable row level security;

-- سياسات الأمان (للقراءة العامة)
create policy public_read_exams on exams for select using (true);
create policy public_read_questions on questions for select using (true);
create policy insert_results on results for insert with check (true);
```

### 3. إضافة المفاتيح في الملفات

افتح `admin.html` و `student.html` وحدّث:
- `SUPABASE_URL` → Project URL من Supabase
- `SUPABASE_ANON` → anon public key من Supabase

## 📖 طريقة الاستخدام

### للأدمن:
1. افتح `admin.html`
2. أدخل كلمة المرور (الافتراضية: `admin123`)
3. أضف الأسئلة من تبويب "إدارة الأسئلة"
4. اضبط الإعدادات من تبويب "إعدادات الامتحان"
5. فعّل الامتحان بالضغط على "بدء الامتحان"
6. شاهد النتائج من تبويب "نتائج الطلاب"

### للطالب:
1. افتح `student.html`
2. أدخل الاسم الكامل ورقم الطالب (11 رقم يبدأ بـ 01)
3. ابدأ الامتحان
4. أجب على الأسئلة وارسل النتيجة

## 🔒 الأمان

- كلمة مرور الأدمن محفوظة محلياً (يمكن تغييرها)
- البيانات محفوظة في Supabase (آمنة ومشفرة)
- لا توجد بيانات حساسة في الكود المصدري

## 👨‍💻 المطور

**أحمد محرم**

للتواصل: [واتساب](https://wa.me/201005209667)

---

⭐ إذا أعجبك المشروع، لا تنسى عمل Star على GitHub!

