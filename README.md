# Anshu Memorial Academy — Website
### Ready for GitHub Pages Deployment

**School:** Anshu Memorial Academy  
**Location:** Bhatha Dasi, Rajapakar, Vaishali, Bihar – 844124  
**Website:** anshumemorial.in

---

## 📁 Project Structure

```
(repo root)
├── index.html        ← Home page
├── about.html        ← About Us
├── academics.html    ← Academics & Curriculum
├── admissions.html   ← Admissions
├── gallery.html      ← Photo Gallery
├── contact.html      ← Contact Us
├── privacy.html      ← Privacy Policy
├── assets/
│   ├── css/style.css
│   ├── js/main.js
│   └── img/          ← Add school photos here
└── README.md
```

---

## 🚀 Deploy to GitHub Pages

### Step 1 — Create a GitHub Repository
1. Go to github.com → Sign in → click **"+" → "New repository"**
2. Repository name: `anshumemorial-website` (or any name)
3. Visibility: **Public**
4. Click **"Create repository"**

### Step 2 — Upload Your Files
1. In the new repo page, click **"Add file" → "Upload files"**
2. Drag and drop ALL files from this unzipped folder
3. Commit message: `Initial website upload`
4. Click **"Commit changes"**

### Step 3 — Enable GitHub Pages
1. Go to repo → **Settings** → scroll to **Pages** in left sidebar
2. Under **Build and deployment → Source**: select **"Deploy from a branch"**
3. Branch: **main**, Folder: **/ (root)**
4. Click **Save**
5. Your site goes live at: `https://YOUR-USERNAME.github.io/anshumemorial-website/`

### Step 4 — Add Custom Domain (anshumemorial.in)
1. In Pages settings → **Custom domain** field → enter `anshumemorial.in` → Save
2. This creates a `CNAME` file in your repo automatically

#### At your domain registrar, add these DNS records:

| Type  | Host/Name | Value                       |
|-------|-----------|-----------------------------|
| A     | @         | 185.199.108.153             |
| A     | @         | 185.199.109.153             |
| A     | @         | 185.199.110.153             |
| A     | @         | 185.199.111.153             |
| CNAME | www       | YOUR-USERNAME.github.io     |

3. Wait 10–60 minutes for DNS to propagate
4. Go back to GitHub Pages settings → check **"Enforce HTTPS"** ✅

---

## 📞 School Contact
- Phone: +91 9128289100
- WhatsApp: +91 9973757920
- Email: contact@anshumemorial.in

*© 2025 Anshu Memorial Academy — AnitaBindeshwar Foundation*
