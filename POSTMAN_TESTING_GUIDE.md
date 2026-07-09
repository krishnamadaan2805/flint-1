# Postman Testing Guide - Complete Walkthrough

## 📋 Prerequisites

1. **Postman** installed (https://www.postman.com/downloads/)
2. **API running** on `http://localhost:5000`
3. **MongoDB running** (local or Docker)
4. **postman_collection.json** imported

---

## 🔧 Initial Setup in Postman

### 1. Create Environment

1. Click **Environments** (bottom left)
2. Click **Create New** → Name it "Dating App Local"
3. Add variables:

| Variable | Initial Value | Type |
|----------|---------------|------|
| base_url | http://localhost:5000 | string |
| access_token | (empty) | string |
| refresh_token | (empty) | string |
| userId | (empty) | string |
| matchId | (empty) | string |
| photoId | (empty) | string |
| playroomId | (empty) | string |
| sessionId | (empty) | string |

4. Click **Save**
5. Select environment from dropdown (top right)

### 2. Import Collection

1. Click **Import** (top left)
2. Select **postman_collection.json**
3. Collection "Dating App API" appears in left sidebar

---

## 🧪 Complete Testing Workflow

### TEST 1: Authentication

#### 1.1 Register New User
```
Method: POST
URL: {{base_url}}/api/auth/register
Body (raw JSON):
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Expected Response (201):**
```json
{
  "userId": "507f1f77bcf86cd799439011",
  "accessToken": "eyJhbGci...",
  "refreshToken": "eyJhbGci...",
  "message": "Registration successful. Complete your profile setup."
}
```

**TODO in Postman:**
1. Copy `userId` from response
2. Set environment variable: `{{userId}}` = copied userId
3. Copy `accessToken` and set: `{{access_token}}` = copied token
4. Copy `refreshToken` and set: `{{refresh_token}}` = copied token

---

#### 1.2 Login with Different Credentials
```
Method: POST
URL: {{base_url}}/api/auth/login
Body (raw JSON):
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Expected Response (200):**
```json
{
  "userId": "507f1f77bcf86cd799439011",
  "accessToken": "eyJhbGci...",
  "refreshToken": "eyJhbGci...",
  "user": {
    "email": "john@example.com",
    "phone": null,
    "status": "active"
  }
}
```

---

#### 1.3 Refresh Token
```
Method: POST
URL: {{base_url}}/api/auth/refresh
Headers: (none needed)
Body (raw JSON):
{
  "refreshToken": "{{refresh_token}}"
}
```

**Expected Response (200):**
```json
{
  "accessToken": "eyJhbGci...",
  "refreshToken": "eyJhbGci..."
}
```

Copy new `accessToken` to `{{access_token}}`

---

### TEST 2: Profile Management

#### 2.1 Create Profile
```
Method: POST
URL: {{base_url}}/api/profile
Headers:
  Authorization: Bearer {{access_token}}
Body (raw JSON):
{
  "name": "John Doe",
  "age": 25,
  "gender": "male",
  "genderPreference": "female",
  "datingType": "serious",
  "bio": "Adventure lover, coffee enthusiast",
  "location": {
    "type": "Point",
    "coordinates": [-73.856077, 40.848447]
  },
  "year": 3,
  "depart": "Computer Science",
  "vibewords": ["adventurous", "tech-savvy", "coffee-lover"]
}
```

**Expected Response (201):**
```json
{
  "profileId": "507f1f77bcf86cd799439012",
  "message": "Profile created successfully"
}
```

---

#### 2.2 Get Your Profile
```
Method: GET
URL: {{base_url}}/api/profile/me
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "profile": {
    "_id": "507f1f77bcf86cd799439012",
    "userId": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "age": 25,
    "gender": "male",
    "bio": "Adventure lover, coffee enthusiast",
    "photos": [],
    "aiAssessmentScore": 0,
    "updatedAt": "2024-04-06T10:30:00.000Z"
  },
  "aiAssessmentScore": 0
}
```

---

#### 2.3 Update Profile
```
Method: PUT
URL: {{base_url}}/api/profile/me
Headers:
  Authorization: Bearer {{access_token}}
Body (raw JSON):
{
  "bio": "Updated bio - love hiking and traveling",
  "genderPreference": "both"
}
```

**Expected Response (200):**
```json
{
  "profile": { ... updated profile ... },
  "message": "Profile updated successfully"
}
```

---

#### 2.4 Upload Photos

⚠️ **Important:** This uses form-data, not raw JSON

```
Method: POST
URL: {{base_url}}/api/profile/photos
Headers:
  Authorization: Bearer {{access_token}}
Body: form-data
  Key: photos (type: File)
  Value: [Click "Select Files" and choose 1-3 image files]
```

**Expected Response (200):**
```json
{
  "uploadedUrls": [
    {
      "url": "/uploads/profiles/507f1f77bcf86cd799439011/1712414400000-photo1.jpg",
      "uploadedAt": "2024-04-06T10:30:00.000Z"
    }
  ],
  "totalPhotos": 1,
  "message": "Photos uploaded successfully"
}
```

**TODO in Postman:**
1. Copy first photo URL (before saving, for later)
2. Extract photoId from database or use the URL for reference

---

#### 2.5 Submit AI Assessment
```
Method: POST
URL: {{base_url}}/api/profile/ai-assessment
Headers:
  Authorization: Bearer {{access_token}}
Body (raw JSON):
{
  "answers": ["adventure", "coffee", "reading", "travel", "outdoors"]
}
```

**Expected Response (200):**
```json
{
  "profile": { ... },
  "aiAssessmentScore": 75.5,
  "message": "AI assessment completed"
}
```

---

### TEST 3: Discovery & Matching

#### 3.1 Get Discovery Feed
```
Method: GET
URL: {{base_url}}/api/feed?distance=50&page=1&limit=20
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "profiles": [
    {
      "_id": "507f1f77bcf86cd799439013",
      "name": "Jane Smith",
      "age": 23,
      "gender": "female",
      "photos": [],
      "aiAssessmentScore": 82
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 5,
    "pages": 1
  }
}
```

**NOTE:** You need another user in database. Create a second user for testing.

---

#### 3.2 Swipe on User
```
Method: POST
URL: {{base_url}}/api/swipe
Headers:
  Authorization: Bearer {{access_token}}
Body (raw JSON):
{
  "toUserId": "507f1f77bcf86cd799439013",
  "direction": "like"
}
```

**Expected Response (200):**
```json
{
  "swipeId": "507f1f77bcf86cd799439014",
  "match": null  // null unless mutual match exists
}
```

*If mutual match exists:*
```json
{
  "swipeId": "507f1f77bcf86cd799439014",
  "match": {
    "matchId": "507f1f77bcf86cd799439015",
    "message": "You have a match!"
  }
}
```

**Set Postman variable:**
- Copy `matchId` if match created
- Or create manually in MongoDB for testing

---

#### 3.3 Search Colleges
```
Method: GET
URL: {{base_url}}/api/colleges/search?query=Harvard&limit=10
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "colleges": [
    {
      "_id": "507f1f77bcf86cd799439016",
      "name": "Harvard University",
      "city": "Cambridge",
      "country": "USA"
    }
  ],
  "count": 1
}
```

---

### TEST 4: Matches & Chat

#### 4.1 Get All Matches
```
Method: GET
URL: {{base_url}}/api/matches
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "matches": [
    {
      "matchId": "507f1f77bcf86cd799439015",
      "otherUser": {
        "_id": "507f1f77bcf86cd799439013",
        "name": "Jane Smith"
      },
      "matchedAt": "2024-04-06T10:30:00.000Z",
      "status": "active"
    }
  ],
  "count": 1
}
```

Set Postman variable:
- Copy `matchId` to `{{matchId}}`

---

#### 4.2 Get Match Detail
```
Method: GET
URL: {{base_url}}/api/matches/{{matchId}}
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "matchId": "507f1f77bcf86cd799439015",
  "otherUser": { ... },
  "matchedAt": "2024-04-06T10:30:00.000Z",
  "compatibilityTest": null,
  "lastMessage": null,
  "playroomActive": false
}
```

---

#### 4.3 Submit Compatibility Test
```
Method: POST
URL: {{base_url}}/api/matches/{{matchId}}/compatibility-test
Headers:
  Authorization: Bearer {{access_token}}
Body (raw JSON):
{
  "answers": [
    {"question": "Favorite activity?", "user1Answer": "hiking", "user2Answer": "hiking"},
    {"question": "Pet preference?", "user1Answer": "dog", "user2Answer": "dog"}
  ]
}
```

**Expected Response (200):**
```json
{
  "compatibilityScore": 85.5,
  "completed": true,
  "message": "Compatibility test submitted"
}
```

---

#### 4.4 Get Chat Messages
```
Method: GET
URL: {{base_url}}/api/matches/{{matchId}}/messages?limit=30
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "messages": [],
  "hasMore": false,
  "cursor": null
}
```

*(Empty on first call)*

---

### TEST 5: Playroom & Games

#### 5.1 Get Playroom
```
Method: GET
URL: {{base_url}}/api/matches/{{matchId}}/playroom
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "playroomId": "507f1f77bcf86cd799439017",
  "spiceLevel": 1,
  "unlockedFeatures": ["storyBuilding", "dareRoulette"],
  "isActive": false,
  "activeSession": null
}
```

Set Postman variable:
- Copy `playroomId` to `{{playroomId}}`

---

#### 5.2 Activate Playroom
```
Method: POST
URL: {{base_url}}/api/matches/{{matchId}}/playroom/activate
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "playroomId": "507f1f77bcf86cd799439017",
  "isActive": true,
  "message": "Playroom activated"
}
```

---

#### 5.3 Start Game Session
```
Method: POST
URL: {{base_url}}/api/playroom/{{playroomId}}/session
Headers:
  Authorization: Bearer {{access_token}}
Body (raw JSON):
{
  "gameType": "dareRoulette"
}
```

**Options for gameType:**
- `dareRoulette`
- `storyBuilding`
- `wyouldYouRather`

**Expected Response (201):**
```json
{
  "sessionId": "507f1f77bcf86cd799439018",
  "gameType": "dareRoulette",
  "gameSession": "507f1f77bcf86cd799439019",
  "message": "dareRoulette game started"
}
```

Set Postman variable:
- Copy `sessionId` to `{{sessionId}}`

---

#### 5.4 Get Playroom Scores
```
Method: GET
URL: {{base_url}}/api/playroom/{{playroomId}}/scores
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "playroomId": "507f1f77bcf86cd799439017",
  "scores": [],
  "spiceLevel": 1
}
```

---

### TEST 6: Gamification

#### 6.1 Claim Reward
```
Method: POST
URL: {{base_url}}/api/rewards/claim
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "rewardId": "507f1f77bcf86cd799439020",
  "pointsAwarded": 10,
  "totalPoints": 10,
  "currentStreak": 1,
  "streakBonus": 0,
  "message": "Claimed 10 points!"
}
```

---

#### 6.2 Get Reward Status
```
Method: GET
URL: {{base_url}}/api/rewards/me
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "rewardId": "507f1f77bcf86cd799439020",
  "currentStreak": 1,
  "totalPoints": 10,
  "lastClaimedAt": "2024-04-06T10:30:00.000Z",
  "claimable": false,
  "nextClaimTime": "2024-04-07T10:30:00.000Z",
  "hoursUntilNextClaim": 24
}
```

---

#### 6.3 Get Notifications
```
Method: GET
URL: {{base_url}}/api/notifications?unread=true
Headers:
  Authorization: Bearer {{access_token}}
```

**Expected Response (200):**
```json
{
  "notifications": [],
  "pagination": { "page": 1, "limit": 20, "total": 0, "pages": 0 },
  "unreadCount": 0
}
```

---

## 🧪 Error Testing

### Test Invalid Token
```
Method: POST
URL: {{base_url}}/api/auth/logout
Headers:
  Authorization: Bearer invalid_token_12345
```

**Expected Response (401):**
```json
{
  "error": "Invalid token"
}
```

---

### Test Missing Email in Register
```
Method: POST
URL: {{base_url}}/api/auth/register
Body (raw JSON):
{
  "password": "password123"
}
```

**Expected Response (400):**
```json
{
  "error": "Email or phone required"
}
```

---

### Test Weak Password
```
Method: POST
URL: {{base_url}}/api/auth/register
Body (raw JSON):
{
  "email": "test@example.com",
  "password": "weak"
}
```

**Expected Response (400):**
```json
{
  "error": "Password must be at least 8 characters"
}
```

---

### Test Duplicate User
```
Method: POST
URL: {{base_url}}/api/auth/register
Body (raw JSON):
{
  "email": "john@example.com",
  "password": "password123"
}
```
*(If user already exists)*

**Expected Response (409):**
```json
{
  "error": "User already exists"
}
```

---

## 📊 Verification Checklist

After running all tests, verify:

- [ ] All status codes are correct (200, 201, 400, 401, 404, 409)
- [ ] Response structures match documentation
- [ ] Error messages are descriptive
- [ ] Environment variables updated properly
- [ ] Photos uploaded to `/uploads/profiles/` directory
- [ ] Tokens have values and work
- [ ] Database records created correctly

---

## 🔍 Debugging Tips

### View Database Directly

If you used Docker:
```
http://localhost:8081
Username: admin
Password: pass
```

### Check Files Uploaded
```bash
# List uploaded files
ls -la uploads/profiles/

# View file size
du -h uploads/profiles/*
```

### View Server Logs
```bash
# If running with npm run dev, logs appear in terminal
# Look for error messages
```

---

## ✅ All Tests Complete!

If all tests pass:
1. ✓ API is fully functional
2. ✓ Database connection working
3. ✓ File uploads working
4. ✓ JWT authentication working
5. ✓ All 43 endpoints accessible
6. ✓ Ready for frontend integration

---

**Happy Testing!** 🚀
