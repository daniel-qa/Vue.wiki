npm install firebase


```
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyBS6cEGosMNMHD8ai9XK7nFljAhSc5Oo2U",
  authDomain: "myfire-8ab17.firebaseapp.com",
  projectId: "myfire-8ab17",
  storageBucket: "myfire-8ab17.firebasestorage.app",
  messagingSenderId: "164224360045",
  appId: "1:164224360045:web:6e6384cc2ae018bfd7e964",
  measurementId: "G-PRYK9MGN8P"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```