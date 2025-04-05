# Accessing Firebase Data Outside the Project

This guide provides instructions for accessing and working with the Civil Rights History Project's Firebase data outside of the main application. It's intended for collaborators who have been granted access to the Firebase console.

## Firebase Project Access

### Getting Access

Access to the Firebase project is granted by the project administrator. Once you've received access:

1. Go to the [Firebase Console](https://console.firebase.google.com/)
2. You should see "LLM Hyper Audio" (the project's internal name) in your list of available projects
3. Click on the project to access its resources

### Understanding the Firebase Console

The Firebase console provides several sections for managing different aspects of the project:

- **Project Overview**: General information and settings
- **Authentication**: User accounts and settings
- **Firestore Database**: The NoSQL database containing all project data

## Firestore Database Structure

The project's data is stored in Firestore Database, a NoSQL document database. The main data collections are:

### `interviewSummaries` Collection

This collection contains documents representing processed interview transcripts:

```
interviewSummaries/
  {documentId}/
    - documentName: string         // The name of the interview document
    - mainSummary: string          // Overall summary of the interview
    - createdAt: timestamp         // When the summary was created
    - status: string               // Processing status
    - videoEmbedLink: string       // YouTube embed URL (if available)
    - userID: string               // ID of the user who created the entry
    - source: string               // Source of the transcript (e.g., "youtube", "file_upload")
```

Each interview document contains a subcollection with detailed segments:

```
interviewSummaries/{documentId}/subSummaries/
  {keyPointId}/
    - topic: string                // Title/topic of the segment
    - timestamp: string            // Timestamp in format "MM:SS - MM:SS"
    - keywords: string             // Comma-separated list of keywords
    - summary: string              // Detailed summary of the segment
```

### `keywordSummaries` Collection

This collection contains aggregated information about keywords:

```
keywordSummaries/
  {keywordId}/
    - keyword: string              // The keyword itself
    - count: number                // Number of occurrences
    - interviews: array            // List of interview IDs containing this keyword
```

## Accessing Data

### Through the Firebase Console

1. From the project dashboard, select "Firestore Database" in the left sidebar
2. Navigate through the collections and documents to browse the data
3. You can view, add, edit, and delete documents directly in the console
4. Use the "Filter" functionality to find specific documents

### Programmatic Access

#### Using the Firebase Web SDK

For client-side applications:

```javascript
import { initializeApp } from 'firebase/app';
import { getFirestore, collection, getDocs, doc, getDoc } from 'firebase/firestore';

const firebaseConfig = {
  apiKey: "AIzaSyDGolxlZNoEzk7z46ZMtSk9YsP32MlH45Q",
  authDomain: "llm-hyper-audio.firebaseapp.com",
  projectId: "llm-hyper-audio",
  storageBucket: "llm-hyper-audio.firebasestorage.app",
  messagingSenderId: "530304773274",
  appId: "1:530304773274:web:1764f58974d6c2fd060323",
  measurementId: "G-HFEKE65YC6"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

// Example: Get all interviews
async function getAllInterviews() {
  const querySnapshot = await getDocs(collection(db, "interviewSummaries"));
  querySnapshot.forEach((doc) => {
    console.log(doc.id, " => ", doc.data());
  });
}

// Example: Get specific interview
async function getInterview(interviewId) {
  const docRef = doc(db, "interviewSummaries", interviewId);
  const docSnap = await getDoc(docRef);
  
  if (docSnap.exists()) {
    return docSnap.data();
  } else {
    console.log("No such document!");
    return null;
  }
}
```