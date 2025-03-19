# PlaylistBuilder

## Purpose
The PlaylistBuilder component provides a robust interface for creating, viewing, and controlling playlists of video clips based on keywords from the Civil Rights History Collection.

## Features
- **Keyword-Based Playlist Generation**: Creates playlists from clips tagged with specific keywords
- **Custom Video Player**: Integrated player with playlist-specific controls
- **Playlist Management**: Add clips, shuffle playlist, and add all available clips
- **Up Next Feature**: Automatically suggests and transitions to related keyword playlists
- **Timeline Navigation**: Visual timeline showing position within the full playlist
- **Related Content Discovery**: Suggests additional clips that match the current theme
- **Metadata Editing**: Allows users to update clip metadata

## URL Parameters
- `keywords` - The keyword(s) to search for, separated by commas

## Component Architecture

### State Management
The component maintains several state categories:

#### Search and Results State
```jsx
const [keyword, setKeyword] = useState("");
const [videoQueue, setVideoQueue] = useState([]);
const [currentVideoIndex, setCurrentVideoIndex] = useState(0);
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);
const [totalClipsForKeyword, setTotalClipsForKeyword] = useState(0);
```

#### Player Control States
```jsx
const [isPlaying, setIsPlaying] = useState(true);
const [currentTime, setCurrentTime] = useState(0);
const [playlistTime, setPlaylistTime] = useState(0);
const [totalDuration, setTotalDuration] = useState(0);
const [seekToTime, setSeekToTime] = useState(null);
```

#### "Up Next" Feature State
```jsx
const [availableKeywords, setAvailableKeywords] = useState([]);
const [keywordCounts, setKeywordCounts] = useState({});
const [nextKeyword, setNextKeyword] = useState("");
const [nextKeywordThumbnail, setNextKeywordThumbnail] = useState("");
const [playlistEnded, setPlaylistEnded] = useState(false);
```

### Core Functions

#### Data Fetching
- `fetchRelevantSegments(keywordsArray)`: Fetches video segments from Firestore matching the given keywords
- `fetchAvailableKeywords()`: Retrieves all available keywords and counts their occurrences
- `searchVideos()`: Searches for and validates videos based on the current keyword

#### Playlist Management
- `handleAddToPlaylist(clip)`: Adds a clip to the current playlist with notification
- `handleAddAllToPlaylist()`: Adds all available clips for the current keyword
- `handleShuffleClick()`: Triggers confirmation dialog for playlist shuffling
- `shuffleArray(array)`: Performs Fisher-Yates shuffle on an array

#### Player Controls
- `handleNext()`: Advances to the next video in the queue
- `handlePrevious()`: Returns to the previous video in the queue
- `handleTimeUpdate(time)`: Updates current time in response to player events
- `handleSeek(timeToSeek)`: Seeks to a specific time within the current video
- `handleVideoEnd()`: Handles end-of-video events, advancing to next or ending playlist

#### "Up Next" Feature
- `selectRandomNextKeyword()`: Selects a random keyword for the "up next" feature
- `fetchThumbnailForKeyword(keyword)`: Fetches a thumbnail image for a keyword
- `handlePlayNextKeyword()`: Navigates to the next keyword playlist

#### Video Validation
- `validateVideoTimestamp(video)`: Validates a video's timestamp against actual duration
- `getYouTubeVideoDuration(videoId)`: Gets the duration of a YouTube video

### Lifecycle Effects

1. **Duration Calculation**:
   ```jsx
   useEffect(() => {
     // Calculate total playlist duration when videoQueue changes
   }, [videoQueue]);
   ```

2. **Keyword Processing**:
   ```jsx
   useEffect(() => {
     // Set keyword from URL parameters
   }, [searchParams]);

   useEffect(() => {
     // Trigger video search when keyword changes
   }, [keyword]);
   ```

3. **Up Next Logic**:
   ```jsx
   useEffect(() => {
     // Fetch available keywords on component mount
   }, []);

   useEffect(() => {
     // Select new "up next" keyword
   }, [availableKeywords, keyword, keywordCounts]);

   useEffect(() => {
     // Auto-navigate to next keyword playlist when current ends
   }, [playlistEnded, nextKeyword, navigate]);
   ```

## Components Used
- [`[VideoPlayer](https://claude.ai/Components/VideoPlayer)`](/Components/VideoPlayer) - Displays the current video clip
- [`[IntegratedTimeline](https://claude.ai/Components/IntegratedTimeline)`](/Components/IntegratedTimeline) - Shows a timeline of all clips in the playlist
- [`[PlayerControls](https://claude.ai/Components/PlayerControls)`](/Components/PlayerControls) - Provides playback control buttons
- [`[UpNextBox](https://claude.ai/Components/UpNextBox)`](/Components/UpNextBox) - Displays the upcoming keyword playlist
- [`[ShuffleButton](https://claude.ai/Components/ShuffleButton)`](/Components/ShuffleButton) - Allows playlist shuffling
- [`[ConfirmationModal](https://claude.ai/Components/ConfirmationModel)`](/Components/ConfirmationModel) - Confirms user actions
- [`[MetadataPanel](https://claude.ai/Components/MetadataPanel)`](/Components/MetadataPanel) - Displays and allows editing of clip metadata
- [`[RelatedClips](https://claude.ai/Components/RelatedClips)`](/Components/RelatedClips) - Shows related content based on keywords

## UI Sections

### Header Section
Displays the current keyword, clip count statistics, and playlist information.

### Video Player Section
The main player with integrated timeline and playback controls.

### Metadata Section
Displays information about the current clip including:
- Interview name (linked to the full interview)
- Speaker role
- Clip summary
- Keywords (clickable to start a new playlist)
- Link to standalone clip page

### Related Clips Section
Shows additional clips related to the current keyword that can be added to the playlist.

## Error Handling
- Validates video timestamps against actual video durations
- Provides loading and error states with appropriate UI
- Implements timeouts to prevent hanging on API calls
- Validates YouTube API availability and falls back gracefully

## Usage Examples

1. **Searching by Keyword**:
   Navigate to `/playlist-builder?keywords=freedom` to see all clips tagged with "freedom"

2. **Creating a Custom Playlist**:
   Start with a keyword, then add related clips using the "Add to Playlist" button

3. **Exploring Related Content**:
   Use the "Up Next" feature to discover new keywords and themes

## Related Pages
- [[InterviewPlayer](https://claude.ai/Pages/InterviewPlayer)](/Pages/InterviewPlayer) - For viewing full interviews
- [[ClipPlayer](https://claude.ai/Pages/ClipPlayer)](/Pages/ClipPlayer) - For viewing individual clips
- [[ContentDirectory](https://claude.ai/Pages/ContentDirectory)](/Pages/ContentDirectory) - For browsing all available content

## Technical Notes
- Uses Firebase Firestore for data storage
- Implements YouTube API for video playback and duration checking
- Implements complex validation to ensure clips have valid timestamps