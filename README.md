TruthGuard - AI Misinformation Detector (Hackathon Submission)
Thank you for reviewing our project! TruthGuard is an AI-powered Chrome extension that analyzes online articles to detect potential misinformation and educate users on media literacy.
Team Name: [Your Team Name Here]
Team Members: [List Your Team Members Here]
📹 Video Demonstration
To see the project in action, please watch our short video demo:
[Paste the link to your video here]
⚙️ How to Run This Project
This project consists of two parts that must be run simultaneously:
A local Node.js backend (to securely handle API calls).
A Chrome extension (the user-facing part).
Prerequisites:
Node.js (v18 or later)
Google Chrome
Step 1: Run the Backend Server
Navigate to the Backend Folder:
Open a terminal or command prompt and change the directory to the backend folder within this submission.
cd path/to/TruthGuard-Submission/backend


Install Dependencies:
Run the following command to install the required packages.
npm install


Add Your API Key:
Create a new file in the backend folder named .env. Inside this file, add your Gemini API key like this:
GEMINI_API_KEY=YOUR_API_KEY_HERE


Start the Server:
Run the start command.
npm start

You should see the message: TruthGuard server listening at http://localhost:3000.
✅ Success! Leave this terminal window running.
Step 2: Install and Use the Chrome Extension
Open Chrome Extensions Page:
Launch Google Chrome, type chrome://extensions into the address bar, and press Enter.
Enable Developer Mode:
In the top-right corner of the extensions page, toggle on "Developer mode".
Load the Extension:
Click the "Load unpacked" button that appears on the top-left. In the file selection dialog, navigate to and select the TruthGuardExtension folder from this submission.
Pin the Extension:
The TruthGuard icon (a 'TG' shield) will appear in your Chrome toolbar. You may need to click the puzzle piece icon and "pin" it to make it visible.
Test It!
Navigate to any online news article or blog post.
Click the TruthGuard icon in your toolbar.
Click the "Analyze Page Content" button.
The extension will communicate with your local backend, and the analysis results will appear in the popup.
Thank you for your time and consideration!
