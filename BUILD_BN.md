# Self Future Online Work — Build Pack (বাংলা)

## এই প্যাকেজে কী আছে
- `mobile/`: Flutter Android অ্যাপের সোর্স কোড
- `admin/`: React/Vite অ্যাডমিন ড্যাশবোর্ডের সোর্স কোড
- `.github/workflows/build.yml`: GitHub Actions দিয়ে APK ও Admin build করার workflow
- `firebase/`: Firestore rules ও indexes-এর প্রাথমিক ফাইল

## APK ও Admin build করার সহজ উপায়
1. এই ZIP ফাইলটি GitHub-এ নতুন repository-তে upload করুন।
2. GitHub repository-এর **Actions** ট্যাবে যান।
3. **Build Android APK and Admin Panel** workflow নির্বাচন করুন।
4. **Run workflow** চাপুন।
5. কাজ শেষ হলে workflow run-এর নিচে **Artifacts** থেকে:
   - `self-future-android-apk` নামের artifact ডাউনলোড করুন। ZIP খুললে `app-release.apk` পাবেন।
   - `self-future-admin-panel` নামের artifact ডাউনলোড করুন। এটি ওয়েব অ্যাডমিন প্যানেলের build output।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
এই Starter V1-এ Firebase Authentication, বাস্তব backend API, নিরাপদ wallet ledger, payment gateway বা live withdrawal যুক্ত নেই।
বর্তমান কাজ/প্যাকেজ/ব্যালেন্স demo UI। Admin dashboard-ও demo mode-এ। তাই APK ইনস্টল করলেও বাস্তব টাকা জমা, আয় বা উত্তোলন হবে না।

বাস্তব ব্যবহারকারীর তথ্য বা টাকা নেওয়ার আগে:
- Firebase project ও Authentication configure করতে হবে।
- Trusted backend ও server-side admin authorization করতে হবে।
- Wallet ledger ও audit log যোগ করতে হবে।
- bKash/Nagad/Rocket-এর অনুমোদিত merchant/payment integration যুক্ত ও পরীক্ষা করতে হবে।
- Privacy policy, terms এবং security rules review করতে হবে।

প্যাকেজ কেনা থেকে নিশ্চিত আয় হয় না। কোনো আয়ের প্রতিশ্রুতি দেবেন না।
