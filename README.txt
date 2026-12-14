MEWAT RIDE MVP — single app

Files:
- index.html: Customer + Driver in one PWA, Firebase Phone OTP, Firestore booking requests
- manifest.json
- sw.js
- firestore.rules: starter security rules

IMPORTANT BEFORE TESTING:
1. Firebase Console > Authentication > Sign-in method: enable Phone.
2. Authentication > Settings > Authorized domains: add your GitHub Pages host:
   mewat-ride-app.github.io
3. Firestore > Rules: review firestore.rules and publish it. These are starter rules, not a complete audited production policy.
4. Firebase Console > Firestore: existing collection structure may be reused. Do not delete existing data.
5. Test OTP on real device. Firebase may show reCAPTCHA or SMS quota restrictions.
6. Driver accounts are pending by default. Approve a driver by setting drivers/{uid}.status = "approved" in Firebase Console after verifying their identity and vehicle documents.
7. This MVP does NOT yet include live GPS tracking, fare calculation, payment processing, admin web dashboard, driver document verification UI, ride completion/cancellation, push notifications, or production abuse controls.

The Firebase web config in index.html is a browser config, not a service-account private key. Restrict its API key in Google Cloud once authorized domains and required APIs are configured.
