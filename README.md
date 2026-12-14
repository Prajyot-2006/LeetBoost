# ⚡ LeetBoost

> A Chrome extension that enhances LeetCode with themed submission celebrations, submission analytics, AI-powered Time & Space Complexity analysis, and YouTube video recommendations.

## 🚀 Overview

**LeetBoost** is a Manifest V3 Chrome extension built with React and Vite.

It enhances the LeetCode problem-solving experience with:

- 🎮 GTA San Andreas and Minecraft celebration themes
- 🔊 Passed/failed submission sounds
- 📊 Submission analytics
- 🤖 Gemini-powered Time & Space Complexity analysis
- 💾 Per-problem complexity caching
- 🎥 YouTube video recommendations for LeetCode problems
- ⚡ Network-based LeetCode submission detection

The project uses a React/Vite Chrome extension frontend and a Node.js/Express backend for Gemini analysis and YouTube video recommendations.

## ✨ Features

### 🎮 Submission Celebrations

LeetBoost detects LeetCode submission results and displays a themed celebration.

Supported themes:

- GTA San Andreas
- Minecraft

Each theme contains:

```text
passed.png
passed.mp3
failed.png
failed.mp3
```

The celebration supports:

- Passed/failed image
- Sound effects
- Attempt information
- Animated popup
- Sound ON/OFF
- Celebration ON/OFF
- Theme selection

### 📊 Submission Analytics

LeetBoost tracks:

- Problems attempted
- Accepted submissions
- Failed submissions
- Attempts for a problem
- Total solving time
- Current streak
- Paste events
- Bulk paste events
- Tab switches

### 🤖 AI Complexity Analyzer

LeetBoost uses the Gemini API to analyze submitted LeetCode code.

It returns:

```text
Time Complexity
Space Complexity
```

Example:

```text
🤖 Time Complexity : O(N)
💾 Space Complexity : O(N)
```

The backend keeps the Gemini API key private through an environment variable.

**Analysis Flow:**

```text
Chrome Extension
       ↓
LeetBoost Backend
       ↓
Gemini API
       ↓
Time + Space Complexity
       ↓
Chrome Extension
```

### 💾 Complexity Caching

A successful complexity analysis is saved per LeetCode problem slug using:

```text
chrome.storage.local
```

For example:

```text
two-sum
```

**First successful analysis:**

```text
LeetCode
   ↓
Backend
   ↓
Gemini
   ↓
Save result
```

**Later submissions of the same problem:**

```text
LeetCode
   ↓
Saved complexity result
```

No new backend/Gemini analysis is needed after a successful result has been cached.

If an analysis request fails, no result is cached, allowing a later retry.

### 🎥 YouTube Video Recommendations

LeetBoost provides YouTube video recommendations for the current LeetCode problem.

It uses the **YouTube Data API v3** to search for relevant video solutions based on the problem name.

For example, when the user opens the Single Number problem, LeetBoost can retrieve relevant video recommendations.

Each recommendation includes:

- Video title
- Channel name
- Video thumbnail
- YouTube video link

**Recommendation Flow:**

```text
User opens a LeetCode problem
          ↓
Get problem name / slug
          ↓
Chrome Extension
          ↓
LeetBoost Backend
          ↓
YouTube Data API v3
          ↓
Retrieve relevant videos
          ↓
Return video details
          ↓
Display recommendations
```

**Backend API Endpoint:**

```http
GET /youtube-videos?problem=single%20number
```

**Example API Response:**

```json
{
  "problem": "single number",
  "videos": [
    {
      "videoId": "-rBj_M8sGD4",
      "title": "136. Single Number | Interview Preparation | Tamil | code io",
      "channelTitle": "code io - Tamil",
      "thumbnail": "https://i.ytimg.com/vi/-rBj_M8sGD4/mqdefault.jpg",
      "url": "https://www.youtube.com/watch?v=-rBj_M8sGD4"
    }
  ],
  "cached": false
}
```

The backend uses the `YOUTUBE_API_KEY` environment variable to communicate with the YouTube Data API.

The API key remains private on the backend and is never exposed in the Chrome extension.

### 🧠 Submission Detection

LeetBoost intercepts LeetCode's submission request instead of relying only on visible page text.

It obtains the submission ID and retrieves the submitted code through LeetCode's GraphQL submission details endpoint.

The extension uses the submission status to distinguish accepted and failed submissions.

## 🏗️ Project Structure

```text
LeetBoost/
├── public/
│   ├── assets/
│   │   ├── gta/
│   │   │   ├── failed.mp3
│   │   │   ├── failed.png
│   │   │   ├── passed.mp3
│   │   │   └── passed.png
│   │   └── minecraft/
│   │       ├── failed.mp3
│   │       ├── failed.png
│   │       ├── passed.mp3
│   │       └── passed.png
│   ├── content.js
│   ├── icon128.png
│   ├── manifest.json
│   └── pageInterceptor.js
│
├── src/
│   ├── components/
│   │   ├── AnalyticsView.jsx
│   │   ├── FloatingButton.jsx
│   │   ├── Header.jsx
│   │   ├── ReportView.jsx
│   │   ├── SettingsView.jsx
│   │   └── VideoSolutions.jsx
│   ├── utils/
│   │   ├── celebration.js
│   │   ├── complexity.js
│   │   ├── interceptor.js
│   │   ├── settings.js
│   │   ├── tracker.js
│   │   └── user.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── server/
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── .gitignore
├── package.json
├── vite.config.js
└── README.md
```

## 🛠️ Tech Stack

### Extension

- React
- Vite
- JavaScript
- Tailwind CSS
- Chrome Extension Manifest V3
- Chrome Storage API

### Backend

- Node.js
- Express.js
- CORS
- dotenv
- Google Gemini API
- YouTube Data API v3

### Deployment

- Render for backend hosting

## ⚙️ Local Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Prajyot-2006/LeetBoost.git
cd LeetBoost
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create a file named:

```text
server/.env
```

Add the following environment variables:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
YOUTUBE_API_KEY=YOUR_YOUTUBE_API_KEY
```

- `GEMINI_API_KEY` is used for AI-powered complexity analysis.
- `YOUTUBE_API_KEY` is used for YouTube video recommendations.

**Important:** Never commit your API keys to GitHub.

## ▶️ Run the Backend

From the `server` directory, run:

```bash
npm start
```

The backend exposes the following API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/analyze-complexity` | Analyze Time & Space Complexity using Gemini |
| GET | `/youtube-videos?problem=problem-name` | Retrieve YouTube video recommendations |

### Test YouTube Recommendations

Once the backend is running locally, open:

```text
http://localhost:5000/youtube-videos?problem=single%20number
```

You should receive a JSON response containing relevant YouTube video recommendations.

## 🔨 Build the Extension

From the project root:

```bash
npm run build
```

The production extension is generated in:

```text
dist/
```

## 🌐 Load in Chrome

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the project's `dist/` folder.
5. Open LeetCode.
6. Submit a problem to test submission celebrations and complexity analysis.
7. Open a LeetCode problem to use YouTube video recommendations.

After making changes to the extension, run the build command again and reload the extension in Chrome.

## ☁️ Backend Deployment

LeetBoost's backend is deployed using **Render**.

Production backend URL:

```text
https://leetboost.onrender.com
```

The backend provides both Gemini complexity analysis and YouTube video recommendations.

Configure the following environment variables in the Render dashboard:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
YOUTUBE_API_KEY=YOUR_YOUTUBE_API_KEY
```

The Chrome extension should use the deployed backend URL when running in production.

Example YouTube API URL:

```text
https://leetboost.onrender.com/youtube-videos?problem=single%20number
```

## 🔐 Security

LeetBoost keeps external API keys on the backend instead of exposing them in the Chrome extension.

```text
Chrome Extension
       │
       │ API Request
       ▼
LeetBoost Backend
       │
       ├──────────────► Gemini API
       │
       └──────────────► YouTube Data API v3
```

The API keys are stored in:

```text
server/.env
```

For production, they are configured as environment variables in Render.

**Never expose API keys in frontend code or commit them to GitHub.**

## 🔄 Submission Flow

```text
User submits solution
        ↓
LeetCode /check/ request
        ↓
LeetBoost intercepts result
        ↓
Get submission ID
        ↓
Fetch submitted code
        ↓
Detect result
        ↓
┌───────┴────────┐
↓                ↓
Celebration   Complexity
                 ↓
            Check cache
                 ↓
        ┌────────┴────────┐
        ↓                 ↓
     Cached          Not cached
        ↓                 ↓
    Show result     Backend → Gemini
                         ↓
                    Save result
```

## 📌 AI Analysis Rules

The backend asks Gemini to return JSON in this format:

```json
{
  "timeComplexity": "O(N)",
  "spaceComplexity": "O(N)"
}
```

The analyzer reports **total space complexity**, including output data structures.

## 🎨 Themes

### GTA San Andreas

```text
public/assets/gta/
```

### Minecraft

```text
public/assets/minecraft/
```

Each theme contains passed and failed images and audio.

## 🧪 Development

After making changes to the extension:

```bash
npm run build
```

Then reload the extension from:

```text
chrome://extensions
```

For backend changes, restart the local Node.js server or deploy the updated backend code to Render.

## ⚠️ Notes

- LeetBoost is designed for the LeetCode website.
- LeetCode internal API/page changes may require updates.
- Gemini availability and rate limits depend on the configured Google AI Studio/Gemini account and model.
- YouTube video recommendations depend on the YouTube Data API v3 and its quota availability.
- Never expose API keys publicly.
- The backend must be running locally or deployed for Gemini analysis and YouTube video recommendations to work.

## 🎯 Future Improvements

- More celebration themes
- More detailed analytics
- Additional AI analysis features
- Further animation synchronization improvements
- More customization options
- Chrome Web Store release
- Additional coding-platform support

## 👨‍💻 Author

**Prajyot**

Built as a personal project to make LeetCode practice more interactive while learning Chrome Extensions, React, backend development, APIs, and AI integration.

---

## ⭐ LeetBoost

**Solve. Submit. Get feedback. Keep improving.**