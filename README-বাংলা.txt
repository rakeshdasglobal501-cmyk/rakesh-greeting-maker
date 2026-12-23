ADVANCED GREETING MAKER — ধাপে ধাপে

এই প্রজেক্টে আলাদা আলাদা greeting document, Admin login, draft/publish, edit/delete, photo/audio upload, custom theme এবং public greeting link আছে। পাবলিক লিংক: index.html?id=GREETING_ID

১. Firebase Console: https://console.firebase.google.com/ এ নতুন project তৈরি করুন।
২. Project Settings > General > Your apps > Web app তৈরি করে config নিন।
৩. index.html ও admin.html ফাইলে firebaseConfig-এর YOUR_API_KEY, YOUR_PROJECT, YOUR_SENDER_ID, YOUR_APP_ID ইত্যাদি আপনার config দিয়ে বদলান।
৪. Authentication > Sign-in method > Email/Password চালু করুন। Users-এ নিজের admin email/password যোগ করুন।
৫. Firestore Database তৈরি করুন। Rules-এ firestore.rules পেস্ট করুন; YOUR_ADMIN_EMAIL আপনার admin email দিয়ে বদলে Publish করুন।
৬. Storage চালু করুন। storage.rules-এ একই admin email বসিয়ে Publish করুন। Storage-এর বর্তমান প্ল্যান/বিলিং শর্ত Firebase Console-এ যাচাই করুন; ফ্রি সীমা/উপলভ্যতা পরিবর্তন হতে পারে।
৭. GitHub-এ repository তৈরি করে index.html, admin.html আপলোড করুন। Settings > Pages > Deploy from a branch > main > root > Save।
৮. Firebase Authentication Settings > Authorized domains-এ আপনার GitHub Pages domain যুক্ত আছে কি না দেখুন।
৯. admin.html খুলে লগইন করুন। Create greeting-এ তথ্য দিন, Publish করুন, Copy Link চাপুন। শেয়ার করা লিংক হবে index.html?id=uniqueID।

নোট:
- Firestore Rules-এ expiry date-এর তুলনা আপনার Firebase পরিবেশে উপযুক্তভাবে যাচাই করে নিন; প্রয়োজনে expiresAt-কে Timestamp হিসেবে সংরক্ষণ ও Rules/পাবলিক লোডারে server-side validation যোগ করুন।
- Public frontend-এ Firebase config থাকা স্বাভাবিক; security rules-ই আসল সুরক্ষা।
- এই starter code-এ expiry display/access logic সাধারণ রাখা হয়েছে। production ব্যবহারের আগে Rules পরীক্ষা করুন।
- GitHub Pages-এ URL-এর query string কাজ করে, তাই আলাদা folder ছাড়াই প্রতিটি greeting link আলাদা।
