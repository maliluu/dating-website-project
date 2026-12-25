# Linkup

A full-stack dating app where people create a profile, swipe on others nearby and chat when they match. Built with React, Flask and SQLite.

## Features

- Sign up and sign in
- Profiles with a photo, bio and map location
- Matching by age, gender and distance
- Like or dislike, with a match when both people like each other
- Messages between users

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React, React Router, Axios, Leaflet |
| Backend | Python, Flask, PyJWT, GeoPy |
| Database | SQLite |

## Run it

You need Python 3 and Node.js.

**Backend**, from the project folder:

```bash
python3 -m venv venv
source venv/bin/activate
pip install flask flask-cors pyjwt geopy
sqlite3 linkup.db < schema.sql
python app.py
```

**Frontend**, in a second terminal:

```bash
cd linkup-react
npm install
npm start
```

Open http://localhost:3000.

## Main endpoints

| Method | Path | Action |
| --- | --- | --- |
| POST | `/signup` | Create an account |
| POST | `/signin` | Sign in and get a token |
| PUT | `/api/userprofile/<id>` | Update a profile |
| PUT | `/api/user/preferences/<id>` | Update preferences |
| GET | `/api/matches/<id>` | Find suitable people nearby |
| POST | `/api/swipes` | Like or dislike someone |
| POST | `/send_message` | Send a message |
| GET | `/get_messages` | Read a conversation |

## Security status

This is a learning project and isn't ready for real users:

- [ ] Require a valid token on every private endpoint
- [ ] Use bcrypt or Argon2 for passwords instead of SHA-256
- [ ] Move the secret key to an environment variable
- [ ] Stop sending exact locations to other users
