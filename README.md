# TaskManager

[TaskManager](https://task-manager-gules-nu.vercel.app/) lets you create, edit, and complete tasks. Filter by status, manage notifications, and sign in with email or Google.

## Run locally

Use Node.js 26 and start the [API](https://github.com/obinesto/task-manager-backend) with MongoDB. Set these values in `.env.local` and authorize the frontend origin in Google OAuth.

```dotenv
VITE_BASE_API_URL=http://localhost:10000/api
VITE_GOOGLE_CLIENT_ID=
```

Run `npm ci` and `npm run dev`. Open the address Vite prints. For profile photos, set `VITE_CLOUDINARY_CLOUD_NAME` and `VITE_CLOUDINARY_UPLOAD_PRESET`.

[Dependabot guide](.github/DEPENDENCY_UPDATES.md) · [MIT License](LICENSE)
