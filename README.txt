NFC CUSTOMER + ADMIN HOSTING
Customer: https://nfc-night-food-club.web.app/
Admin: https://nfc-night-food-club.web.app/admin/

On Mac: unzip ZIP; cd into extracted directory containing firebase.json; run firebase deploy --only hosting --project nfc-night-food-club

IMPORTANT: Deploy only hosting. Do NOT deploy firestore.rules. Existing approved-admin Firebase Auth and Firestore security rules remain in force. Admin access requires approved admin login.
