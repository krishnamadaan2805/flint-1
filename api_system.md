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
    "location": { "type": "Point", "coordinates": [77.5946, 12.9716] },
    "photos": ["https://example.com/photo1.jpg"],
    "collegeId": {
      "_id": "646a2b3c4d5e678901234567",
      "name": "Example College",
      "city": "City"
    },
    "interests": [...],
    "personality": {...},
    "year": "3rd",
    "depart": "Computer Science",
    "vibewords": [...],
    "aiAssessmentScore": 72
  },
  "aiAssessmentScore": 72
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

## 4. Match and Chat Preparation

### 4.1 List matches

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

### 4.2 Get match detail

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

### 4.3 Submit compatibility test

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

## 5. Playroom Entry & Game Session

### 5.1 Get or create playroom for match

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

### 5.2 Activate playroom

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

### 5.3 Start a game session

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

### 5.4 End a game session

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

### 5.5 Get playroom scores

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

## 6. Dare Roulette Game Flow

This flow assumes a `dareRoulette` session has already been started and created a `DareRouletteSession`.

### 6.1 Spin the wheel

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

### 6.2 Submit consent for spin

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

### 6.3 Complete the dare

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

### 6.4 Rate dare completion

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

## 7. Story Building Game Flow

This flow assumes the `storyBuilding` session already exists and returned a `gameSession` ID.

### 7.1 Get story session state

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

### 7.2 Add a story entry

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

### 7.3 Like a story entry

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

### 7.4 Export story card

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

## 8. Would You Rather Game Flow

This flow assumes a `wyouldYouRather` session exists and returned a `gameSession` ID.

### 8.1 Get WYR session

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

### 8.2 Submit an answer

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

### 8.3 React to revealed answer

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

## 9. Recommended Flow Order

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

## 10. Important ID Flow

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

## 11. Common Header

```
Authorization: Bearer <accessToken>
Content-Type: application/json
```

For file uploads such as profile photo upload, use `multipart/form-data` instead of JSON.

---

## 12. Notes

- `POST /api/playroom/:playroomId/session` currently accepts `gameType` exactly as `dareRoulette`, `storyBuilding`, or `wyouldYouRather`.
- Chat is handled by WebSocket events outside of these REST calls, but `GET /api/matches/:matchId/messages` can be used to fetch history.
- `GET /api/story/:storySessionId`, `GET /api/wyr/:wyrSessionId`, and `POST /api/dare/:drSessionId/spin` are the core game state retrieval endpoints for each game type.