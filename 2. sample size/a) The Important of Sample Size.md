ဒီစာပိုဒ်ကို **နားလည်လွယ်အောင် မြန်မာလို ပြန်ဆိုပြီး ရှင်းပြပေးထားပါတယ်** 👇

---

## 📊 Sample Size ရဲ့ အရေးပါမှု

**Sample (နမူနာ)** ဆိုတာ လူစုကြီး (population) ထဲကနေ ရွေးယူထားတဲ့ အစိတ်အပိုင်းတစ်ခု ဖြစ်ပါတယ်။
**Sample size** ဆိုတာ အဲ့ဒီ sample ထဲမှာ ပါဝင်တဲ့ အရေအတွက် ဖြစ်ပါတယ်။

👉 Population က အရမ်းကြီးနိုင်တာကြောင့်
👉 Sample ကိုပဲ ကြည့်ပြီး population ကို ခန့်မှန်းရပါတယ်။

---

## 🎯 Key Idea

👉 Sample size ကြီးလေလေ
➡️ Result ပိုမှန်လေလေ
➡️ ယုံကြည်မှု ပိုရှိလေလေ

---

## 🍴 Example: Fork Machine (လွယ်ကူတဲ့ ဥပမာ)

သင့်မှာ **fork ထုတ်တဲ့ machine တစ်ခု** ရှိတယ်လို့ စဉ်းစားပါ။

👉 ဒီ machine က—

* 90% → good forks
* 10% → defective forks

👉 ဒီ 90% ကို **p (true value)** လို့ခေါ်ပါတယ်

⚠️ ဒါပေမယ့်—
👉 တကယ်လက်တွေ့မှာ ဒီ 90% ကို မသိနိုင်ဘူး
👉 Sample ယူပြီး ခန့်မှန်းရတယ်

---

## 📏 Sample Proportion (p̂)

👉 Sample တစ်ခုယူကြည့်မယ်—

* Fork 5 လုံးယူ
* 4 က good, 1 က bad

👉 p̂ (sample proportion) = 4 / 5 = **0.80 (80%)**

👉 ဒီတန်ဖိုးက **sample result** ဖြစ်ပြီး
👉 တကယ့် 90% နဲ့ မတူနိုင်ပါဘူး

---

## 📉 Why Sample Size Important?

👉 မေးချင်တာ—

“ငါ့ sample result (p̂) က
တကယ့် value (p = 0.90) နဲ့ ဘယ်လောက်နီးလဲ?”

👉 ဒီအတွက် **standard deviation (spread)** ကို သုံးတယ်

---

## 📊 Formula (အရေးကြီး)

\sigma = \sqrt{\frac{p(1-p)}{n}}

* **p** = 0.90
* **n** = sample size

👉 n ကြီးလာတာနဲ့ σ (error) လျော့လာမယ်

---

## 📈 Comparison (နားလည်လွယ်)

### 🔹 n = 5

* Standard deviation ≈ **13.4%**
* Range ≈ **76.6% – 100%**

❌ Range အရမ်းကျယ် → မတိကျ

---

### 🔹 n = 25

* Standard deviation ≈ **6%**

➡️ ပိုကောင်းလာ

---

### 🔹 n = 100

* Standard deviation ≈ **3%**

➡️ ပိုတိကျလာ

---

### 🔹 n = 400

* Standard deviation ≈ **1.5%**
* Range ≈ **88.5% – 91.5%**

✅ တကယ့် 90% နဲ့ နီးလာပြီ

---

## 📊 Visual Understanding

Small Sample (n=5)
Wide spread  ❌
|------|-----------|------|

Medium Sample (n=100)
Narrower  ⚠️
   |------|------|

Large Sample (n=400)
Very tight  ✅
     |----|

---

## 🧠 Central Idea

👉 Sample size ကြီးလာတာနဲ့—

* Error လျော့ ↓
* Accuracy တက် ↑
* Confidence တက် ↑

---

## 🔑 Final Summary

* Sample size သေး → Result မတိကျ ❌
* Sample size ကြီး → Result ပိုမှန် ✔️
* Standard deviation ↓ when n ↑
* Goal → sample result ကို true value နီးအောင်လုပ်


Alright — let’s connect **sample size** to a **real data analyst situation** so you can see how it’s actually used 👇

---

## 💼 Scenario: Mobile App Data Analyst

You are a data analyst working for a mobile app company.

Your manager asks:

👉 “What percentage of users like our new app update?”

---

## 📊 Step 1: The Reality

* Total users = **1,000,000**
* You **cannot survey everyone** ❌

👉 So you take a **sample**

---

## 🔍 Case 1: Small Sample (Bad Decision Risk)

You survey **10 users**

* 9 say they like it
* 1 says they don’t

👉 Result:

* p̂ = **90% like the update**

🎉 Looks great… right?

❌ Problem:

* Only 10 people → **too small**
* Could be **luck / coincidence**

👉 You might wrongly conclude:
➡️ “All users love the update”

---

## 📉 Case 2: Medium Sample

You survey **100 users**

* 85 like it
* 15 don’t

👉 p̂ = **85%**

👉 Better than before, but still:

* Some uncertainty
* Still can fluctuate

---

## 📈 Case 3: Large Sample (Reliable)

You survey **10,000 users**

* 8,920 like it
* 1,080 don’t

👉 p̂ = **89.2%**

✅ Now:

* Much closer to real value
* More stable
* More trustworthy

---

## 📊 VISUAL COMPARISON

Sample Size → Accuracy

n = 10        ❌ Very unreliable
[ 90% ]  (can change easily)

n = 100       ⚠️ Better
[ 85% ]  (still some variation)

n = 10,000    ✅ Reliable
[ 89.2% ] (very stable)

---

## ⚠️ Real Mistake Companies Make

👉 They test new feature with:

* Only internal staff (20 people)

Result:
👉 “100% love it”

🚨 Launch to real users:
👉 Complaints everywhere

👉 Why?

* Sample size too small
* Not representative

---

## 🧠 What a Good Data Analyst Does

Before trusting data, you ask:

* “How many users were sampled?”
* “Is this enough?”
* “Is the result stable?”

👉 You don’t just look at % —
👉 You look at **sample size behind it**

---

## 🎯 Business Impact

Small sample → ❌ Wrong decision
Large sample → ✅ Smart decision

**Example decisions:**

* Launch feature or not
* Change UI or not
* Fix bugs or ignore

---

## 🔑 Final Takeaway

👉 Sample size is **everything**

* Bigger sample = less error
* Smaller sample = risky

👉 A good analyst always thinks:

> “Can I trust this number?”


