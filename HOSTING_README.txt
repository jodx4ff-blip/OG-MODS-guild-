OG BOT - হোস্টিং প্যাকেজ
=========================
এই ZIP-এর ভিতরে সব ফাইল আছে: সার্ভার (main.py), বটের ইঞ্জিন, ভোটের ফাইল, ড্যাশবোর্ড
(templates/dashboard.html) এবং কন্ট্রোল প্যানেল (/panel)। সব জায়গায় নাম OG BOT।

১. এনভায়রনমেন্ট ভেরিয়েবল:
   PANEL_TOKEN    = গোপন লম্বা টোকেন। এটা না দিলে বাইরে থেকে প্যানেল/ড্যাশবোর্ড খোলা যাবে না।
   ADMIN_PASSWORD = অ্যাডমিন পাসওয়ার্ড (ডিফল্ট OGBOT, এটা বদলে নিন)
   PANEL_SHELL=1  = শুধু বিশ্বস্ত জায়গায়; ডিফল্টে বন্ধ থাকে।

২. চালু:  python main.py --web

৩. খুলুন:  https://আপনার-ডোমেইন/dashboard?token=আপনার_PANEL_TOKEN

গেম, গিল্ড গ্লোরি ও বটের কাজ বটের নিজের ইঞ্জিন থেকে আসে। গেমের নিয়ম ও সেবার শর্ত
লঙ্ঘনের ঝুঁকি ব্যবহারকারীর দায়িত্বে।

নতুন লোগো: assets/og-logo.jpg (ড্যাশবোর্ড ও ওয়েব পেজে ব্যবহৃত হয়)।
ওয়েব পেজ: /dashboard বা Web_temp/web.html — দুটোতেই একই লোগো ও নাম।

প্যানেল (OG BOT · Control):
- /dashboard?token=...  এবং /panel?token=...  — একই পূর্ণ প্যানেল।
- ট্যাব: হোম, স্কোয়াড, অ্যাকাউন্ট, গিল্ড, অটো জয়েন, লগ, সেটিংস, কোড।
- Account Manager, Guild Tools, Auto Guild Join ও Live Logs নতুন এন্ডপয়েন্টে যুক্ত:
  /api/stats, /api/account/*, /api/logs, /api/guildinfo, /api/guild/refresh, /api/setup, /api/clanjoin।
