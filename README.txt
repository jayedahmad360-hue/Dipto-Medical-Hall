Dipto Medical Hall - Medicine Expiry Manager

ব্যবহার:
1) ZIP extract করুন।
2) index.html-কে HTTPS-সমর্থিত static hosting-এ প্রকাশ করুন (যেমন GitHub Pages)।
3) Android Chrome দিয়ে প্রকাশিত HTTPS লিংক খুলুন।
4) Chrome menu > Add to Home screen / Install app নির্বাচন করুন।
5) ওষুধ যোগ করুন এবং 'ফোনের নোটিফিকেশন চালু করুন' চাপুন।

গুরুত্বপূর্ণ সীমাবদ্ধতা:
- এই সংস্করণে ডেটা ডিভাইসের ব্রাউজারে থাকে; নিয়মিত JSON backup নিন।
- মেয়াদ ৫ মাস আগে হলে অ্যাপ খোলা অবস্থায়/খোলার সময় পরীক্ষা করে ফোনের browser notification দেখায়।
- অ্যাপ বন্ধ থাকা অবস্থায় নির্ভরযোগ্য নির্ধারিত push notification দিতে server-side push service প্রয়োজন; এই ZIP-এ সেটি নেই।
- স্বয়ংক্রিয় Gmail notification-এর জন্য backend/email provider ও অনুমোদিত সংযোগ প্রয়োজন; এখানে Gmail পাঠানো হয় না।
- মেয়াদ পরীক্ষা ক্যালেন্ডার মাস থেকে ৫ মাস আগে গণনা করে।
