# MITHU VOTER SEARCH — সেটআপ নির্দেশিকা

এটি একটি **ডিপ্লয়মেন্ট-প্রস্তুত সোর্স কোড প্যাকেজ**, এখনো লাইভ ওয়েবসাইট নয়। Supabase ও hosting সংযোগ এবং পরীক্ষা শেষ হলে এটি অনলাইনে চালু হবে।

## কী আছে
- ইমেইল/পাসওয়ার্ড রেজিস্ট্রেশন ও লগইন
- পাসওয়ার্ড রিসেট ইমেইল
- অ্যাডমিন ও সাধারণ ইউজার ভূমিকা
- অ্যাডমিনের ফাইল আপলোড/ডিলিট
- অনুমোদিত ইউজারের ডকুমেন্ট তালিকা ও শিরোনাম/ফাইলের নাম দিয়ে সার্চ
- PDF, DOC/DOCX, XLS/XLSX, JPG/PNG; সর্বোচ্চ ২৫ MB
- ব্যক্তিগত/private storage এবং স্বল্পমেয়াদি signed download link
- মোবাইল ও ডেস্কটপ responsive layout

## ১) Supabase তৈরি
1. https://supabase.com এ নিজের অ্যাকাউন্ট খুলুন।
2. New project তৈরি করুন এবং project URL ও anon/public key নিন।
3. SQL Editor-এ `supabase/schema.sql`-এর সম্পূর্ণ SQL রান করুন।
4. Authentication > URL Configuration-এ আপনার ওয়েবসাইটের URL এবং localhost development URL যোগ করুন।
5. Authentication > Providers-এ Email চালু রাখুন।

## ২) নিজের কম্পিউটারে চালানো
Node.js LTS ইনস্টল থাকতে হবে।
1. এই ZIP extract করুন।
2. `.env.example` কপি করে `.env` নাম দিন।
3. `.env`-এ Supabase Project URL ও anon key বসান।
4. Terminal-এ project folder খুলে চালান:
   `npm install`
   `npm run dev`
5. ব্রাউজারে Vite যে local URL দেখাবে সেটি খুলুন।

## ৩) নিজের অ্যাকাউন্টকে Admin করা
প্রথমে ওয়েবসাইটে নিজের ইমেইল দিয়ে account তৈরি করুন। তারপর Supabase SQL Editor-এ নিচের কমান্ড চালান (নিজের ইমেইল বসিয়ে):
`update public.profiles set role='admin', active=true where email='YOUR-EMAIL-HERE';`
এরপর লগআউট করে আবার লগইন করুন। নতুন রেজিস্ট্রেশনগুলো ডিফল্টভাবে অপেক্ষমাণ থাকবে; অ্যাডমিন প্যানেল থেকে সক্রিয় করতে হবে।

## ৪) অনলাইনে প্রকাশ
Cloudflare Pages বা অন্য static hosting-এ Git repository connect করে build command `npm run build` এবং output directory `dist` দিন। Hosting-এর Environment Variables-এ `VITE_SUPABASE_URL` ও `VITE_SUPABASE_ANON_KEY` বসান। Deploy শেষে সেই URL Supabase Auth URL Configuration-এ যোগ করুন।

## গুরুত্বপূর্ণ নিরাপত্তা সীমা
- কখনো Supabase `service_role` key ব্রাউজারে বা `.env`-এর VITE_ ভেরিয়েবলে দেবেন না। শুধু anon/public key ব্যবহার করুন।
- অ্যাডমিনের কাজ করতে হলে প্রথম অ্যাকাউন্টকে SQL দিয়ে admin করতে হবে।
- এই সংস্করণে অ্যাডমিন সব ফাইল আপলোড/ডিলিট করতে পারে; সাধারণ ইউজার লগইন করে ফাইল দেখতে/সার্চ করতে পারে।
- এটি ব্যক্তিগত ভোটার নাম, ঠিকানা, NID বা অন্য সংবেদনশীল ব্যক্তিগত তথ্যকে উন্মুক্ত/সবার জন্য সার্চযোগ্য করার সফটওয়্যার নয়।
- লাইভে দেওয়ার আগে ইমেইল ভেরিফিকেশন, পাসওয়ার্ড রিসেট, role policy, file upload/download ও admin access পরীক্ষা করুন।
