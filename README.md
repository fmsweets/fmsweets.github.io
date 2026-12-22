# Magneto Market – Admin Dashboard + Live Sync + APK (Hindi guide)

Folder ka matlab:
- www/            -> customer app (yahi APK mein jata hai)
- docs/admin.html -> aapka admin dashboard (alag website ki tarah khulta hai, APK mein nahi jata)
- firestore.rules -> database ki security rules
- .github/        -> APK apne aap banane wala workflow

## Ek baar ka setup (Firebase, free)

1. https://console.firebase.google.com -> "Add project" (naam: magnetomarket, Analytics band kar do).
2. Left menu: Build -> Firestore Database -> "Create database" -> Production mode -> location: asia-south1 (Mumbai).
3. Build -> Authentication -> "Get started" -> Sign-in method -> Email/Password ON.
   Phir "Users" tab -> "Add user" -> apna email + strong password. Yahi aapka admin login hai.
4. Project settings (gear icon) -> "Your apps" -> Web (</>) -> app register karo ->
   jo firebaseConfig dikhe use copy karo aur DONO files mein paste karo:
     www/firebase-config.js
     docs/firebase-config.js
5. Firestore -> Rules tab -> firestore.rules ka poora text paste karo, usme
   ADMIN_EMAIL_YAHAN_DALO@gmail.com ki jagah wahi email likho jo step 3 mein banaya -> Publish.
   (Isse sirf aap products badal sakte ho, baaki log sirf padh sakte hain.)

## Admin dashboard online karna (GitHub Pages, free)

1. Poora folder GitHub repository mein upload karo (repository Public honi chahiye, free Pages ke liye).
2. Repo -> Settings -> Pages -> "Deploy from a branch" -> Branch: main, Folder: /docs -> Save.
3. 1-2 minute baad admin link ban jayega:  https://AAPKA-USERNAME.github.io/REPO-NAAM/admin.html
4. Firebase -> Authentication -> Settings -> Authorized domains -> "Add domain" -> AAPKA-USERNAME.github.io
5. admin.html kholo, login karo. Pehli baar "डिफ़ॉल्ट 12 सामान जोड़ें" dabao.

## APK

Actions tab -> "Build Android APK" -> Run workflow -> Artifacts se app-debug.apk download karo.
APK sirf ek baar banani hai. Uske baad admin se jo bhi add/edit/delete/stock badlo,
customer ke app mein live apne aap dikhega, nayi APK ki zaroorat nahi
(sirf design/code badlo to nayi APK banani padegi).
