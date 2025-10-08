# 🧪 Quick Test Guide - Password Reset

## ⚡ The Problem

Your token `474c633c...` is probably:
- ❌ **Expired** (tokens expire after 1 hour)
- ❌ **Already used** (tokens can only be used once)

That's why you're getting a 400 error even though the token is being passed correctly.

---

## ✅ Solution: Start Fresh

### Step 1: Clear Everything

Open browser console (F12) and run:
```javascript
localStorage.clear();
location.reload();
```

### Step 2: Start New Password Reset

1. Go to login page: http://localhost:8080/
2. Click **"Forgot Password?"**
3. Enter email: `theajey001@gmail.com`
4. Click **"Send Reset Link"**
5. ✅ You'll get redirected to OTP page

### Step 3: Verify OTP

1. Check your email for the OTP code
2. Enter the 6-digit code
3. Click **"Verify OTP"**
4. ✅ Should see "Verification Successful!"
5. Click **"Continue to Reset Password"**

### Step 4: Reset Password (With Better Logs!)

1. **Open browser console (F12)** - IMPORTANT!
2. Enter new password: `FreshPassword123!`
3. Confirm password: `FreshPassword123!`
4. Click **"Reset Password"**

### Step 5: Check the Logs

**In Browser Console, you should see:**
```
🔍 Reset Password: Token from URL: [new-token]
🔍 Reset Password: Token from localStorage: [new-token]
🔍 Reset Password: Using token: [new-token]
🔍 Reset Password: Response status: 200  ← Should be 200, not 400!
🔍 Reset Password: Response data: {success: true, message: "..."}
```

**In Backend Terminal:**
```bash
cd Admin/Jwt-update/backend
tail -f backend.log
```

You should see:
```
🔍 Password Reset API: Calling resetPassword function...
🔍 Password Reset: Starting password reset for token: [new-token]
🔍 Password Reset: Verifying reset token...
🔍 Password Reset: Email from token: theajey001@gmail.com
🔍 Password Reset: Hashing new password...
🔍 Password Reset: Updating password in database...
🔍 Password Reset: Update result: 1 rows updated ← KEY LINE!
✅ Password Reset: Password reset completed successfully
✅ Password Reset API: Password reset successful
```

### Step 6: Test Login with New Password

1. Go to login: http://localhost:8080/
2. Email: `theajey001@gmail.com`
3. Password: `FreshPassword123!` (the one you just set)
4. Click **"Sign In"**
5. ✅ **Should work!**

---

## 🔍 What to Look For

### ✅ Success Indicators:

**In Browser:**
- Response status: `200`
- Response data: `{success: true}`
- Alert: "Password Reset Successful!"

**In Backend:**
- `Update result: 1 rows updated`
- `✅ Password reset completed successfully`
- No error messages

### ❌ Failure Indicators:

**"Invalid reset token"**
- Token expired (> 1 hour old)
- Token already used
- Solution: Start fresh reset

**"User not found"**
- Email doesn't exist
- Database issue
- Check backend logs for details

**"Token verification failed"**
- Token format wrong
- Token doesn't exist in database
- Solution: Start fresh reset

---

## 📊 Token Lifecycle

```
1. Forgot Password
   ↓ Generates token: abc123 (valid 1 hour)
   
2. OTP Verification  
   ↓ Token still: abc123
   ↓ Stores in localStorage
   
3. Reset Password
   ↓ Uses token: abc123
   ↓ Updates password
   ↓ Marks token as USED
   
4. Try Again?
   ❌ Token abc123 is now INVALID (used)
   ✅ Must start fresh from step 1
```

---

## 💡 Pro Tips

1. **Don't wait too long** - Tokens expire after 1 hour
2. **One token, one use** - Can't reuse tokens
3. **Complete the flow** - Don't skip steps
4. **Watch the logs** - They tell you exactly what's wrong
5. **Clear localStorage** - Start fresh if stuck

---

## 🐛 Still Not Working?

### Check Backend Logs:
```bash
cd Admin/Jwt-update/backend
cat backend.log | tail -50
```

Look for:
- ❌ Error messages
- ❌ "Token verification failed"
- ❌ "User not found"
- ❌ SQL errors

### Check Frontend Console:
- What's the response status? (200 vs 400)
- What's the error message?
- Is the token valid?

### Common Issues:

**Issue:** "Password must be at least 8 characters long"
**Fix:** Use a longer password with numbers/symbols

**Issue:** "Passwords do not match"
**Fix:** Make sure both fields match exactly

**Issue:** "Reset token is missing"
**Fix:** You skipped OTP verification - start over

---

## ✅ Quick Checklist

```
□ Backend is running (port 3001)
□ Frontend is running (port 8080)
□ Cleared localStorage
□ Started fresh password reset
□ Got OTP email
□ Verified OTP successfully  
□ Used NEW token (not old one)
□ Entered valid password (8+ chars)
□ Watched console logs
□ Checked backend logs
□ Login works with new password
```

---

**Ready? Start fresh from Step 1 above! The old token won't work.** 🚀

