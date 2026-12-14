SMART LOST & FOUND — FREE HTTPS HOSTING SETUP
================================================

This prepared version uses Firebase Authentication, Cloud Firestore and Firebase Storage.
The old file called claude.use(...), which only works inside its original hosting/runtime.
This version replaces that dependency with Firebase so it can be hosted on Netlify or
GitHub Pages.

A. CREATE YOUR FIREBASE PROJECT
1. Open https://console.firebase.google.com/ and sign in with your Google account.
2. Create a project, then add a Web App (</> icon).
3. Copy the Firebase web app configuration.
4. In index.html, find "const firebaseConfig" and replace all YOUR_... placeholders
   with the values from your Firebase project.
5. In Firebase Authentication > Sign-in method, enable Email/Password.
6. In Firestore Database, create a database.
7. In Storage, get started and create the default storage bucket.

B. FIRESTORE RULES
In Firebase Console > Firestore Database > Rules, publish:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /items/{itemId} {
      allow read: if true;
      allow create: if request.auth != null
        && request.resource.data.owner == request.auth.uid;
      allow update, delete: if request.auth != null
        && resource.data.owner == request.auth.uid;
    }
  }
}

C. STORAGE RULES
In Firebase Console > Storage > Rules, publish:

rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /item-photos/{userId}/{fileName} {
      allow read: if true;
      allow write: if request.auth != null
        && request.auth.uid == userId
        && request.resource.size < 5 * 1024 * 1024
        && request.resource.contentType.matches('image/.*');
    }
  }
}

D. DEPLOY FREE WITH NETLIFY
1. Open https://app.netlify.com/ and sign up/log in.
2. Choose Add new site > Deploy manually (or drag-and-drop deploy).
3. Upload the index.html file (or unzip this package and upload the folder).
4. Netlify will provide an HTTPS address ending in netlify.app.
5. You can change the site name in Site configuration > Domain management.

E. IMPORTANT
- Firebase configuration values identify your Firebase web app; they are not admin passwords.
- Never publish service-account private keys or admin credentials in browser code.
- The Firestore rules above let anyone read posts, while only the account that created
  a post can edit/delete it. Anyone signed in can create a post.
- Public posts show the contact details entered by the poster. Use a campus-approved
  contact method and avoid posting private personal information.
- This package is prepared for deployment but is NOT live until you complete Firebase
  setup and upload it to a hosting provider.
