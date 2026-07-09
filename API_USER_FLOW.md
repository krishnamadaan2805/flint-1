# User Flow: Login to Game

This document describes the primary user flow from authentication through matchmaking and into playroom game sessions. It includes the ordered API calls, the IDs that flow between them, and the request/response JSON shapes used by this backend.

> All protected routes require `Authorization: Bearer <accessToken>` in headers.

---

## 1. Authentication

### 1.1 Register

POST `/api/auth/register`

Request:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Response:
```json
{
  "userId": "645f1c0d9c1e012345678901",
  "accessToken": "<jwt-access-token>",
  "refreshToken": "<refresh-token>",
  "message": "Registration successful. Complete your profile setup."
}
```

Output IDs:
- `userId`
- `accessToken`
- `refreshToken`

### 1.2 Login

POST `/api/auth/login`

Request:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Response:
```json
{
  "userId": "645f1c0d9c1e012345678901",
  "accessToken": "<jwt-access-token>",
  "refreshToken": "<refresh-token>",
  "user": {
    "email": "user@example.com",
    "phone": null,
    "status": "active"
  }
}
```

Output IDs:
- `userId`
- `accessToken`
- `refreshToken`

### 1.3 Refresh access token

POST `/api/auth/refresh`

Request:
```json
{
  "refreshToken": "<refresh-token>"
}
```

Response:
```json
{
  "accessToken": "<new-access-token>",
  "refreshToken": "<new-refresh-token>"
}
```

### 1.4 Logout

POST `/api/auth/logout`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "message": "Logout successful"
}
```

---

## 2. Profile Setup

### 2.1 Create profile

POST `/api/profile`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "name": "Jane Doe",
  "age": 24,
  "gender": "female",
  "genderPreference": "male",
  "datingType": "serious",
  "location": { "type": "Point", "coordinates": [77.5946, 12.9716] },
  "photos": ["https://example.com/photo1.jpg"],
  "collegeId": "646a2b3c4d5e678901234567",
  "interests": ["music", "movies", "travel", "food", "sports", "art", "books", "fitness", "fashion", "photography", "dance", "yoga", "gaming", "volunteering", "culture"],
  "personality": {
    "introvertExtrovert": 60,
    "chillIntense": 40,
    "homebodyAdventurous": 70,
    "traits": ["creative", "funny", "kind"]
  },
  "year": "3rd",
  "depart": "Computer Science",
  "vibewords": ["chill", "curious", "ambitious"]
}
```

Response:
```json
{
  "profileId": "646f3a2b9d1234567890abcd",
  "message": "Profile created successfully"
}
```

Output IDs:
- `profileId`

### 2.2 Get my profile

GET `/api/profile/me`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "profile": {
    "userId": "645f1c0d9c1e012345678901",
    "name": "Jane Doe",
    "age": 24,
    "gender": "female",
    "genderPreference": "male",
    "datingType": "serious",
    "bio": "I love music, travel and good conversations.",
    "location": { "type": "Point", "coordinates": [77.5946, 12.9716] },
    "photos": [
      {
        "url": "https://example.com/photo1.jpg",
        "publicId": "profile_pic_1",
        "uploadedAt": "2026-05-20T10:00:00.000Z"
      }
    ],
    "collegeId": {
      "_id": "646a2b3c4d5e678901234567",
      "name": "Example College",
      "city": "City"
    },
    "interests": ["music", "movies", "travel", "food"],
    "personality": {
      "introvertExtrovert": 60,
      "chillIntense": 40,
      "homebodyAdventurous": 70,
      "traits": ["creative", "funny", "kind"]
    },
    "year": 3,
    "depart": "Computer Science",
    "vibewords": ["chill", "curious", "ambitious"],
    "aiAssessmentScore": 72
  },
  "aiAssessmentScore": 72
}
```

### 2.3 Update my profile

PUT `/api/profile/me`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "bio": "Music lover and adventure seeker.",
  "location": { "type": "Point", "coordinates": [77.6000, 12.9700] },
  "genderPreference": "male",
  "datingType": "serious",
  "interests": ["music", "movies", "travel", "food", "fitness"],
  "personality": {
    "introvertExtrovert": 65,
    "chillIntense": 45,
    "homebodyAdventurous": 75,
    "traits": ["creative", "funny", "kind"]
  },
  "year": 3,
  "depart": "Computer Science",
  "vibewords": ["chill", "curious", "ambitious"]
}
```

Response:
```json
{
  "profile": {
    "userId": "645f1c0d9c1e012345678901",
    "name": "Jane Doe",
    "age": 24,
    "gender": "female",
    "genderPreference": "male",
    "datingType": "serious",
    "bio": "Music lover and adventure seeker.",
    "location": { "type": "Point", "coordinates": [77.6000, 12.9700] },
    "photos": [
      {
        "url": "https://example.com/photo1.jpg",
        "publicId": "profile_pic_1",
        "uploadedAt": "2026-05-20T10:00:00.000Z"
      }
    ],
    "collegeId": {
      "_id": "646a2b3c4d5e678901234567",
      "name": "Example College",
      "city": "City"
    },
    "interests": ["music", "movies", "travel", "food", "fitness"],
    "personality": {
      "introvertExtrovert": 65,
      "chillIntense": 45,
      "homebodyAdventurous": 75,
      "traits": ["creative", "funny", "kind"]
    },
    "year": 3,
    "depart": "Computer Science",
    "vibewords": ["chill", "curious", "ambitious"],
    "aiAssessmentScore": 72
  },
  "message": "Profile updated successfully"
}
```

### 2.4 Submit AI assessment

POST `/api/profile/ai-assessment`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "answers": [
    { "questionId": "q1", "answer": "A" },
    { "questionId": "q2", "answer": "B" },
    { "questionId": "q3", "answer": "C" }
  ]
}
```

Response:
```json
{
  "profile": {
    "userId": "645f1c0d9c1e012345678901",
    "name": "Jane Doe",
    "aiAssessmentScore": 84,
    "updatedAt": "2026-05-20T12:00:00.000Z"
  },
  "aiAssessmentScore": 84,
  "message": "AI assessment completed"
}
```

### 2.5 View another user's profile

GET `/api/profile/:userId`

Response:
```json
{
  "profile": {
    "name": "Alex",
    "age": 23,
    "gender": "male",
    "bio": "Love hiking and music",
    "photos": [
      {
        "url": "https://example.com/alex1.jpg",
        "publicId": "alex_photo_1",
        "uploadedAt": "2026-05-18T08:00:00.000Z"
      }
    ],
    "aiAssessmentScore": 81,
    "college": {
      "_id": "646a2b3c4d5e678901234567",
      "name": "Example College",
      "city": "City"
    }
  }
}
```

### 2.6 Upload profile photos

POST `/api/profile/photos`

Headers:
```
Authorization: Bearer <accessToken>
Content-Type: multipart/form-data
```

Form data:
- `photos`: one or more image files (max 6 total photos)

Response:
```json
{
  "uploadedUrls": [
    {
      "url": "https://example.com/photo2.jpg",
      "publicId": "profile_pic_2",
      "uploadedAt": "2026-05-20T11:00:00.000Z"
    }
  ],
  "totalPhotos": 2,
  "avatarUrl": "https://example.com/photo1.jpg",
  "message": "Photos uploaded successfully"
}
```

### 2.7 Delete a profile photo

DELETE `/api/profile/photos/:photoId`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "message": "Photo deleted successfully",
  "totalPhotos": 1
}
```

---

## 3. Discover and Match

### 3.1 Get discovery feed

GET `/api/feed?distance=50&page=1&limit=20`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "profiles": [
    {
      "_id": "64701f5c8a1234567890abcd",
      "name": "Alex",
      "age": 23,
      "gender": "male",
      "bio": "Love hiking and music",
      "photos": [...],
      "aiAssessmentScore": 81,
      "college": { "_id": "646a2b3c4d5e678901234567", "name": "Example College", "city": "City" },
      "year": "2nd",
      "depart": "Engineering",
      "vibewords": [...]
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

### 3.2 Swipe on a user

POST `/api/swipe`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "toUserId": "64701f5c8a1234567890abcd",
  "direction": "like"
}
```

Response when there is no immediate mutual match:
```json
{
  "swipeId": "6481a2bb3c4d5e6789012345",
 "match": null
}
```

Response when a mutual match is created:
```json
{
  "swipeId": "6481a2bb3c4d5e6789012345",
  "match": {
    "matchId": "6481a2bb3c4d5e6789012346",
    "message": "You have a match!"
  }
}
```

Output IDs:
- `swipeId`
- `matchId` (when created)

### 3.3 Optional: Handle incoming swipes

GET `/api/swipes/incoming`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "swipes": [
    {
      "swipeId": "6482b3cc4d5e678901234567",
      "fromUserId": "64701f5c8a1234567890abcd",
      "fromUserProfile": {
        "userId": "64701f5c8a1234567890abcd",
        "name": "Alex",
        "age": 23,
        "bio": "Love hiking and music",
        "gender": "male",
        "photos": [...],
        "year": "2nd",
        "depart": "Engineering",
        "vibewords": [...]
      },
      "swipedAt": "2026-05-07T12:00:00.000Z"
    }
  ]
}
```

### 3.4 Accept an incoming swipe and create a match

POST `/api/swipes/:swipeId/accept`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "swipeId": "6482b3cc4d5e678901234567",
  "match": {
    "matchId": "6482b3cc4d5e678901234568",
    "message": "Swipe accepted and match created."
  }
}
```

Output IDs:
- `matchId`

---

## 4. Confessions and Polls

### 4.1 Submit a confession

POST `/api/confessions`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "text": "I have a crush on someone in my class, but I'm too shy to say anything.",
  "isAnonymous": true,
  "tags": ["crush", "college"]
}
```

Response:
```json
{
  "success": true,
  "confession": {
    "_id": "6483f5dd6f7a890123456789",
    "author": null,
    "text": "I have a crush on someone in my class, but I'm too shy to say anything.",
    "isAnonymous": true,
    "tags": ["crush", "college"],
    "reactions": {},
    "reactionCount": 0,
    "commentsCount": 0,
    "status": "pending",
    "createdAt": "2026-05-13T13:00:00.000Z",
    "updatedAt": "2026-05-13T13:00:00.000Z"
  }
}
```

### 4.2 Get approved confessions

GET `/api/confessions?page=1&limit=10&tag=crush&sort=trending`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "confessions": [
    {
      "_id": "6483f5dd6f7a890123456789",
      "author": null,
      "text": "I have a crush on someone in my class, but I'm too shy to say anything.",
      "isAnonymous": true,
      "tags": ["crush", "college"],
      "reactions": {},
      "reactionCount": 0,
      "commentsCount": 0,
      "status": "approved",
      "createdAt": "2026-05-13T13:00:00.000Z",
      "updatedAt": "2026-05-13T13:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 1,
    "pages": 1
  }
}
```

### 4.2.1 Add a comment to a confession

POST `/api/comments`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "targetType": "confession",
  "targetId": "6483f5dd6f7a890123456789",
  "text": "This is exactly how I feel too!"
}
```

Response:
```json
{
  "success": true,
  "comment": {
    "_id": "64845cf17f1a890123456789",
    "author": "645f1c0d9c1e012345678901",
    "targetType": "confession",
    "targetId": "6483f5dd6f7a890123456789",
    "text": "This is exactly how I feel too!",
    "createdAt": "2026-05-13T14:00:00.000Z",
    "updatedAt": "2026-05-13T14:00:00.000Z"
  }
}
```

### 4.2.2 List comments for a confession

GET `/api/comments?targetType=confession&targetId=6483f5dd6f7a890123456789`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "comments": [
    {
      "_id": "64845cf17f1a890123456789",
      "author": "645f1c0d9c1e012345678901",
      "targetType": "confession",
      "targetId": "6483f5dd6f7a890123456789",
      "text": "This is exactly how I feel too!",
      "createdAt": "2026-05-13T14:00:00.000Z",
      "updatedAt": "2026-05-13T14:00:00.000Z"
    }
  ]
}
```

### 4.2.3 React to a confession

POST `/api/reactions`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "targetType": "confession",
  "targetId": "6483f5dd6f7a890123456789",
  "emoji": "❤️"
}
```

Response:
```json
{
  "success": true,
  "reaction": {
    "_id": "64846df27f1a890123456789",
    "user": "645f1c0d9c1e012345678901",
    "targetType": "confession",
    "targetId": "6483f5dd6f7a890123456789",
    "emoji": "❤️",
    "createdAt": "2026-05-13T14:05:00.000Z",
    "updatedAt": "2026-05-13T14:05:00.000Z"
  }
}
```

### 4.2.4 Toggle a reaction on a confession

POST `/api/reactions/toggle`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "targetType": "confession",
  "targetId": "6483f5dd6f7a890123456789",
  "emoji": "😂"
}
```

Response when adding or changing a reaction:
```json
{
  "success": true,
  "message": "Reaction added",
  "reaction": {
    "_id": "64846df27f1a890123456789",
    "user": "645f1c0d9c1e012345678901",
    "targetType": "confession",
    "targetId": "6483f5dd6f7a890123456789",
    "emoji": "😂",
    "createdAt": "2026-05-13T14:05:00.000Z",
    "updatedAt": "2026-05-13T14:05:00.000Z"
  }
}
```

Response when removing the same reaction:
```json
{
  "success": true,
  "message": "Reaction removed"
}
```

### 4.2.5 Remove a comment from a confession

DELETE `/api/comments/:id`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "message": "Comment deleted"
}
```

### 4.2.6 Remove a confession reaction

DELETE `/api/reactions/:id`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "message": "Reaction removed"
}
```

### 4.3 Get trending confessions

GET `/api/confessions/trending`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "confessions": [
    {
      "_id": "6483f5dd6f7a890123456789",
      "author": null,
      "text": "I have a crush on someone in my class, but I'm too shy to say anything.",
      "isAnonymous": true,
      "tags": ["crush", "college"],
      "reactions": {},
      "reactionCount": 10,
      "commentsCount": 5,
      "status": "approved",
      "createdAt": "2026-05-13T13:00:00.000Z",
      "updatedAt": "2026-05-13T13:00:00.000Z"
    }
  ]
}
```

### 4.4 Get my confessions

GET `/api/confessions/me`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "confessions": [
    {
      "_id": "6483f5dd6f7a890123456789",
      "author": "645f1c0d9c1e012345678901",
      "text": "I have a crush on someone in my class, but I'm too shy to say anything.",
      "isAnonymous": true,
      "tags": ["crush", "college"],
      "reactions": {},
      "reactionCount": 0,
      "commentsCount": 0,
      "status": "pending",
      "createdAt": "2026-05-13T13:00:00.000Z",
      "updatedAt": "2026-05-13T13:00:00.000Z"
    }
  ]
}
```

### 4.5 Get confession by ID

GET `/api/confessions/:id`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "confession": {
    "_id": "6483f5dd6f7a890123456789",
    "author": null,
    "text": "I have a crush on someone in my class, but I'm too shy to say anything.",
    "isAnonymous": true,
    "tags": ["crush", "college"],
    "reactions": {},
    "reactionCount": 0,
    "commentsCount": 0,
    "status": "approved",
    "createdAt": "2026-05-13T13:00:00.000Z",
    "updatedAt": "2026-05-13T13:00:00.000Z"
  }
}
```

### 4.6 Update confession

PATCH `/api/confessions/:id`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "text": "Updated confession text",
  "tags": ["updated", "tags"],
  "isAnonymous": false
}
```

Response:
```json
{
  "success": true,
  "confession": {
    "_id": "6483f5dd6f7a890123456789",
    "author": "645f1c0d9c1e012345678901",
    "text": "Updated confession text",
    "isAnonymous": false,
    "tags": ["updated", "tags"],
    "reactions": {},
    "reactionCount": 0,
    "commentsCount": 0,
    "status": "pending",
    "createdAt": "2026-05-13T13:00:00.000Z",
    "updatedAt": "2026-05-13T14:00:00.000Z"
  }
}
```

### 4.7 Delete confession

DELETE `/api/confessions/:id`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "message": "Confession deleted"
}
```

### 4.8 Create a poll

POST `/api/polls`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "question": "What's your favorite ice cream flavor?",
  "options": ["Vanilla", "Chocolate", "Strawberry", "Mint Chocolate Chip"]
}
```

Response:
```json
{
  "success": true,
  "poll": {
    "_id": "6490a1bb2c3d456789012345",
    "creator": "645f1c0d9c1e012345678901",
    "question": "What's your favorite ice cream flavor?",
    "options": [
      { "text": "Vanilla", "votes": 0 },
      { "text": "Chocolate", "votes": 0 },
      { "text": "Strawberry", "votes": 0 },
      { "text": "Mint Chocolate Chip", "votes": 0 }
    ],
    "voters": [],
    "createdAt": "2026-05-14T10:00:00.000Z",
    "updatedAt": "2026-05-14T10:00:00.000Z"
  }
}
```

### 4.9 Get polls

GET `/api/polls`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "polls": [
    {
      "_id": "6490a1bb2c3d456789012345",
      "creator": "645f1c0d9c1e012345678901",
      "question": "What's your favorite ice cream flavor?",
      "options": [
        { "text": "Vanilla", "votes": 5 },
        { "text": "Chocolate", "votes": 3 },
        { "text": "Strawberry", "votes": 2 },
        { "text": "Mint Chocolate Chip", "votes": 1 }
      ],
      "voters": ["645f1c0d9c1e012345678901", "64701f5c8a1234567890abcd"],
      "createdAt": "2026-05-14T10:00:00.000Z",
      "updatedAt": "2026-05-14T10:00:00.000Z"
    }
  ]
}
```

### 4.10 Vote on a poll

POST `/api/polls/:pollId/vote`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "optionIndex": 1
}
```

Response:
```json
{
  "success": true,
  "poll": {
    "_id": "6490a1bb2c3d456789012345",
    "creator": "645f1c0d9c1e012345678901",
    "question": "What's your favorite ice cream flavor?",
    "options": [
      { "text": "Vanilla", "votes": 5 },
      { "text": "Chocolate", "votes": 4 },
      { "text": "Strawberry", "votes": 2 },
      { "text": "Mint Chocolate Chip", "votes": 1 }
    ],
    "voters": ["645f1c0d9c1e012345678901", "64701f5c8a1234567890abcd", "6481a2bb3c4d5e6789012345"],
    "createdAt": "2026-05-14T10:00:00.000Z",
    "updatedAt": "2026-05-14T11:00:00.000Z"
  }
}
```

### 4.11 Get poll results

GET `/api/polls/:pollId/results`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "success": true,
  "totalVotes": 12,
  "results": [
    {
      "option": "Vanilla",
      "votes": 5,
      "percentage": 42
    },
    {
      "option": "Chocolate",
      "votes": 4,
      "percentage": 33
    },
    {
      "option": "Strawberry",
      "votes": 2,
      "percentage": 17
    },
    {
      "option": "Mint Chocolate Chip",
      "votes": 1,
      "percentage": 8
    }
  ]
}
```

---

## 5. Match and Chat Preparation

### 5.1 List matches

GET `/api/matches`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "matches": [
    {
      "matchId": "6482b3cc4d5e678901234568",
      "otherUser": {
        "_id": "64701f5c8a1234567890abcd",
        "name": "Alex",
        "photos": [...],
        "lastActive": "2026-05-07T12:10:00.000Z"
      },
      "matchedAt": "2026-05-07T12:05:00.000Z",
      "status": "active"
    }
  ],
  "count": 1
}
```

### 5.2 Get match detail

GET `/api/matches/:matchId`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "matchId": "6482b3cc4d5e678901234568",
  "otherUser": {
    "_id": "64701f5c8a1234567890abcd",
    "name": "Alex"
  },
  "matchedAt": "2026-05-07T12:05:00.000Z",
  "compatibilityTest": null,
  "lastMessage": null,
  "playroomActive": false
}
```

### 5.3 Submit compatibility test

POST `/api/matches/:matchId/compatibility-test`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "answers": [
    { "questionId": "q1", "answer": "A" },
    { "questionId": "q2", "answer": "B" }
  ]
}
```

Response:
```json
{
  "compatibilityScore": 82.37,
  "completed": true,
  "message": "Compatibility test submitted"
}
```

Output values:
- `compatibilityScore`

---

## 6. Playroom Entry & Game Session

### 6.1 Get or create playroom for match

GET `/api/matches/:matchId/playroom`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "playroomId": "6483d4ee5f6a789012345678",
  "spiceLevel": 1,
  "unlockedFeatures": ["storyBuilding", "dareRoulette"],
  "isActive": false,
  "activeSession": null
}
```

If no playroom exists, one is created automatically.

Output IDs:
- `playroomId`

### 6.2 Activate playroom

POST `/api/matches/:matchId/playroom/activate`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "playroomId": "6483d4ee5f6a789012345678",
  "isActive": true,
  "message": "Playroom activated"
}
```

### 6.3 Start a game session

POST `/api/playroom/:playroomId/session`

Headers:
```
Authorization: Bearer <accessToken>
```

Request body must include one of the valid game types:
- `dareRoulette`
- `storyBuilding`
- `wyouldYouRather`

Request example:
```json
{
  "gameType": "dareRoulette"
}
```

Response:
```json
{
  "sessionId": "6484e5ff6a7b890123456789",
  "gameType": "dareRoulette",
  "gameSession": "6484e5ff6a7b89012345678a",
  "message": "dareRoulette game started"
}
```

Output IDs:
- `sessionId`
- `gameSession` (game-specific session document ID)

### 6.4 End a game session

PATCH `/api/playroom/:playroomId/session/:sessionId/end`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "sessionId": "6484e5ff6a7b890123456789",
  "status": "completed",
  "endedAt": "2026-05-07T12:30:00.000Z",
  "spiceLevelUpgraded": false,
  "message": "Game session ended"
}
```

### 6.5 Get playroom scores

GET `/api/playroom/:playroomId/scores`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "playroomId": "6483d4ee5f6a789012345678",
  "scores": [
    {
      "userId": "645f1c0d9c1e012345678901",
      "userName": "Jane Doe",
      "daresCompleted": 2,
      "truthsAnswered": 1,
      "challengesWon": 0,
      "storyEntries": 4,
      "wyrAnswers": 3
    }
  ]
}
```

---

## 7. Dare Roulette Game Flow

This flow assumes a `dareRoulette` session has already been started and created a `DareRouletteSession`.

### 7.1 Spin the wheel

POST `/api/dare/:drSessionId/spin`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "spinId": "6485f6aa7b8c901234567890",
  "landedCategory": "dare",
  "roundNumber": 1,
  "message": "Landed on dare"
}
```

Output IDs:
- `spinId`

### 7.2 Submit consent for spin

POST `/api/dare/spin/:spinId/consent`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "accepted": true
}
```

Response when the partner has not yet both consented:
```json
{
  "consent": "6485f6aa7b8c901234567891",
  "accepted": true,
  "allConsented": false,
  "message": "Consent recorded"
}
```

Response when both partners consent and a dare is generated:
```json
{
  "consent": "6485f6aa7b8c901234567891",
  "allConsented": true,
  "dareCard": {
    "dareCardId": "6485f6aa7b8c901234567892",
    "assignedTo": "64701f5c8a1234567890abcd",
    "dareText": "Send a flirty message to your partner",
    "difficulty": 3,
    "timeoutSecs": 300
  }
}
```

Output IDs:
- `dareCardId`

### 7.3 Complete the dare

POST `/api/dare/card/:dareCardId/complete`

Headers:
```
Authorization: Bearer <accessToken>
```

Request examples:
```json
{
  "proofType": "photo",
  "proofUrl": "https://example.com/proof.jpg",
  "skipped": false
}
```

If skipped:
```json
{
  "skipped": true
}
```

Response:
```json
{
  "completionId": "6486a7bb8c9d012345678901",
  "skipped": false,
  "message": "Dare completion submitted for rating"
}
```

Output IDs:
- `completionId`

### 7.4 Rate dare completion

PATCH `/api/dare/completion/:completionId/rate`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "rating": 4,
  "reactionEmoji": "🔥"
}
```

Response:
```json
{
  "completionId": "6486a7bb8c9d012345678901",
  "rating": 4,
  "reactionEmoji": "🔥",
  "message": "Dare rated successfully"
}
```

---

## 8. Story Building Game Flow

This flow assumes the `storyBuilding` session already exists and returned a `gameSession` ID.

### 8.1 Get story session state

GET `/api/story/:storySessionId`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "storySessionId": "6487b8cc9d0e123456789012",
  "vibe": "romantic",
  "maxSentences": 20,
  "currentPosition": 3,
  "currentTurnUserId": "64701f5c8a1234567890abcd",
  "stalledCount": 0,
  "status": "active",
  "entries": [
    {
      "entryId": "6487b8cc9d0e123456789013",
      "userId": "645f1c0d9c1e012345678901",
      "userName": "Jane Doe",
      "text": "Once upon a time...",
      "position": 1,
      "aiGenerated": false,
      "nudgeReason": null,
      "likedByPartner": false,
      "createdAt": "2026-05-07T12:20:00.000Z"
    }
  ]
}
```

### 8.2 Add a story entry

POST `/api/story/:storySessionId/entry`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "text": "She smiled as the moon rose over the city."
}
```

Response:
```json
{
  "entryId": "6487b8cc9d0e123456789014",
  "position": 4,
  "message": "Entry added"
}
```

If the entry completes the story:
```json
{
  "entryId": "...",
  "position": 20,
  "message": "Story completed!"
}
```

### 8.3 Like a story entry

POST `/api/story/:storySessionId/like/:entryId`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "entryId": "6487b8cc9d0e123456789013",
  "liked": true,
  "message": "Entry liked"
}
```

### 8.4 Export story card

POST `/api/story/:storySessionId/export`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "storyExportId": "6487c9dd0e1f234567890123",
  "fullText": "...full story text...",
  "cardImageUrl": "https://res.cloudinary.com/.../story-card.png",
  "message": "Story exported successfully"
}
```

---

## 9. Would You Rather Game Flow

This flow assumes a `wyouldYouRather` session exists and returned a `gameSession` ID.

### 9.1 Get WYR session

GET `/api/wyr/:wyrSessionId`

Headers:
```
Authorization: Bearer <accessToken>
```

Response:
```json
{
  "wyrSessionId": "6488d0ee0f1a234567890124",
  "totalQuestions": 10,
  "syncScore": 40,
  "syncBadge": "👌 Good Sync",
  "status": "active",
  "questions": [
    {
      "questionId": "6488d0ee0f1a234567890125",
      "optionA": "Go to a concert",
      "optionB": "Go hiking",
      "questionNumber": 1,
      "userAnswer": null
    }
  ]
}
```

### 9.2 Submit an answer

POST `/api/wyr/question/:questionId/answer`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "chosenOption": "A"
}
```

Response while waiting for partner:
```json
{
  "answerId": "6488d0ee0f1a234567890126",
  "chosenOption": "A",
  "isRevealed": false,
  "message": "Answer submitted. Waiting for partner."
}
```

Response after partner answers and both reveal:
```json
{
  "answerId": "6488d0ee0f1a234567890126",
  "chosenOption": "A",
  "isRevealed": true,
  "syncMatch": true,
  "syncScore": 50,
  "message": "You matched!"
}
```

### 9.3 React to revealed answer

PATCH `/api/wyr/answer/:answerId/react`

Headers:
```
Authorization: Bearer <accessToken>
```

Request:
```json
{
  "reactionEmoji": "❤️",
  "discussionNote": "I love that choice!"
}
```

Response:
```json
{
  "answerId": "6488d0ee0f1a234567890126",
  "reactionEmoji": "❤️",
  "discussionNote": "I love that choice!",
  "message": "Reaction added"
}
```

---

## 10. Recommended Flow Order

1. Register or login
2. Create profile
3. Optionally verify `GET /api/profile/me`
4. Browse discovery via `GET /api/feed`
5. Swipe on users with `POST /api/swipe`
6. Accept incoming swipes or wait for mutual match
7. View `GET /api/matches` and `GET /api/matches/:matchId`
8. Complete `POST /api/matches/:matchId/compatibility-test`
9. Open playroom with `GET /api/matches/:matchId/playroom`
10. Activate playroom with `POST /api/matches/:matchId/playroom/activate`
11. Start game session with `POST /api/playroom/:playroomId/session`
12. Use the game-specific endpoint sequence below depending on `gameType`

---

## 11. Important ID Flow

- `userId`: authenticated user identity
- `matchId`: created on mutual likes or accepted incoming swipe
- `playroomId`: created when match playroom is viewed or activated
- `sessionId`: playroom session record for a game
- `gameSession`: game-specific session object ID
- `drSessionId`: dare roulette session document ID
- `spinId`: result of a roulette spin
- `dareCardId`: assigned dare task
- `completionId`: submission of dare completion
- `storySessionId`: story-building game session
- `entryId`: sentence entry in story
- `wyrSessionId`: Would You Rather session
- `questionId`: WYR question identifier
- `answerId`: submitted answer identifier

---

## 12. Common Header

```
Authorization: Bearer <accessToken>
Content-Type: application/json
```

For file uploads such as profile photo upload, use `multipart/form-data` instead of JSON.

---

## 13. Notes

- `POST /api/playroom/:playroomId/session` currently accepts `gameType` exactly as `dareRoulette`, `storyBuilding`, or `wyouldYouRather`.
- Chat is handled by WebSocket events outside of these REST calls, but `GET /api/matches/:matchId/messages` can be used to fetch history.
- `GET /api/story/:storySessionId`, `GET /api/wyr/:wyrSessionId`, and `POST /api/dare/:drSessionId/spin` are the core game state retrieval endpoints for each game type.