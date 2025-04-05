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
### How the BubbleChart Component Gets Keywords

The BubbleChart visualization in the Civil Rights History Project uses a similar approach to extract and process keywords. Here's the actual implementation from the BubbleChart component:

```javascript
/**
 * Extract keywords from all interviews for visualization
 * Based on the implementation in BubbleChart.jsx
 */
async function getKeywordsForVisualization() {
  try {
    // Object to store keyword counts
    const keywordCounts = {};
    
    // Get all interviews
    const interviewsSnapshot = await getDocs(collection(db, 'interviewSummaries'));
    
    // Process each interview's segments asynchronously
    const fetchSubSummaries = interviewsSnapshot.docs.map(async (interviewDoc) => {
      // Get the segments subcollection for this interview
      const subSummariesRef = collection(
        db, 
        'interviewSummaries', 
        interviewDoc.id, 
        'subSummaries'
      );
      const subSummariesSnapshot = await getDocs(subSummariesRef);
      
      // Process each segment's keywords
      subSummariesSnapshot.forEach((doc) => {
        const subSummary = doc.data();
        if (subSummary.keywords) {
          // Split, normalize, and count each keyword
          subSummary.keywords
            .split(',')
            .map((kw) => kw.trim().toLowerCase())
            .forEach((keyword) => {
              keywordCounts[keyword] = (keywordCounts[keyword] || 0) + 1;
            });
        }
      });
    });
    
    // Wait for all interview processing to complete
    await Promise.all(fetchSubSummaries);
    
    // Filter out keywords with only 1 occurrence
    const filteredKeywordCounts = Object.fromEntries(
      Object.entries(keywordCounts).filter(([_, count]) => count > 1)
    );
    
    // Transform into visualization-ready format
    return {
      name: 'keywords',
      children: Object.entries(filteredKeywordCounts).map(([keyword, count]) => ({
        name: keyword,
        value: count,
      })),
    };
  } catch (err) {
    console.error('Error fetching keyword data:', err);
    throw err;
  }
}

// Example usage for data visualization:
getKeywordsForVisualization().then(data => {
  // Sort keywords by frequency and get top 20
  const topKeywords = [...data.children]
    .sort((a, b) => b.value - a.value)
    .slice(0, 20);
    
  console.log("Top 20 keywords for visualization:");
  topKeywords.forEach((item, index) => {
    console.log(`${index + 1}. ${item.name}: ${item.value} occurrences`);
  });
  
  // Data is now ready for visualization with d3.js or other libraries
  // In the BubbleChart component, this data is used with d3-hierarchy:
  //
  // const root = hierarchy(data)
  //   .sum((d) => d.value)
  //   .sort((a, b) => b.value - a.value);
});
```

This implementation:

1. Queries all interviews from the 'interviewSummaries' collection
2. For each interview, retrieves all segments from its 'subSummaries' subcollection
3. Processes each keyword from the comma-separated list in each segment
4. Maintains a count of each keyword's frequency
5. Filters out keywords with only one occurrence (to reduce noise)
6. Returns the data in a hierarchical structure ready for visualization

The BubbleChart component then adds additional processing to:
- Allow interactive filtering by keyword count thresholds
- Support searching within keywords
- Limit visualization to top N keywords with an "Others" category
- Apply color scales based on frequency

This approach to keyword extraction is efficient for the current data volume and provides a good foundation for both data analysis and visualization.