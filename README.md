# Social App 💬

A full-stack MERN social network. Sign up, share posts with photos, like posts, follow people, see what's trending, and chat with other users in real time over Socket.IO.

## Features

- **Accounts:** sign up and log in with hashed passwords (bcrypt) and JWT cookies, plus a profile picture
- **Posts:** share a post with text and a photo; update and delete your own posts
- **Timeline:** see your posts and posts from people you follow
- **Likes:** like and unlike posts
- **Follow system:** follow and unfollow users, with Followings and Followers counts on your profile card
- **Profile:** cover image, profile picture, name, about text and your posts
- **Trends for you:** a trending hashtags panel
- **Real-time chat:** a chat list with online status, live messages over Socket.IO, an emoji picker and message times
- **Security:** rate limiting (express-rate-limit), XSS cleaning (xss-clean) and request validation (express-validator)

## Tech stack

**Frontend** (`client/`)
- React 18, React Router
- Redux Toolkit
- Bootstrap and React Bootstrap
- Axios, socket.io-client, react-input-emoji, date-fns
- react-hot-toast, react-toastify, react-icons

**Backend** (`server/`)
- Node.js and Express
- MongoDB with Mongoose
- JSON Web Tokens, bcryptjs, cookie-parser
- multer, express-validator, express-rate-limit, xss-clean, cors

**Real-time server** (`socket/`)
- Socket.IO

## How it fits together

```
client (React, :3000) ──REST──▶ server (Express, :4000) ──▶ MongoDB
        │
        └──WebSocket──▶ socket (Socket.IO, :8800)
```

The socket server tracks which users are online and passes messages straight to the receiver. Messages are also saved through the REST API.

## Getting started

### 1. Requirements

- Node.js 18 or newer
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### 2. Server

```bash
cd server
npm install
```

Create `server/.env`:

```bash
MONGO_ATLAS_URL=your_mongodb_connection_string
JWT_ACTIVATION_KEY=your_jwt_secret
DEFAULT_DEMO_ID=optional_demo_user_id
```

Start it:

```bash
npm run dev
```

The API runs on `http://localhost:4000`. To fill the database with sample users, open `http://localhost:4000/api/seed/users`.

### 3. Socket server

```bash
cd socket
npm install
npm start
```

It runs on port `8800` and accepts connections from `http://localhost:3000`.

### 4. Client

```bash
cd client
npm install
```

Create `client/.env`:

```bash
REACT_APP_BASE_URL=http://localhost:4000
```

For local chat, set the socket address in `client/src/pages/Chats.js` to `http://localhost:8800`. Then start the client:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## API

| Base path       | Method   | Route                     | What it does                        |
| --------------- | -------- | ------------------------- | ----------------------------------- |
| `/api/auth`     | `POST`   | `/register`               | Create an account                   |
|                 | `POST`   | `/login`                  | Log in                              |
| `/api/users`    | `GET`    | `/`                       | Get all users                       |
|                 | `GET`    | `/:id`                    | Get a user                          |
|                 | `GET`    | `/search`                 | Search users                        |
|                 | `PUT`    | `/:id`                    | Update a user                       |
|                 | `DELETE` | `/:id`                    | Delete a user                       |
|                 | `PUT`    | `/follow/:id`             | Follow a user                       |
|                 | `PUT`    | `/unfollow/:id`           | Unfollow a user                     |
| `/api/posts`    | `GET`    | `/`                       | Get all posts                       |
|                 | `GET`    | `/:id`                    | Get a post                          |
|                 | `GET`    | `/user/:id`               | Get a user's posts                  |
|                 | `GET`    | `/timelinepost/:id`       | Get a user's timeline               |
|                 | `POST`   | `/`                       | Create a post                       |
|                 | `PUT`    | `/:id`                    | Update a post                       |
|                 | `DELETE` | `/:id`                    | Delete a post                       |
|                 | `PUT`    | `/like/:id`               | Like or unlike a post               |
| `/api/chat`     | `POST`   | `/`                       | Start a chat                        |
|                 | `GET`    | `/:userId`                | Get a user's chats                  |
|                 | `GET`    | `/find/:firstId/:secondId`| Find the chat between two users     |
|                 | `DELETE` | `/:chatId`                | Delete a chat                       |
| `/api/messages` | `POST`   | `/`                       | Send a message                      |
|                 | `GET`    | `/:chatId`                | Get a chat's messages               |
| `/api/seed`     | `GET`    | `/users`                  | Seed sample users                   |

### Socket.IO events

| Event             | Direction        | What it does                              |
| ----------------- | ---------------- | ----------------------------------------- |
| `new-user-add`    | client → server  | Mark a user as online                     |
| `get-users`       | server → clients | Send the list of online users             |
| `send-message`    | client → server  | Send a message to a user                  |
| `recieve-message` | server → client  | Deliver a message to the receiver         |

## Project structure

```
client/src/
├── api/              # API calls
├── app/store.js      # Redux store
├── pages/            # Home, Profile, Chats, auth (SignUp, Login), Error
├── components/
│   ├── posts/        # PostShare, timeline, post card, update post
│   ├── profile/      # ProfileCard, FollowersCard, FollowUser
│   ├── infoSide/     # Home/Chats icons, TrendCard
│   ├── chats/        # Conversation, ChatBox, chat slice
│   ├── users/        # User info, update user, users slice
│   └── logoSearch/   # Logo and #Explore search
└── routers/          # App routes

server/src/
├── app.js            # Express app, middleware and routes
├── index.js          # Server start (port 4000)
├── config/db.js      # MongoDB connection
├── models/           # User, Post, Chat, Message
├── controllers/      # Auth, user, post, chat, message, seed
├── routers/          # API routes
├── middlewares/      # Auth and file upload
├── validators/       # Request validation
└── helpers/          # JWT and cookie helpers

socket/index.js       # Socket.IO server (port 8800)
```

## Scripts

| Folder    | Command         | What it does         |
| --------- | --------------- | -------------------- |
| `server/` | `npm run dev`   | Start with nodemon   |
| `server/` | `npm start`     | Start with node      |
| `socket/` | `npm start`     | Start with nodemon   |
| `client/` | `npm start`     | Start the dev server |
| `client/` | `npm run build` | Build for production |
