# BeyondMaps frontend

The React 19 and Vite app for customers and admins. Setup and environment variables are in the
[main README](../README.md).

```bash
npm install
npm run dev       # http://localhost:5173, with the API on port 5000
npm run build
npm run lint
```

| Folder | Contents |
| --- | --- |
| `src/pages/` | One file per page: home, tour details, login, account and admin |
| `src/components/` | Shared parts of the pages |
| `src/utils/` | Helpers |
| `src/firebase.js` | Phone login set-up |
