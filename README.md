# Al-Rahman Hospital, Balrampur (UP) — Main Website & Emergency Portal

Live hospital website ecosystem connected to **Firebase (`spsir-6f634`)** with real-time cross-device patient chat, 24×7 Emergency & Ambulance WhatsApp dispatch, and a **Zero-API Bilingual AI Assistant**.

## Live Links
- **Main Website:** https://coderanand936941.github.io/al-rahman-hospital-balrampur/
- **Emergency & Ambulance Page:** https://coderanand936941.github.io/al-rahman-hospital-balrampur/emergency.html
- **Separate Admin Portal Website:** https://coderanand936941.github.io/al-rahman-hospital-balrampur-admin/
- **Main Repo:** https://github.com/coderanand936941/al-rahman-hospital-balrampur
- **Admin Repo:** https://github.com/coderanand936941/al-rahman-hospital-balrampur-admin

## Shared Firebase Project (`spsir-6f634`)
Both repositories share the exact same `shared/firebase-config.js` and `firestore.rules`.

### Quick Firebase Console Setup Checklist
1. **Authentication → Sign-in method:** Enable **Email/Password**, **Google**, and **Anonymous** (Anonymous lets patients chat & submit emergencies without creating an account).
2. **Authentication → Settings → Authorized domains:** Add `coderanand936941.github.io`.
3. **Firestore Database → Rules:** Copy the contents of `firestore.rules` and click **Publish**.
4. **Admin Access:** Open the Admin Portal, sign in with any email or Google account, click **Copy My UID**, and create a document at Firestore collection `admins` → Document ID = your copied UID → field `role` (string) = `"admin"`.
