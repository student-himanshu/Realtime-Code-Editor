# Realtime Code Editor — Local Setup Guide

A real-time collaborative code editor built with React, Node.js, Express, and Socket.IO.

## 1. Prerequisites

Install the following software before starting:

- **Node.js (LTS):** https://nodejs.org/
- **Git:** https://git-scm.com/downloads
- **Visual Studio Code:** https://code.visualstudio.com/

Verify the installations in PowerShell:

```powershell
node --version
npm --version
git --version
```

## 2. Clone the Repository

Open PowerShell and navigate to your preferred projects directory:

```powershell
cd $HOME\Desktop
```

Clone the repository and enter the project folder:

```powershell
git clone https://github.com/student-himanshu/Realtime-Code-Editor.git
cd Realtime-Code-Editor
```

Open the project in VS Code:

```powershell
code .
```

**Important:** If you already have a local copy, navigate to that folder instead of cloning it again. To keep existing projects untouched, use a separate folder for this project.

## 3. Install Dependencies

From the project root, run:

```powershell
npm ci
```

This installs the dependencies listed in `package-lock.json` into the project's local `node_modules` directory.

Verify that the installation completed successfully. Deprecation warnings may appear because some dependencies are outdated. Do not run `npm audit fix --force` without reviewing its impact.

## 4. Configure Environment Variables

Create or verify the `.env` file in the project root, alongside `package.json`.

Required local configuration:

```env
REACT_APP_BACKEND_URL=http://localhost:5000
```

To inspect the current configuration:

```powershell
Get-Content .env
```

To set the local backend URL:

```powershell
Set-Content .env 'REACT_APP_BACKEND_URL=http://localhost:5000'
```

This variable tells the React frontend where to connect to the Socket.IO backend.

**Security:** Do not commit passwords, API keys, or other secrets to GitHub. Keep local configuration files out of version control when they contain sensitive information.

## 5. Start the Backend Server

Open the first VS Code terminal and ensure that you are in the project root:

```powershell
npm run prod
```

This executes `node server.js` and starts the Express and Socket.IO server.

Expected output:

```text
Listening on port 5000
```

Keep this terminal open while using the application.

For development with automatic server restarts, you can use:

```powershell
npm run dev
```

Use either backend command, not both simultaneously.

## 6. Start the Frontend Server

Open a second terminal in VS Code and navigate to the same project directory:

```powershell
cd $HOME\Desktop\Realtime-Code-Editor
```

Start React:

```powershell
npm start
```

The application should open at:

**http://localhost:3000**

If the browser does not open automatically, enter the URL manually.

Keep both terminals running while using the application.

## 7. Test Real-Time Collaboration

1. Open http://localhost:3000.
2. Enter a username.
3. Click **new room** to generate a Room ID.
4. Click **Join** to enter the editor.
5. Copy the Room ID.
6. Open a second browser tab at http://localhost:3000.
7. Enter a different username and the same Room ID.
8. Join the room and edit some code.

Verify whether code changes appear in both sessions.

## 8. Stop the Application

To stop the application, press **Ctrl + C** in each running terminal separately.

- **Backend terminal:** Stops the Node.js server.
- **Frontend terminal:** Stops the React development server.

Stopping the servers does not delete your code or uninstall dependencies.

## 9. Restart the Application

Whenever you want to use the project again, open two terminals in the project root.

**Terminal 1 — Backend**

```powershell
npm run prod
```

**Terminal 2 — Frontend**

```powershell
npm start
```

Then open http://localhost:3000.

You do not need to run `npm ci` every time. Run it again only when you need to restore the dependencies, such as after a fresh clone or when the installed dependencies are missing.

## 10. Troubleshooting

### Node.js or npm is not recognized

Reinstall Node.js LTS, reopen PowerShell, and verify the version commands.

### Cannot find module

From the project root, run:

```powershell
npm ci
```

### Port already in use

If port 3000 or 5000 is occupied, identify the process before stopping it. Avoid terminating another project's server unnecessarily.

### Frontend cannot connect to the backend

Verify that the backend is running on port 5000 and that `.env` contains:

```env
REACT_APP_BACKEND_URL=http://localhost:5000
```

Restart the frontend after changing `.env`.

### Dependency security warnings

Inspect the report using:

```powershell
npm audit
```

Review the affected packages before applying dependency updates, especially breaking upgrades.

## 11. Useful Commands

| Command            | Purpose                        |
| ------------------ | ------------------------------ |
| `node --version`   | Check Node.js version          |
| `npm --version`    | Check npm version              |
| `git --version`    | Check Git installation         |
| `npm ci`           | Install locked dependencies    |
| `npm start`        | Start the React frontend       |
| `npm run prod`     | Start the backend              |
| `npm run dev`      | Start the backend with Nodemon |
| `npm run build`    | Build the React frontend       |
| `npm test`         | Run the React test runner      |
| `git status`       | Check repository changes       |
| `Get-Content .env` | View environment configuration |
| `Ctrl + C`         | Stop a running server          |

## 12. Technology Stack

- **Frontend:** React
- **Code Editor:** CodeMirror
- **Backend:** Node.js and Express
- **Real-Time Communication:** Socket.IO
- **Routing:** React Router
- **Environment Configuration:** `.env`
- **Package Management:** npm

## Important Notes

- Run all npm commands from the project root.
- Run the frontend and backend in separate terminals.
- The default local URLs are `http://localhost:3000` and `http://localhost:5000`.
- This setup is intended for local development and testing, not production deployment.
- The repository's dependency installation and application runtime should be tested locally before claiming the application works fully.
