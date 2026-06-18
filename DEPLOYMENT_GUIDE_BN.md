# গিটহাব পেজস ডিপ্লয়মেন্ট গাইড
## রাত জাগা তারা - স্টেপ বাই স্টেপ

---

## ✅ প্রি-রিকোয়ারমেন্ট

- GitHub account (আপনার কাছে আছে: @somdeepkundu)
- ইন্টারনেট সংযোগ
- কোন প্রোগ্রামিং জ্ঞান লাগবে না!

---

## 📋 সম্পূর্ণ ডিপ্লয়মেন্ট প্রক্রিয়া

### পদ্ধতি 1: সবচেয়ে সহজ (GitHub Web Interface)

**Step 1: নতুন Repository তৈরি করুন**
1. GitHub এ লগইন করুন
2. উপরে দায় ডানে "+" আইকনে ক্লিক করুন
3. "New repository" নির্বাচন করুন
4. Repository name লিখুন: `somdeepkundu.github.io`
5. Description (optional): "রাত জাগা তারা - Bengali Poetry Website"
6. "Public" নির্বাচিত করুন (গুরুত্বপূর্ণ!)
7. "Create repository" ক্লিক করুন

**Step 2: index.html ফাইল আপলোড করুন**
1. আপনার নতুন repository এ যান
2. "Add file" ড্রপডাউন ক্লিক করুন
3. "Upload files" নির্বাচন করুন
4. index.html ফাইল ড্র্যাগ করুন অথবা ব্রাউজ করে বেছে নিন
5. নিচে "Commit changes" ক্লিক করুন

**Step 3: আপনার সাইট লাইভ করুন**
1. Repository settings এ যান (Settings ট্যাব)
2. বাম সাইড মেনুতে "Pages" ক্লিক করুন
3. Source এ "main" ব্র্যাঞ্চ নির্বাচিত করুন
4. Save করুন
5. কয়েক মিনিট অপেক্ষা করুন...
6. আপনার সাইট লাইভ হবে: **https://somdeepkundu.github.io**

---

### পদ্ধতি 2: Git ব্যবহার করে (উন্নত ব্যবহারকারীদের জন্য)

```bash
# ১. Repository ক্লোন করুন
git clone https://github.com/somdeepkundu/somdeepkundu.github.io.git
cd somdeepkundu.github.io

# ২. index.html ফাইল এই ফোল্ডারে রাখুন
# (আপডেট বা নতুন ফাইল হিসেবে পেস্ট করুন)

# ৩. গিট এ যোগ করুন
git add index.html

# ৪. কমিট করুন
git commit -m "Add রাত জাগা তারা website with dark theme and Bengali poetry"

# ৫. GitHub এ পুশ করুন
git push origin main

# ৬. কয়েক মিনিট অপেক্ষা করুন
# আপনার সাইট হবে: https://somdeepkundu.github.io
```

---

## 🎨 কন্টেন্ট কাস্টমাইজেশন

### পোস্ট যোগ করুন

index.html খুলুন এবং এই সেকশন খুঁজুন:

```html
<section class="posts-section" id="poetry">
    <h2 class="section-title">কবিতা</h2>
    <div class="posts-grid">
        <!-- এখানে পোস্ট কার্ড যোগ করুন -->
    </div>
</section>
```

নতুন পোস্ট যোগ করতে এই কোড কপি করুন এবং কাস্টমাইজ করুন:

```html
<div class="post-card">
    <div class="post-header">
        <div class="post-date">২০২৬ জুন ১৯</div>
        <h3 class="post-title">আপনার কবিতার শিরোনাম</h3>
        <span class="post-category">কবিতা</span>
    </div>
    <div class="post-content">
        <p class="post-excerpt">আপনার কবিতার প্রথম কয়েক লাইন এখানে লিখুন...</p>
        <a href="#" class="read-more">আরও পড়ুন →</a>
    </div>
</div>
```

### রঙ পরিবর্তন করুন

`<style>` সেকশনে এই অংশ খুঁজুন:

```css
:root {
    --bg-dark: #0a0e27;           /* মূল ব্যাকগ্রাউন্ড - গভীর নীল */
    --bg-darker: #050812;         /* আরও গাঢ় ব্যাকগ্রাউন্ড */
    --text-light: #e8e6e1;        /* প্রধান টেক্সট - হালকা ক্রিম */
    --text-muted: #a8a6a1;        /* ম্যুটেড টেক্সট - ধূসর */
    --accent-gold: #d4af37;       /* সোনালী অ্যাকসেন্ট */
    --accent-teal: #4a9b8e;       /* নীল-সবুজ অ্যাকসেন্ট */
    --accent-purple: #8b6bb6;     /* বেগুনি অ্যাকসেন্ট */
    --star-color: #ffd700;        /* তারার রঙ */
    --border-color: #1a1f3a;      /* বর্ডার রঙ */
}
```

**কিছু সুন্দর কালার প্যালেট:**

**অপশন 1: উষ্ণ ও আমন্ত্রণমূলক**
```css
--bg-dark: #1a1410;
--accent-gold: #d4af37;
--accent-teal: #c0826d;
--text-light: #f5e6d3;
```

**অপশন 2: শীতল ও আধুনিক**
```css
--bg-dark: #0d1117;
--accent-gold: #58a6ff;
--accent-teal: #1f6feb;
--text-light: #e6edf3;
```

**অপশন 3: রহস্যময় ও গভীর**
```css
--bg-dark: #0a0015;
--accent-gold: #c77dff;
--accent-teal: #7209b7;
--text-light: #f5ddff;
```

### ফন্ট পরিবর্তন করুন

Google Fonts থেকে নতুন ফন্ট বেছে নিন:

1. https://fonts.google.com/ এ যান
2. "Bengali" ফিল্টার করুন
3. যেকোনো ফন্ট বেছে নিন
4. এই লাইন আপডেট করুন:

```html
<!-- প্রাচীন লাইন খুঁজুন এবং প্রতিস্থাপন করুন -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Bengali:wght@400;500;600;700&family=Playfair+Display:wght@400;600;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<!-- নতুন ফন্টস দিয়ে প্রতিস্থাপন করুন -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+Bengali:wght@400;600;700&family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
```

---

## 🌟 আরও কাস্টমাইজেশন আইডিয়া

### 1. গ্যালারি যোগ করুন
প্রতিটি পোস্টে একটি ইমেজ যোগ করুন:
```html
<div style="width: 100%; height: 200px; background: linear-gradient(135deg, #4a9b8e, #8b6bb6); border-radius: 8px; margin-bottom: 1rem;"></div>
```

### 2. নিউজলেটার সাবস্ক্রাইব সেকশন
```html
<div style="background: rgba(74, 155, 142, 0.1); padding: 2rem; border-radius: 8px; text-align: center; margin: 2rem 0;">
    <h3 style="color: var(--accent-gold); margin-bottom: 1rem;">নতুন পোস্ট পান ইমেইলে</h3>
    <input type="email" placeholder="আপনার ইমেইল" style="padding: 0.8rem; width: 100%; max-width: 300px; border: none; border-radius: 4px;">
    <button style="background: var(--accent-teal); color: white; border: none; padding: 0.8rem 2rem; border-radius: 4px; margin-top: 1rem; cursor: pointer;">সাবস্ক্রাইব করুন</button>
</div>
```

### 3. অনুসন্ধান ফাংশন
সার্চ করার ক্ষমতা যোগ করুন:
```html
<div style="margin: 2rem 0;">
    <input type="text" id="searchBox" placeholder="সার্চ করুন..." style="width: 100%; padding: 1rem; background: rgba(26, 31, 58, 0.6); border: 1px solid var(--border-color); color: var(--text-light); border-radius: 4px;">
</div>
```

---

## 🔍 সমস্যা সমাধান

**সমস্যা: সাইট লাইভ হচ্ছে না**
- ✓ Repository নাম `somdeepkundu.github.io` সঠিক কিনা চেক করুন
- ✓ Repository "Public" এ সেট করুন
- ✓ GitHub Pages settings চেক করুন (Settings → Pages)
- ✓ ১০ মিনিট অপেক্ষা করুন, সাধারণত সময় লাগে

**সমস্যা: ফাইল দেখা যাচ্ছে না**
- ✓ নিশ্চিত করুন ফাইলটির নাম `index.html` (ছোট অক্ষরে)
- ✓ ফাইলটি repository এর root তে আছে কিনা চেক করুন

**সমস্যা: স্টাইল লোড হচ্ছে না**
- ✓ ব্রাউজার ক্যাশ ক্লিয়ার করুন (Ctrl+Shift+Delete)
- ✓ Incognito/Private মোডে খোলার চেষ্টা করুন

---

## 📚 দরকারি লিংক

- **GitHub**: https://github.com/somdeepkundu
- **আপনার সাইট**: https://somdeepkundu.github.io (শীঘ্রই লাইভ হবে!)
- **মূল ব্লগ**: https://raatjaga.wordpress.com/
- **Google Fonts**: https://fonts.google.com/

---

## 🎯 পরবর্তী ধাপ

1. ✅ সাইট ডিপ্লয় করুন
2. ✅ কন্টেন্ট পরিবর্তন করুন
3. ✅ সোশ্যাল মিডিয়ায় শেয়ার করুন
4. ✅ নিয়মিত নতুন পোস্ট যোগ করুন

---

**সবকিছু ঠিক থাকলে, আপনার সুন্দর রাত জাগা তারা সাইট শীঘ্রই লাইভ হবে! 🌙✨**

যেকোনো প্রশ্ন থাকলে জানাবেন। আমি সাহায্য করতে প্রস্তুত! 💫
