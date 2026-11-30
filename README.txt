মোরশেদ পরানপুর GAMES — প্রাথমিক ওয়েবসাইট

চালানোর নিয়ম:
1. এই ফোল্ডারের index.html ফাইলটি Netlify Drop বা অন্য static hosting-এ আপলোড করুন।
2. Supabase project URL এবং anon public key index.html-এ যুক্ত আছে।
3. Supabase-এ public.games টেবিলে SELECT policy থাকতে হবে (is_active = true)।
4. Signup/Login-এর জন্য Supabase Authentication > Providers-এ Email চালু রাখুন।

গুরুত্বপূর্ণ:
- এই সংস্করণ Supabase থেকে গেমের ক্যাটালগ দেখায় এবং ইমেইল Signup/Login দেয়।
- গেমগুলোর playable code/link, payment verification, credit wallet, withdrawal এবং admin panel এখনো তৈরি হয়নি।
- কখনো service_role/secret key ওয়েবসাইটে বসাবেন না।
