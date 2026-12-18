# Live chat setup (about 10 minutes, free)

Customers chat on the shop; every message appears in **/admin/ → Messages**, where you reply.

1. Go to https://console.firebase.google.com → **Add project** (no Analytics needed).
2. **Build → Realtime Database → Create database** (any region, start in locked mode).
3. Open the **Rules** tab, paste the contents of `firebase-rules.json` (it also covers customer logins), replace `YOUR_ADMIN_EMAIL` (twice) with your own email, then **Publish**.
4. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable**. Then **Users → Add user** with that same email and a strong password. This is your seller login.
5. **Project settings (gear) → General**: copy the **Web API Key**. On the Realtime Database page, copy the database URL (looks like `https://xxxx-default-rtdb.firebaseio.com`).
6. Put both in `chat-config.js`, commit, and wait a minute for GitHub Pages.
7. Open `/admin/` → **Messages**, sign in with the email and password from step 4.

Notes
- Keep the admin page open (a beep, a red number on the tab and the browser title tell you about new messages).
- Customers can chat as guests (same browser only) or tap **Log in** to create an account with email and password; then their chats and your replies follow them on any device. Chats made as a guest move into the account when they log in. "Forgot password" sends a reset email.
- Customer accounts appear under Authentication → Users in Firebase. Your own email is the only one that can read all chats.
- Customers cannot read other people's chats; only your admin email can list all of them.
- Orders sent from the cart also show up in Messages with a 🛒 icon.
