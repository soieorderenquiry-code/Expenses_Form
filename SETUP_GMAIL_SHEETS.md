# 🎯 COMPLETE SETUP GUIDE - GINZA EXPENSE SYSTEM

**Your Requirement:**
- Employee submits claim → Admin gets email → Admin processes → Email sent to employee → Google Sheets updated

---

## 📋 STEP 1: Setup Gmail for Email Notifications (5 minutes)

### Why needed?
Emails will be sent FROM this Gmail address TO admin when claim submitted, and FROM admin TO employee when processed.

### Setup Steps:

1. **Enable 2-Factor Authentication:**
   - Go to: https://myaccount.google.com/security
   - Click "2-Step Verification"
   - Follow instructions to enable it

2. **Get App Password:**
   - Go to: https://myaccount.google.com/apppasswords
   - Select "Mail" and "Windows Computer"
   - Click "Generate"
   - **Copy the 16-character password** (looks like: `xxxx xxxx xxxx xxxx`)

3. **Update .env file:**
   ```env
   SMTP_USER="tushpadavi1@gmail.com"
   SMTP_PASS="xxxx xxxx xxxx xxxx"
   ```

---

## 📊 STEP 2: Setup Google Sheets (5 minutes)

### Why needed?
All claims will be saved here with timestamps, approvals, payments, etc.

### Setup Steps:

1. **Go to Google Cloud Console:**
   - Open: https://console.cloud.google.com/
   - Click "Select a Project" → "New Project"
   - Name it: "Ginza Expense System"
   - Wait for creation (1-2 minutes)

2. **Enable APIs:**
   - Search for "Google Sheets API" → Click → Enable
   - Search for "Google Drive API" → Click → Enable

3. **Create Service Account:**
   - Go to: IAM & Admin → Service Accounts
   - Click "Create Service Account"
   - Name: "Expense System"
   - Click "Create and Continue"
   - Click "Continue" (skip optional steps)
   - Click "Done"

4. **Generate JSON Key:**
   - Click on the created service account
   - Go to "Keys" tab
   - Click "Add Key" → "Create new key"
   - Choose "JSON"
   - **This will download a file** - keep it safe!

5. **Copy credentials from JSON:**
   - Open the downloaded JSON file in text editor
   - Find `"client_email"` - copy the email address
   - Find `"private_key"` - copy the entire key (including BEGIN and END lines)
   - Update .env:
   ```env
   GOOGLE_SERVICE_ACCOUNT_EMAIL="xxxxx@project.iam.gserviceaccount.com"
   GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----
   MIIEvQIBADANBgkqh...
   -----END PRIVATE KEY-----"
   ```

6. **Share Google Sheet with Service Account:**
   - Open your Google Sheet: https://docs.google.com/spreadsheets/d/1L6iVHvBuknqum6lFf26BAp1_wrEwyyqwnj5o3lznCZ4
   - Click Share
   - Paste the service account email (from step 5)
   - Give "Editor" access
   - Click Share

---

## ✅ STEP 3: Verify Setup is Working

### Test 1: Check Server Status
```bash
npm run dev
```

Should show:
```
Supabase Client initialized successfully!
Server running on http://localhost:3000
```

### Test 2: Check Configuration
Open in browser: http://localhost:3000/api/diagnose

Should show green ✅ for:
- googleSheets: status "success"
- All credentials checks

---

## 🧪 STEP 4: Test Complete Flow

### Part A: Employee Submits Claim

1. Open: http://localhost:3000
2. Click **"Employee Portal"** tab
3. Fill in form:
   - Branch: "Mumbai"
   - Salesperson: "Aditya" (email: tushpadavi1@gmail.com)
   - Add expense item:
     - Category: "Travel"
     - Item Date: 25-05-2026
     - From: "Mumbai"
     - To: "Delhi"
     - Amount: 5000
     - Remark: "Client visit"
4. Click **"Submit Claim"**
5. Should see: ✅ "Claim submitted successfully"

### Part B: Admin Receives Email

1. **Check Gmail:**
   - Go to: https://mail.google.com/
   - Check inbox for email from your Gmail address
   - Subject: "New Claim Submitted - Aditya (Mumbai)"
   - Email goes TO: `mis.mumbai@ginzalimited.com` (branch head)

2. **If no email:**
   - Check spam folder
   - Check SMTP_USER and SMTP_PASS in .env
   - Restart: `npm run dev`

### Part C: Check Google Sheets

1. Open: https://docs.google.com/spreadsheets/d/1L6iVHvBuknqum6lFf26BAp1_wrEwyyqwnj5o3lznCZ4
2. Look for new row with your claim
3. Should have:
   - Timestamp ✅
   - Submission ID ✅
   - Branch Name ✅
   - Salesperson Name ✅
   - Amount ✅
   - Status: "Pending" ✅

### Part D: Admin Processes Claim

1. Go back to http://localhost:3000
2. Click **"Admin Portal"** tab
3. **Sign In:**
   - Email: `admin@expense.com`
   - Password: `admin123`
   - Click "Sign In"

4. Click **"Refresh Data"** button
5. Your submitted claim should appear in table

6. **Process the claim:**
   - Click the claim row
   - Set Status: "Approved"
   - Add Admin Remark: "Approved for payment"
   - Click "Sign Admin Action"

7. In Google Sheet, those fields should update:
   - Approved: "Yes" ✅
   - Admin Remark: Updated ✅
   - Status: "Approved" ✅

### Part E: Email Sent to Employee

1. Email sent FROM: Gmail address (your SMTP_USER)
2. Email sent TO: Salesperson email (tushpadavi1@gmail.com)
3. Subject: "Your Expense Claim - Approved"
4. Check in Gmail inbox

---

## 🎯 COMPLETE WORKFLOW EXPECTED

```
1. Employee opens http://localhost:3000
   ↓
2. Fills Employee Portal form
   ↓
3. Clicks "Submit Claim"
   ↓
4. System saves to Supabase + Google Sheets
   ↓
5. Email sent to admin (from Gmail SMTP_USER)
   ↓
6. Admin receives email notification
   ↓
7. Admin logs in with admin@expense.com / admin123
   ↓
8. Admin sees claim in dashboard
   ↓
9. Admin clicks Approve/Pay/Release
   ↓
10. Google Sheets updated automatically
    ↓
11. Email sent to employee from admin's email
    ↓
12. Employee receives status update
```

---

## 🔑 Key Points

- **Form opens** ✅ Already working
- **Employee submits** ✅ Already working
- **Admin email** ✅ Goes to branch head (from constants.ts)
- **Admin pays/processes** ✅ Through admin portal
- **Email sent FROM admin** ✅ Uses SMTP_USER (your Gmail)
- **Google Sheets saves everything** ✅ Auto-syncs
- **Multiple branches supported** ✅ Via constants.ts

---

## ⚙️ How It Works Internally

### Employee Form → Claim Saved
```
1. Employee fills form + clicks Submit
2. Server receives data via POST /api/claim
3. Data saved to:
   - Supabase database (primary)
   - Google Sheets (if configured)
   - Local JSON (backup)
4. Claim ID generated: EXP-{timestamp}
```

### Admin Gets Email
```
1. Admin emails from: BRANCH_HEAD_EMAIL (from constants.ts)
2. Email sent via: SMTP_USER + SMTP_PASS (Gmail)
3. Email content includes:
   - Salesperson name
   - Branch name
   - Submission ID
   - Total amount
   - Link to admin portal
```

### Admin Processes
```
1. Admin logs in: email + password
2. Clicks "Refresh Data"
3. Sees all pending claims
4. Clicks claim → Edit status
5. Clicks "Sign Admin Action"
6. System sends email to salesperson
```

### Email FROM Admin TO Employee
```
1. Email from: SMTP_USER (your Gmail)
2. Email to: Salesperson email (from constants.ts)
3. Subject: Status + Amount + Approval details
4. Also updates Google Sheets
```

---

## 🔗 Important Links

| What | Link |
|------|------|
| Google Cloud Console | https://console.cloud.google.com/ |
| Gmail App Passwords | https://myaccount.google.com/apppasswords |
| Your Google Sheet | https://docs.google.com/spreadsheets/d/1L6iVHvBuknqum6lFf26BAp1_wrEwyyqwnj5o3lznCZ4 |
| Admin Portal | http://localhost:3000 |
| Config Check | http://localhost:3000/api/diagnose |

---

## ✅ Checklist Before Using

- [ ] Gmail 2FA enabled
- [ ] SMTP_USER filled in .env
- [ ] SMTP_PASS filled in .env
- [ ] Google Service Account email filled in
- [ ] Google Private Key filled in
- [ ] Google Sheet shared with service account
- [ ] `npm run dev` runs without errors
- [ ] `/api/diagnose` shows all green checks
- [ ] Can open http://localhost:3000 form
- [ ] Can submit test claim
- [ ] Check Gmail for admin notification
- [ ] Google Sheet has new row
- [ ] Can login as admin

---

## 🆘 Troubleshooting

### "Email not sending"
- [ ] Check SMTP_USER (your Gmail)
- [ ] Check SMTP_PASS (app password, not regular)
- [ ] Check 2FA is enabled
- [ ] Check Gmail hasn't marked as spam
- [ ] Restart: `npm run dev`

### "Google Sheets not updating"
- [ ] Check if service account email is shared on sheet
- [ ] Check private key format (should have BEGIN/END)
- [ ] Check `/api/diagnose` shows success for googleSheets
- [ ] Try clicking "Refresh Data" in admin panel

### "Can't login as admin"
- [ ] Email: must be `admin@expense.com`
- [ ] Password: must be `admin123`
- [ ] Check browser console for errors (F12)

### "404 errors in browser"
- [ ] Make sure `npm run dev` still running
- [ ] Check PowerShell terminal hasn't stopped
- [ ] Refresh page (Ctrl+R)

---

## 🚀 Next: Deploy to Vercel

Once everything works locally:

1. Push to GitHub (see QUICK_START_GITHUB_VERCEL.md)
2. Create Vercel project
3. Add same environment variables
4. Deploy!

Same system will work on Vercel for production! ✅

---

**Ready?** Fill in `.env` and test! Let me know if you need any clarification! 🎯
