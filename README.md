# Privacy Policy for Grocify

**Last updated:** 19 December 2026 (applies to Grocify version 1.1.1 and later)

## 1. Who we are

Grocify is a pantry, shopping-list and grocery-spend app for Android, developed by **Akash Singh**. Contact: **hsakacompany@gmail.com**. This policy describes what the app collects, why, where it is stored, who else processes it, and how to delete it.

## 2. What we collect

**Signing in with Google is the only way to use Grocify.** There is no guest mode and no email-and-password sign-in. When you sign in (through Google Sign-In and Firebase Authentication) we receive:

- your name, email address and profile-photo link from your Google account
- a user ID created by Firebase Authentication
- a profile record in Cloud Firestore with those details, a username made from your email address, the sign-in method, and when the profile was created and updated. The record also has age and gender fields; Grocify does not ask for them and leaves them empty.

**If you used Grocify as a guest in an earlier version:** a guest was a Firebase anonymous account, with a random ID and no name or email. When you first sign in with Google on the same phone, what you saved as a guest moves into your Google account. If a copy remains under the old anonymous ID and you want it removed, email us and we will delete it.

**What you add in the app** is stored in Cloud Firestore under your user ID, so it is backed up and restored when you sign in again:

- pantry items: name, category, quantity, unit, price, purchase date, expiry date and status
- shopping-list items: name, quantity, unit and whether bought
- expenses: title, amount, date, category, store name and an optional note
- progress: XP, level, badge IDs, and the items-saved and money-saved figures the app works out from your own entries

**When you scan a barcode** (the "Scan groceries" option, only when you choose it):

- The camera picture, or a picture you choose from your phone, is read **on your phone** by Google's ML Kit. The picture never leaves the phone.
- Only the barcode number is sent to **Open Food Facts** to look up the product's name, size and category. Their servers also see your IP address, as with any website. Answers are kept on your phone (products for 30 days, "not found" for one day) so a barcode is looked up once.
- Nothing is saved until you confirm it.

**Technical diagnostics from Google's ML Kit.** The ML Kit library that reads barcodes on your phone sends Google: your device's manufacturer, model and Android version, the app's package name and version, a device identifier and per-installation identifiers, performance metrics such as how long a scan took, the settings used, and error codes. This does not include your pictures or the barcode numbers. Google says it encrypts this data in transit and does not transfer it to third parties.

**Device attestation.** The app uses Firebase App Check with Google Play Integrity. Google Play provides an integrity token that is sent with requests to Firebase, to show that they come from the genuine Grocify app on a genuine Android device and to protect the service from abuse.

**Kept only on your phone:** your settings (theme, currency, reminder time and lead days, celebrations on or off), badge progress counters, which screens and tips you have already seen, a copy of your pantry item names and expiry dates that the app's reminders read, and the barcode answers described above. The Firebase SDK also keeps a local cache of your cloud data so the app works offline.

**We do not collect** your location, contacts, files, microphone input, advertising ID or any payment details. Grocify contains no advertising libraries and no crash-reporting libraries. Recipe ideas are worked out on your phone by simple rules from the items in your pantry; nothing is sent to any AI or recipe service.

## 3. Why we use it

- to sign you in and keep your data in your account across devices
- to show your pantry, what is expiring, your shopping list and your spending
- to read the barcodes you choose to scan and look up product details, so you can add items faster
- to send you reminders about items close to their expiry date, if you turn reminders on
- to suggest recipe ideas from the items in your pantry
- to show your progress and badges
- to protect the service from abuse

We do not sell your data, use it for advertising, or share it with anyone except the services below that run the app.

## 4. Services that process your data

- **Google Firebase** (Firebase Authentication and Cloud Firestore), operated by Google LLC, stores your account and app data. Google's privacy policy: https://policies.google.com/privacy
- **Firebase App Check with Google Play Integrity** checks that requests come from the genuine Grocify app on a genuine Android device.
- **Google ML Kit** (barcode scanning, through Google Play services) reads barcodes on your phone and sends Google the technical diagnostics described above.
- **Open Food Facts** (https://world.openfoodfacts.org), a non-profit open food database, receives the barcode number you scan. Product data from Open Food Facts is available under the Open Database License. Their privacy policy: https://world.openfoodfacts.org/privacy
- **Google Sign-In** (Google Play services and Android Credential Manager) signs you in with your Google account.
- **Google profile photo:** the app loads your photo from Google's servers using the link in your Google profile.
- **Google Fonts:** the app downloads its typeface through Google Play services. No personal data is sent.
- **Buy online:** if you tap a store for an item, the item's name is put into a link and opened in the app or website you choose (Blinkit, Zepto, Swiggy Instamart, BigBasket or Google Search). From there, that service's own privacy policy applies. Nothing is sent unless you tap.

## 5. Notifications

Reminders are created on your phone. There is no push-notification service, and nothing is sent anywhere to produce them. On Android 13 and later the app asks for permission to show notifications when you turn reminders on.

## 6. Permissions

- `CAMERA`: asked for when you open Scan. Used only to read barcodes on your phone. You can refuse it and still choose a picture or type items in.
- `INTERNET` and `ACCESS_NETWORK_STATE`: to sign in, sync your data, look up barcodes, and tell when you are offline.
- `POST_NOTIFICATIONS` (Android 13 and later, asked when you turn reminders on): to show reminders.
- `RECEIVE_BOOT_COMPLETED`: to set your reminders up again after the phone restarts.
- `WAKE_LOCK` and `FOREGROUND_SERVICE`: added by Android's WorkManager, which runs the reminders.
- `READ_GSERVICES`: added by a security library that Firebase Authentication includes. Grocify does not use it for anything.

Grocify asks for no storage or media permission: pictures you choose come through Android's photo picker, which shares only the picture you pick.

## 7. Storage and security

- Data travels between the app and Firebase, Open Food Facts and Google's ML Kit services over encrypted connections (HTTPS/TLS). The app does not allow unencrypted network traffic.
- On your phone, data is kept in the app's private storage, protected by Android's app sandbox and your device's encryption. Grocify does not add its own encryption on top.
- Grocify's data is excluded from Android's cloud backup and device-to-device transfer. Your data comes back by signing in, from your account.
- Firestore's security rules only let a signed-in user read and write their own data.

## 8. How long we keep it

Your data is kept while you have an account. Signing out does not delete your data; it stays in your account for when you sign in again. Uninstalling the app removes what is stored on the phone, but not your account.

## Delete your account

You can delete your Grocify account and its data at any time.

**In the app:**

1. Open Grocify and go to **Settings** (the cog at the top of Home, or the menu).
2. Under **Account**, tap **Delete account**.
3. Read what will be deleted and tap **Delete account** to confirm.
4. If Google asks you to confirm it's you, choose the Google account you signed in with. (Firebase only deletes an account that signed in within the last few minutes.)

**What is deleted:**

| Data | Where it is | What happens |
|---|---|---|
| Profile: name, email, photo link, username | Cloud Firestore | Deleted |
| Pantry, shopping list and expenses | Cloud Firestore | Deleted |
| Progress: XP, level, badges, and your preferences | Cloud Firestore and your phone | Deleted |
| Sign-in account | Firebase Authentication | Deleted |
| Settings, reminder data, cached copies | Your phone | Deleted |
| Payment details | Grocify never collects them | Not applicable |

If something fails part-way, the app tells you what happened and the button changes to **Finish deleting account**.

**If you can't open the app,** email **hsakacompany@gmail.com** from the address you signed in with, with the subject **Account Deletion Request - Grocify**. We delete the same data listed above within 30 days and reply to confirm.

Diagnostics already sent to Google by ML Kit, and barcode numbers already sent to Open Food Facts, are held by them under their own policies. Grocify does not link either to your account.

## 9. Your rights

You can see and change your pantry, shopping list and expenses in the app. You can ask us for a copy of the data in your profile, or ask us to correct or delete it, by emailing hsakacompany@gmail.com.

## 10. Children

Grocify is not directed at children under 13, and we do not knowingly collect their data. If you believe a child has used the app, contact hsakacompany@gmail.com and we will delete the data.

## 11. Changes to this policy

If this policy changes, the new version is published at this address with a new date.

## 12. Contact

**Akash Singh**, developer of Grocify. Email: **hsakacompany@gmail.com**.
