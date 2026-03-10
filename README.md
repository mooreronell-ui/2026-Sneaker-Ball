# 👟 G Men of Nashville — Sneaker Ball 2026 Ticket System

**3rd Annual Sneaker Ball · Saturday, April 11, 2026**  
The Hutton Hotel, Nashville · Dinner 7:30 PM · After Party 9:00 PM @ Analog Room

---

## 🔗 Live App URL

Once deployed, your app will be live at:

```
https://YOUR-GITHUB-USERNAME.github.io/sneaker-ball-2026
```

> ⚠️ **Replace `YOUR-GITHUB-USERNAME`** with your actual GitHub username in both this README and inside `index.html` (search for `SHORT_LINK` near the top of the script section).

---

## 🚀 How to Deploy (5 Minutes)

### Step 1 — Upload this file
1. Go to your GitHub repo
2. Click **Add file → Upload files**
3. Upload `index.html` and `README.md`
4. Click **Commit changes**

### Step 2 — Enable GitHub Pages
1. Click **Settings** in your repo
2. Scroll to **Pages** in the left sidebar
3. Under **Branch** → select `main` → folder `/ (root)`
4. Click **Save**
5. Wait ~60 seconds — your site is live!

### Step 3 — Update your URL
Open `index.html` and find this line near line 716:
```javascript
const SHORT_LINK = 'https://gmenofnashville.github.io/sneaker-ball-2026';
```
Replace `gmenofnashville` with your actual GitHub username. Commit the change.

---

## 🎯 System Overview

### 4 Roles

| Role | Access | What They Do |
|------|--------|--------------|
| 🛡️ **Admin** | PIN: `1234` | Create tickets, view all guests, export CSV, manage sellers |
| 🤝 **Seller** | Last name lookup | Sell from their 10 assigned tickets, track progress |
| 📋 **Register** | QR scan or direct link | Sign up as seller, instantly receive 10 tickets |
| 🎟️ **Guest** | Open access | Find their ticket or buy one |

> ⚠️ **Change your Admin PIN** before going live. Find `const PIN = '1234'` in `index.html` and update it.

---

## 🎟️ Ticket Types & Pricing

| Ticket | Price | Payment |
|--------|-------|---------|
| Individual | $150 | Cash App or PayPal |
| Table of 10 | $1,250 | Cash App or PayPal |
| Community Sponsor | $500 | Cash App or PayPal |
| After Party Only | $45 | **Cash App only** |

**Cash App:** `$GmenofNashville`  
**PayPal links** are already wired in from nashvillegmen.org

---

## 📲 Sharing

- **QR Code** — auto-generates and points to `#register` flow
- **Social Media** — pre-written ad copy for Instagram, Facebook, X/Twitter, and Text/SMS
- **Direct share** — native share sheet works on all mobile devices

---

## 📁 Files in This Repo

| File | Purpose |
|------|---------|
| `index.html` | The entire app — all screens, logic, and styles in one file |
| `README.md` | This setup guide |

---

## 🏢 Organization

**G Men of Nashville**  
Generational Mentors for Empowerment & Navigation  
501(c)(3) · EIN: 33-2049964  
📞 615.788.1379  
🌐 nashvillegmen.org  

---

## ⚡ Quick Checklist Before Going Live

- [ ] Deployed to GitHub Pages
- [ ] Updated `SHORT_LINK` with your real GitHub username
- [ ] Changed Admin PIN from `1234` to something private
- [ ] Tested QR code scans correctly to registration page
- [ ] Shared link with your seller team
- [ ] Tested Cash App and PayPal payment flows
