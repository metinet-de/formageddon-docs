# 🚀 GitHub Pages Setup Instructions

Follow these steps to publish the privacy policy to GitHub Pages.

## ✅ Prerequisites

- GitHub account with organization `metinet-de`
- Git installed on your computer
- 5 minutes of time

---

## 📝 Step-by-Step Instructions

### 1. Create New Repository on GitHub (2 Min)

1. Go to: [https://github.com/organizations/metinet-de/repositories/new](https://github.com/organizations/metinet-de/repositories/new)
   - Or: GitHub.com → Your organizations → metinet-de → Repositories → New

2. **Fill out the form:**
   - **Repository name:** `formageddon-privacy`
   - **Description:** `Privacy Policy for Formageddon Chrome Extension`
   - **Visibility:** ✅ **Public** (required for free GitHub Pages)
   - **Initialize:** ❌ Do NOT check "Add a README file"
   - Click **"Create repository"**

---

### 2. Upload Files to Repository (2 Min)

Open your terminal and run these commands:

```bash
# Navigate to the privacy-policy-repo folder
cd ~/projects/formageddon/privacy-policy-repo

# Initialize Git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial privacy policy"

# Add remote (replace metinet-de with your org name if different)
git remote add origin https://github.com/metinet-de/formageddon-privacy.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

**Expected output:**
```
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 15.23 KiB | 15.23 MiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/metinet-de/formageddon-privacy.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

---

### 3. Enable GitHub Pages (1 Min)

1. Go to your new repository: [https://github.com/metinet-de/formageddon-privacy](https://github.com/metinet-de/formageddon-privacy)

2. Click **"Settings"** (top right)

3. Click **"Pages"** (left sidebar, under "Code and automation")

4. **Configure GitHub Pages:**
   - **Source:** Deploy from a branch
   - **Branch:** `main` (or `master`)
   - **Folder:** `/ (root)`
   - Click **"Save"**

5. **Wait 1-2 minutes** for deployment

6. **Refresh the page** - you should see:
   ```
   Your site is live at https://metinet-de.github.io/formageddon-privacy/
   ```

---

### 4. Verify It Works (30 Sec)

1. Open in browser: [https://metinet-de.github.io/formageddon-privacy/](https://metinet-de.github.io/formageddon-privacy/)

2. You should see a nicely formatted privacy policy page

3. ✅ **Success!** Your privacy policy is now publicly accessible

---

## 🔗 What's Next?

Now that your privacy policy is live, you need to:

### Update URLs in Extension Files

The URLs need to be updated in:
- `first-run.html` (2 places)
- `PRIVACY_POLICY.md` (if you want to reference the live version)

**New URL to use:**
```
https://metinet-de.github.io/formageddon-privacy/
```

---

## 🛠️ Troubleshooting

### "Repository not found" when pushing

**Problem:** You might not have access to the `metinet-de` organization.

**Solution:**
1. Check organization membership: [https://github.com/metinet-de](https://github.com/metinet-de)
2. Make sure you're logged in with the correct GitHub account
3. Try using SSH instead of HTTPS:
   ```bash
   git remote set-url origin git@github.com:metinet-de/formageddon-privacy.git
   git push -u origin main
   ```

---

### GitHub Pages not showing up

**Problem:** The "Pages" option is not available in Settings.

**Solution:**
1. Make sure the repository is **Public** (not Private)
2. Wait a few minutes and refresh
3. Check if you have permissions in the organization

---

### 404 Error on GitHub Pages URL

**Problem:** Page shows "404 - File not found"

**Solutions:**
1. Wait 2-5 minutes (GitHub Pages takes time to build)
2. Make sure `index.html` is in the root folder (not in a subfolder)
3. Check Settings → Pages to see if there are any errors
4. Try a hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)

---

### Custom Domain (Optional)

If you want to use a custom domain like `privacy.metinet.de`:

1. Add a file named `CNAME` to the repo with your domain:
   ```bash
   echo "privacy.metinet.de" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```

2. Add DNS record in your domain settings:
   - Type: `CNAME`
   - Name: `privacy`
   - Value: `metinet-de.github.io`

3. Wait for DNS propagation (5-60 minutes)

4. Go to Settings → Pages → Custom domain → Enter `privacy.metinet.de` → Save

---

## ✅ Checklist

- [ ] Created `formageddon-privacy` repository on GitHub
- [ ] Made repository **Public**
- [ ] Pushed all files to GitHub
- [ ] Enabled GitHub Pages in Settings
- [ ] Verified URL works: https://metinet-de.github.io/formageddon-privacy/
- [ ] Updated extension files with new URL (see next steps)

---

## 📞 Need Help?

If you run into issues:
- Check the [GitHub Pages documentation](https://docs.github.com/en/pages)
- Open an issue in your repository
- Contact GitHub Support

---

**Setup completed?** → Proceed to update the extension files!
