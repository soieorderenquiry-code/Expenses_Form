# 🧪 Testing Locally Before Deploying

**IMPORTANT:** Always test locally first before deploying to Vercel!

---

## ✅ Step 1: Install Dependencies

Open PowerShell and run:
```powershell
cd "c:\Users\lenovo\Downloads\remix_-professional-expense-claim-system"
npm install
```

Wait for it to complete (this installs all required packages).

---

## ⚙️ Step 2: Configure Environment Variables

### Copy Example to .env
```powershell
copy ".env.example" ".env"
```

### Edit .env File
Open `.env` in your text editor (VS Code preferred) and fill in:

**Google Sheets (REQUIRED for testing):**
```env
GOOGLE_SERVICE_ACCOUNT_EMAIL="your-service-account@project.iam.gserviceaccount.com"
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
GOOGLE_SHEET_ID="1L6iVHvBuknqum6lFf26BAp1_wrEwyyqwnj5o3lznCZ4"
GOOGLE_DRIVE_FOLDER_ID="1yizrv4TsQADhOxPLMVQSvOIMrSYNqoGs"
```

**Gmail (OPTIONAL for email testing):**
```env
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"
ADMIN_EMAILS="admin@company.com"
```

**Read DEPLOYMENT_GUIDE.md for detailed setup instructions**

---

## ▶️ Step 3: Start Development Server

```powershell
npm run dev
```

You should see:
```
Server running on http://localhost:3000
```

---

## 🌐 Step 4: Open in Browser

Open: http://localhost:3000

You should see the Expense Claim System home page.

---

## 🧪 Step 5: Test Each Feature

### Test 1: Employee Portal (Submit Claim)

1. Click **"Employee Portal"** tab
2. Select a Branch
3. Fill in Salesperson Name and Email
4. Add an expense item:
   - Category: "Travel"
   - Item Date: Today's date
   - From Location: "Mumbai"
   - To Location: "Delhi"
   - Amount: "5000"
   - Remark: "Business travel"
5. Click **"Add Another Item"** (optional)
6. Click **"Submit Claim"**
7. You should see: ✅ **"Claim submitted successfully!"** toast message

### Test 2: Admin Portal (Login & View Claims)

1. Click **"Admin Portal"** tab
2. If not logged in, enter:
   - Email: `admin@expense.com`
   - Password: `admin123`
3. Click **"Sign In"**
4. You should see the Claims Dashboard
5. Claims from Step 1 should appear in the table

### Test 3: Refresh Data

1. In the Admin Portal, click blue **"Refresh Data"** button
2. Table should reload without errors
3. View the `/api/diagnose` page:
   - Click this link: http://localhost:3000/api/diagnose
   - You should see a JSON response with configuration status

### Test 4: Email Notifications (Optional)

The system will try to send emails if SMTP is configured.
Check Gmail sent folder (or spam folder) for notification emails.

---

## ✅ Success Indicators

If all these show ✅, you're ready to deploy:

- [ ] Server starts without errors (`npm run dev`)
- [ ] App loads at localhost:3000
- [ ] Can fill employee portal form
- [ ] Can submit a claim (get success toast)
- [ ] Can login to admin portal
- [ ] Can see submitted claim in dashboard
- [ ] "Refresh Data" button works
- [ ] `/api/diagnose` shows JSON response
- [ ] No red error messages in browser console

---

## ⚠️ If Something Fails

### "Cannot GET /"
- Make sure `npm run dev` is running in PowerShell
- Check that it says "Server running on http://localhost:3000"

### "Service Account authentication failed"
- Check GOOGLE_PRIVATE_KEY format in .env
- Should include `-----BEGIN PRIVATE KEY-----` and `-----END PRIVATE KEY-----`
- Key should contain actual newlines, not `\n`

### "SMTP Error: Invalid login"
- Check SMTP_USER (Gmail address)
- Check SMTP_PASS (Gmail App Password, not regular password)
- If not configured, email notifications just skip - app still works

### JSON Parse Error / Unexpected token
- Already fixed! But if you see this:
  - Check that GOOGLE_SERVICE_ACCOUNT_EMAIL is set
  - Visit http://localhost:3000/api/diagnose
  - Look for missing credentials

### Cannot read property 'get' of undefined
- A server bug - not your setup
- Make sure you're using the fixed server.ts from this package

---

## 🔍 Check Configuration

Visit: http://localhost:3000/api/diagnose

You'll see a JSON report showing:
```json
{
  "googleCredentials": {
    "emailConfigured": true,  // ✅ Should be true
    "keyConfigured": true,     // ✅ Should be true
    "spreadsheetIdConfigured": true  // ✅ Should be true
  },
  "checks": {
    "googleSheets": {
      "status": "success"  // ✅ Should be success
    }
  }
}
```

Green checkmarks = Ready to deploy!

---

## 📊 Database Status

The app uses these in order:
1. **Google Sheets** ← Primary (if configured)
2. **Supabase** ← Fallback (if configured)
3. **Firebase** ← Fallback (if configured)
4. **Local JSON files** ← Always works (in `/tmp` or project root)

Even if Google Sheets fails, claims are saved to local files as backup.

---

## 🛑 Stopping the Server

When done testing, press `Ctrl + C` in PowerShell to stop the server.

---

## 🚀 Next Steps

Once local testing passes:

1. **Commit your .env**
   - Save your .env file in the project directory
   - (It won't be pushed to GitHub - .gitignore prevents it)

2. **Build for production**
   ```powershell
   npm run build
   ```
   - Creates `dist/` folder with optimized files
   - Check for errors in output

3. **Push to GitHub**
   - See QUICK_START_GITHUB_VERCEL.md

4. **Deploy to Vercel**
   - See QUICK_START_GITHUB_VERCEL.md
   - Add environment variables to Vercel
   - Deploy!

---

## 💡 Pro Tips

1. **Keep PowerShell open** - `npm run dev` must keep running
2. **Check browser console** - F12 → Console tab for errors
3. **Hard refresh** - Ctrl + Shift + R to clear browser cache
4. **Check timestamps** - Entries should have current timestamp
5. **Try multiple times** - Some network operations retry automatically

---

## 📞 Troubleshooting Help

Check these in order:

1. Is PowerShell running `npm run dev`?
2. Is http://localhost:3000 accessible?
3. Does `/api/diagnose` show all checks?
4. Are environment variables in .env?
5. Are credentials from Google Cloud Service Account?
6. Check browser DevTools console for errors

---

**Problems? Check `/api/diagnose` endpoint - it will tell you exactly what's wrong!**

Happy testing! 🧪✨
