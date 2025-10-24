# Speechly Expense Tracker

A voice-powered expense tracker that lets you add income and expenses hands-free using Speechly. Track your balance, review transactions, and stay on top of your finances with natural language.

![Expense Tracker Screenshot](https://i.ibb.co/VJjj3Kp/Screenshot-2020-12-18-205600.png)

## Features
- Voice input with Speechly (add income/expenses by speaking)
- Real-time balance, income, and expense totals
- Categorized transactions with dates and amounts
- Create and delete transactions
- Local state management with React Context API
- Responsive UI

## Tech Stack
- React
- Speechly SDK (`@speechly/react-client`)
- Context API

## Getting Started

Prerequisites:
- Node.js 16+ and npm

Install:
- Clone the repo
- Run:
  ```
  npm install
  npm start
  ```

### Configure Speechly
1) Create a Speechly account and app: https://www.speechly.com  
2) Copy your app ID from the Speechly Dashboard.  
3) Configure the app ID in one of two ways:
   - Hard-coded (already in the project):
     - Edit `src/index.js` and replace the current `appId` with yours.
   - Environment variable (recommended):
     - Create a `.env` file in the project root:
       ```
       REACT_APP_SPEECHLY_APP_ID=your-app-id-here
       ```
     - Update `src/index.js` to read from `process.env.REACT_APP_SPEECHLY_APP_ID`.

Start the dev server:
```
npm start
```
Build for production:
```
npm run build
```

## Usage

- Allow microphone access when prompted.
- Speak naturally. Example commands:
  - “Add expense 45 dollars for groceries today”
  - “Add income 1200 dollars from salary on the 1st”
  - “Add expense 15 for transport”
- You can also add or remove transactions manually through the UI.

Tips:
- Speak clearly and include amount, type (income/expense), and optional category/date.
- If recognition seems off, try simpler sentences first.

## Project Structure (high level)
```
src/
  App.js
  index.js
  index.css
  context/
    context.js
  components/
    ...
```

## Environment Variables
- REACT_APP_SPEECHLY_APP_ID: Your Speechly app ID (public, safe to expose in frontend builds).

## Troubleshooting
- Microphone not working: Check browser permissions (Settings > Privacy > Microphone) and ensure HTTPS or localhost.
- No intent recognized: Verify your Speechly app is active and the `appId` is correct.
- Build issues: Ensure Node 16+ and remove lockfile conflicts before reinstalling (`rm -rf node_modules && npm install` on macOS/Linux or delete folder manually on Windows).

## Contributing
- Fork, create a feature branch, commit, and open a pull request. Please keep PRs focused and include a brief summary.

## Acknowledgements
- Speechly for the voice interface SDK and tooling.
