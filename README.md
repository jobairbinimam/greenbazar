# GreenBazar

GreenBazar — খাঁটি ও তাজা পণ্যের বাজার (ডিম, মধু, চাল, মরিচ, আলু, বাদাম, ফল, ব্যাগ, জুতা)।

Static website — কোনো build command লাগবে না।

## ১. GitHub-এ রাখা (সহজ উপায়, ব্রাউজার থেকে)

1. github.com-এ গিয়ে **New repository** চাপো, নাম দাও `greenbazar`, তারপর **Create repository**।
2. নতুন repository-র পেজে **uploading an existing file** লিংকে ক্লিক করো।
3. `index.html` আর `README.md` ফাইল দুটো টেনে এনে ছেড়ে দাও।
4. নিচে **Commit changes** চাপো।

## ১ (বিকল্প). কমান্ড লাইন থেকে

এই ফোল্ডারে টার্মিনাল খুলে:

```
git init
git add .
git commit -m "GreenBazar site"
git branch -M main
git remote add origin https://github.com/TOMAR-USERNAME/greenbazar.git
git push -u origin main
```

(তোমার GitHub username দিয়ে TOMAR-USERNAME বদলে নিও।)

## ২. Vercel-এ Live করা

1. vercel.com-এ গিয়ে **Add New → Project**
2. **Import Git Repository** থেকে `greenbazar` সিলেক্ট করো
3. Framework: **Other** (বা খালি রাখো), Build Command: **খালি**
4. **Deploy** চাপ দাও — লাইভ লিংক পেয়ে যাবে।

## ৩. নিজের তথ্য বসানো

`index.html` ফাইলে দুটো জায়গা বদলাতে হবে:

- **Pixel:** `YOUR_PIXEL_ID` লেখা জায়গায় আসল Pixel ID বসাও। ততক্ষণ সাইট এমনিতেই চলবে, Pixel ছাড়া।
- **WhatsApp নাম্বার:** `WHATSAPP_NUMBER` এ নিজের নাম্বার দাও (দেশের কোডসহ, যেমন `8801712345678`)।
- **পণ্য ও দাম:** `PRODUCTS` তালিকায় নিজের পণ্যের নাম, পরিমাণ ও দাম বদলে নাও।
