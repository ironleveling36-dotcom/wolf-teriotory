# BulbPanel — Railway + private Firebase

## Deploy
1. Upload this folder to Railway
2. Start: `gunicorn app:app --bind 0.0.0.0:$PORT`
3. Optional env:
   - `BULB_AUTH_KEY=Wolf`  (panel login key)
   - `SECRET_KEY=` long random string for sessions

## Panel login
Open site → access key **Wolf** (or your BULB_AUTH_KEY).
Without login, devices/messages APIs return 401.

## Make Firebase work ONLY on your panel
Anyone with a public `.firebaseio.com` URL can still read data
unless you lock rules. Do this in Firebase Console:

Realtime Database → Rules:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

Or (legacy database secret style — panel uses `?auth=SECRET`):

Keep using a **database secret** from:
Project settings → Service accounts → Database secrets

In BulbPanel Settings add:
- URL: `https://YOUR-project-default-rtdb.firebaseio.com`
- Secret: paste the database secret

The panel server stores the secret and fetches SMS/numbers server-side.
The browser never gets the secret and never talks to Firebase directly.

Result:
- Your panel (Wolf login) → full numbers + live messages
- Other people / other panels without secret → PERMISSION_DENIED
- Raw URL in browser without secret → denied after rules lock

## Note
If rules stay open (`.read: true`), any site can still read the JSON.
Lock rules + put secret only in BulbPanel.
