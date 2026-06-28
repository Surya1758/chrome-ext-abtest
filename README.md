# FlowCompare AI Extension

FlowCompare AI is an automated A/B flow testing agent that uses Google's Gemini API to compare two versions of a web application simultaneously. It orchestrates two browser tabs, captures screenshots, scrapes DOM structure, and feeds the context to Gemini to decide the next user action.

## Project Architecture
The project is split into two parts:
1. **flowcompare-extension/**: The Chrome Extension (UI Sidepanel, Content Scripts, Background Service Worker).
2. **flowcompare-backend/**: A local Express backend that securely holds your Gemini API key and handles the heavy lifting of sending multimodal payloads to Google's AI Studio.

## Setup Instructions

### 1. Backend Setup
1. Open terminal and navigate to the `flowcompare-backend` folder:
   ```bash
   cd path/to/flowcompare-backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Add your Gemini API key:
   - Open `.env` in the backend folder.
   - Replace `your_api_key_here` with your actual key from [Google AI Studio](https://aistudio.google.com/app/apikey).
4. Start the server:
   ```bash
   npm start
   ```

### 2. Extension Setup
1. Open Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** in the top right corner.
3. Click **Load unpacked** and select the `flowcompare-extension` folder.
4. Pin the extension to your toolbar.

## Usage
1. Click the FlowCompare AI extension icon in your browser to open the Side Panel.
2. Enter the **Base URL (Tab A)** and **Compare URL (Tab B)**.
3. Type in a natural language **Goal Prompt** (e.g., "Add a burger to the cart and verify the total is $12.99").
4. Click **Start Run**.
5. The extension will automatically open two windows side-by-side and begin the automated execution loop. Watch the logs in the side panel or your backend terminal for the AI's step-by-step decisions!
# chrome-ext-abtest
