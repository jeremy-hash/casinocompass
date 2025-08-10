# CasinoCompass — Production README

## Overview
This repository contains the CasinoCompass system: a React/React Native AR app (CasinoCompass mobile), an Admin Dashboard (web), and Firebase Cloud Functions for backend automation (payments, notifications, service requests).

This README explains production deployment steps, environment variables, and operational checklist.

---

## Quick environment files
Create a `.env` or set environment variables in your CI with the following keys:

```
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_MAPBOX_TOKEN=
```

---

## Deployment Steps
1. Prepare Firebase project
2. Configure Functions secrets
3. Deploy Cloud Functions
4. Deploy Admin Dashboard
5. Build & publish mobile apps
6. Post-deploy checks
