1. Create a firebaseSetup.ts file in the UADS Frontend repository, and copy in the code given below.
2. Go to console.firebase.google.com
3. Make sure you are signed-in with the correct email.
4. Go to WDCC-UADS project.
5. Go to Project settings.
6. Go to 'General' tab.
7. Scroll down to 'wdcc x uads' app which has the 'SDK setup and configuration' section.
8. Copy the const firebaseConfig code into the firebaseSetup.ts file.

`import firebase from "firebase/app"`

`import "firebase/auth"`

`// const firebaseConfig goes here!!`

`firebase.initializeApp(firebaseConfig);`

`export default firebase`
