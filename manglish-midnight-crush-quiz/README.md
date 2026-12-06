# Manglish Midnight Crush Quiz

A responsive, playful quiz written in Manglish (Malayalam in English letters), with a midnight black-and-pink theme.

## Run locally
Use VS Code Live Server, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

Without Firebase config, the app runs in local demo mode. Responses are saved only in the same browser and are not sent to you from another device.

## Receive her answers
1. Create a Firebase project: https://console.firebase.google.com/
2. Add a Web App and copy its Firebase config.
3. Create a Cloud Firestore database.
4. Replace the placeholder `firebaseConfig` values in `index.html`.
5. Publish the supplied `firestore.rules`.
6. Deploy the site to Vercel, Netlify, or Firebase Hosting and share the URL.

Responses are stored in the `crushQuizResponses` collection. The rules allow public submissions but block client-side reads, edits, and deletes. For a public launch, consider Firebase App Check and server-side rate limiting to reduce spam.

The quiz does not ask for name, email, or phone number. “Anonymous” means the quiz page does not reveal the creator's identity to the visitor; hosting and Firebase providers may still process technical metadata. Respect any answer, including “friends” or “no”.
