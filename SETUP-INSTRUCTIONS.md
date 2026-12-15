# GitHub Pages Setup Instructions

## Files to Upload

Upload these files to your GitHub repository `stralendigital-oss/insureproof-app`:

```
insureproof-app/
├── index.html          ← Landing page
├── privacy-policy.html ← Privacy policy (required for Play Store)
├── terms-of-use.html   ← Terms & conditions
├── trader-status.html  ← Trader status (DSA / Play Console transparency)
├── app-ads.txt         ← AdMob verification (served at root via Netlify)
├── .nojekyll           ← Prevents caching issues
└── README.md           ← Repository documentation
```

## Step-by-Step Setup

### Step 1: Upload Files to GitHub

1. Go to your repo: `https://github.com/stralendigital-oss/insureproof-app`
2. Click **"Add file"** → **"Upload files"**
3. Drag and drop all 6 files from the `github-pages` folder
4. Click **"Commit changes"**

### Step 2: Enable GitHub Pages

1. Go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **"Deploy from a branch"**
3. Under **Branch**, select **main** and **/ (root)**
4. Click **Save**

### Step 3: Wait for Deployment

- GitHub will build your site (takes 1-2 minutes)
- Your site will be live at: `https://stralendigital-oss.github.io/insureproof-app/`

### Step 4: Update app-ads.txt

**Important**: GitHub Pages cannot serve `app-ads.txt` at the root domain. You have two options:

#### Option A: Use Netlify (Recommended - Free)
1. Sign up at [netlify.com](https://netlify.com)
2. Create a new site from GitHub repo
3. Deploy settings: Publish directory = `/`
4. Your `app-ads.txt` will be at the root

#### Option B: Use a Custom Domain
1. Buy a domain (~$10/year)
2. Configure DNS to point to GitHub Pages
3. `app-ads.txt` will work at root

### Step 5: Update Privacy Policy Email

Before publishing, update the contact email in `privacy-policy.html` and `terms-of-use.html`:
- Replace `privacy@stralendigital.com` with your actual email
- Replace `legal@stralendigital.com` with your actual email

### Step 6: Update AdMob Publisher ID

In `app-ads.txt`, replace:
```
pub-0000000000000000
```
With your actual AdMob Publisher ID (found in AdMob console).

---

## Your URLs

After deployment, your URLs will be:

| Page | URL |
|------|-----|
| **Landing Page** | https://stralendigital-oss.github.io/insureproof-app/ |
| **Privacy Policy** | https://stralendigital-oss.github.io/insureproof-app/privacy-policy.html |
| **Terms of Use** | https://stralendigital-oss.github.io/insureproof-app/terms-of-use.html |
| **app-ads.txt** | https://stralendigital-oss.github.io/insureproof-app/app-ads.txt |

---

## Use These URLs in Play Console

### Data Safety Form
- Privacy Policy URL: `https://stralendigital-oss.github.io/insureproof-app/privacy-policy.html`

### AdMob Configuration
- app-ads.txt: See Option A or B above for hosting at root domain

---

## Verification Checklist

- [ ] All 6 files uploaded to GitHub
- [ ] GitHub Pages enabled
- [ ] Landing page loads correctly
- [ ] Privacy policy loads correctly
- [ ] Terms of use loads correctly
- [ ] Contact email updated
- [ ] AdMob Publisher ID updated
- [ ] app-ads.txt accessible (via Netlify or custom domain)
