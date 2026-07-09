# Quick Start Guide - Dating App API

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Edit `.env` file and set:
- `MONGODB_URI` - Your MongoDB connection string
- `JWT_SECRET` - A random secret key
- `REFRESH_TOKEN_SECRET` - Another random secret key
- `PORT` - Server port (default: 5000)

**Quick Setup for Local Development:**
```env
MONGODB_URI=mongodb://localhost:27017/dating_app
JWT_SECRET=dev_jwt_secret_key_12345
REFRESH_TOKEN_SECRET=dev_refresh_token_12345
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

### 3. Start MongoDB

**Option A: Local MongoDB**
```bash
# On Windows
mongod

# On Mac with Homebrew
brew services start mongodb-community

# On Linux
sudo systemctl start mongod
```

**Option B: MongoDB Atlas (Cloud)**
- Create account at https://www.mongodb.com/cloud/atlas
- Create a cluster and copy connection string
- Update `MONGODB_URI` in `.env`

### 4. Start the Server

```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
```

You should see:
```
✓ MongoDB Connected: localhost
✓ Cloudinary Connected: [bucket-name] (or ⚠ Cloudinary Connection skipped)
Dating app server running on port 5000
```

### 5. Test the API

Visit: `http://localhost:5000/health`

Expected response:
```json
{
  "status": "OK",
  "message": "Dating app API is running",
  "timestamp": "2024-04-06T10:30:00.000Z"
}
```

---

## Testing with Postman

### Import Collection

1. Open Postman
2. Click **Import** → **Link**
3. Paste: `./postman_collection.json` or copy-paste the collection JSON
4. Import the collection

### Set Up Environment Variables in Postman

1. Create a new Environment called "Dating App Local"
2. Add variables:
   - `base_url`: `http://localhost:5000`
   - `access_token`: (will be populated after login)
   - `userId`: (will be populated after login)

### Quick Test Flow

#### 1. **Register**
```
POST /api/auth/register
Body:
{
  "email": "test@example.com",
  "password": "password123"
}
```
Save the `userId` from response.

#### 2. **Login**
```
POST /api/auth/login
Body:
{
  "email": "test@example.com",
  "password": "password123"
}
```
Copy `accessToken` to Postman environment variable.

#### 3. **Create Profile**
```
POST /api/profile
Headers: Authorization: Bearer {{access_token}}
Body:
{
  "name": "John Doe",
  "age": 25,
  "gender": "male",
  "genderPreference": "female",
  "datingType": "serious",
  "location": {
    "type": "Point",
    "coordinates": [-73.856077, 40.848447]
  }
}
```

#### 4. **Get Your  Profile**
```
GET /api/profile/me
Headers: Authorization: Bearer {{access_token}}
```

#### 5. **Upload Photos**
```
POST /api/profile/photos
Headers: Authorization: Bearer {{access_token}}
Body: form-data
  Key: "photos" (type: File)
  Value: [Select an image file]
```

---

## File Structure

```
dating/
├── config/
│   ├── database.js          # MongoDB connection config
│   ├── cloudinary.js              # Cloudinary configuration
│   └── multer.js           # File upload configuration
├── controllers/             # 43 API endpoint handlers
├── models/                  # 24 MongoDB models
├── middleware/              # Auth, error handling
├── routes/                  # All 43 API routes
├── utils/
│   ├── uploadService.js    # Cloudinary & local upload handler
│   └── tokenService.js     # JWT token utilities
├── app.js                   # Express + Socket.io setup
├── server.js                # Entry point
├── package.json
├── .env.example
└── README.md
```

---

## Database Models Created

✓ User - Authentication
✓ Profile - User profiles
✓ Swipe - Like/pass actions
✓ Match - Matched users
✓ Message - Chat messages
✓ CompatibilityTest - Match compatibility
✓ Playroom - Game hub
✓ PlayroomSession - Active game
✓ PlayroomScore - Game scores
✓ DareRouletteSession - Dare game
✓ DareSpin - Wheel spin
✓ DareConsent - Dare acceptance
✓ DareCard - Dare task
✓ DareCompletion - Dare submission
✓ StorySession - Co-writing session
✓ StoryEntry - Story lines
✓ StoryExport - Exported story
✓ WYRSession - Would you rather game
✓ WYRQuestion - WYR question
✓ WYRAnswer - Answer submission
✓ Notification - User alerts
✓ Reward - Gamification points
✓ NewsFeed - News/tips content
✓ College - College database

---

## Api Endpoints Summary

### Auth (6)
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`

### Profile (7)
- `POST /api/profile` - Create
- `GET /api/profile/me` - Get own
- `PUT /api/profile/me` - Update
- `POST /api/profile/ai-assessment`
- `GET /api/profile/:userId` - View other
- `POST /api/profile/photos` - Upload
- `DELETE /api/profile/photos/:photoId`

### Discovery (3)
- `GET /api/feed` - Discovery feed
- `POST /api/swipe` - Like/pass
- `GET /api/colleges/search`

### Matches & Chat (6)
- `GET /api/matches`
- `GET /api/matches/:matchId`
- `POST /api/matches/:matchId/compatibility-test`
- `GET /api/matches/:matchId/messages`
- `WS ws://api/chat/:matchId`
- `DELETE /api/matches/:matchId`

### Playroom (5)
- `GET /api/matches/:matchId/playroom`
- `POST /api/matches/:matchId/playroom/activate`
- `POST /api/playroom/:playroomId/session`
- `PATCH /api/playroom/:playroomId/session/:sessionId/end`
- `GET /api/playroom/:playroomId/scores`

### Dare Roulette (4)
- `POST /api/dare/:drSessionId/spin`
- `POST /api/dare/spin/:spinId/consent`
- `POST /api/dare/card/:dareCardId/complete`
- `PATCH /api/dare/completion/:completionId/rate`

### Story Builder (4)
- `GET /api/story/:storySessionId`
- `POST /api/story/:storySessionId/entry`
- `POST /api/story/:storySessionId/like/:entryId`
- `POST /api/story/:storySessionId/export`

### Would You Rather (3)
- `GET /api/wyr/:wyrSessionId`
- `POST /api/wyr/question/:questionId/answer`
- `PATCH /api/wyr/answer/:answerId/react`

### Gamification (5)
- `POST /api/rewards/claim`
- `GET /api/rewards/me`
- `GET /api/feed/news`
- `GET /api/notifications`
- `PATCH /api/notifications/:notifId/read`

---

## File Upload

### Supported Methods

1. **Cloudinary** (if configured)
   - Requires AWS credentials in `.env`
   - Files stored in S3 bucket
   - Publicly accessible URLs

2. **Local Storage** (default)
   - Files stored in `./uploads/` directory
   - Accessible via `/uploads/` route
   - No AWS configuration needed

### File Upload Example

```bash
curl -X POST http://localhost:5000/api/profile/photos \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "photos=@photo1.jpg" \
  -F "photos=@photo2.jpg"
```

Response:
```json
{
  "uploadedUrls": [
    {
      "url": "/uploads/profiles/userId/1712414400000-photo1.jpg",
      "uploadedAt": "2024-04-06T10:30:00.000Z"
    }
  ],
  "totalPhotos": 1,
  "message": "Photos uploaded successfully"
}
```

---

## Troubleshooting

### MongoDB Connection Failed
```
✗ Database Connection Error: connect ECONNREFUSED
```
**Solution:**
- Ensure MongoDB is running: `mongod` or check MongoDB service
- Check `MONGODB_URI` in `.env`
- For Atlas: verify IP whitelist and connection string

### Port Already in Use
```
Error: listen EADDRINUSE :::5000
```
**Solution:**
```bash
# Kill process on port 5000
# On Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# On Mac/Linux
lsof -i :5000
kill -9 <PID>
```

### File Upload Not Working
- Ensure `./uploads/` directory permissions
- Check multer configuration in `config/multer.js`
- Verify file size < 10MB for profile photos

### Auth Token Expired
```json
{"error": "Token expired"}
```
**Solution:**
- Use refresh endpoint to get new token
  ```
  POST /api/auth/refresh
  Body: { "refreshToken": "..." }
  ```

---

## Development Tips

### Enable Debug Logging
```bash
DEBUG=* npm run dev
```

### Run Tests
```bash
npm test
```

### Lint Code
```bash
npm run lint
```

### Database Seeding (For Testing)

Create sample data using Postman or scripts:

```javascript
// Example user creation flow
1. Register
2. Login
3. Create profile
4. Create test collection in DB/seed data
```

---

## Production Deployment

### Before Deploying

1. Update `.env` for production
   ```
   NODE_ENV=production
   JWT_SECRET=use_long_random_key
   MONGODB_URI=your_production_db_url
   ```

2. Update dependencies
   ```bash
   npm install --production
   ```

3. Build/optimize
   ```bash
   npm run build
   ```

### Deploy Options

- **Heroku:** `git push heroku main`
- **AWS EC2/ECS:** Docker container
- **DigitalOcean:** Node.js app
- **Railway/Render:** Serverless deployment

---

## Support & Issues

For bugs or questions:
1. Check error logs: `npm run dev`
2. Review API docs in `README.md`
3. Check MongoDB connection
4. Verify environment variables
5. Review controller implementations

---

**Created**: April 2024
**Version**: 1.0.0
**Status**: Ready for Testing
