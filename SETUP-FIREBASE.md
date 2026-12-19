# Connecting Book Room to Firebase (one time, about 10 minutes)

Firebase is the free Google service that keeps one shared book list, the
volunteer accounts and the sign-in. You only do this once. It's easiest on a computer.

## 1. Create the project
1. Go to **console.firebase.google.com** and sign in with your Google account.
2. Tap **Create a project** (or **Add project**). Name it **bookroom**. Tap **Continue**.
3. Turn **Google Analytics** off. Tap **Create project**, wait, then tap **Continue**.

## 2. Turn on sign-in
1. In the left menu, open **Build** > **Authentication**, then tap **Get started**.
2. On the **Sign-in method** tab, tap **Email/Password**, switch the first option on, and tap **Save**.
3. Tap **Add new provider** > **Google**, switch it on, choose your email as the support email, and tap **Save**.
4. Open the **Settings** tab > **Authorized domains** > **Add domain**. Type **richlaviano.github.io** and tap **Add**.

## 3. Create the database
1. In the left menu, open **Build** > **Firestore Database** and tap **Create database**.
2. Pick the location **nam5 (United States)**. Tap **Next**.
3. Choose **Start in production mode**. Tap **Create**.
4. Open the **Rules** tab. Delete everything in the box, paste in the whole
   `firestore.rules` file that Claude sent you, and tap **Publish**.

## 4. Copy the app settings to Claude
1. Tap the gear icon next to **Project Overview** > **Project settings**.
2. Scroll to **Your apps** and tap the **</>** (web) button.
3. Name it **bookroom**. Leave Firebase Hosting unticked. Tap **Register app**.
4. You'll see a block of text starting with `const firebaseConfig = {`.
   Copy that whole block and paste it to Claude in the chat. These settings are
   not secret, so it's safe to share them.

## 5. Become the administrator
Once Claude says the app is updated, open **richlaviano.github.io/bookroom** and
sign in with Google, or create a password. **Do this before anyone else**: the
first person to sign in becomes the owner and administrator. Then open the
**Admin** button and add your volunteers' emails.

## 6. Load the LSM catalog
1. In the app, tap **Inventory** and scroll to **LSM Catalog**.
2. Tap **Import catalog** and choose the LSM catalog spreadsheet from your computer.
   It needs columns named **Title**, **ISBN** and **LSM Cat. No.**
3. Check the count and tap **Import catalog**. Keep the page open until it finishes.
   Do this again whenever you have a newer spreadsheet; only the changed items are saved.
