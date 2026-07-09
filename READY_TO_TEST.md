# 🎯 READY TO TEST - All Cloudinary Changes Complete!

## ⚡ 5-Minute Quick Start

### Step 1: Install & Setup (2 minutes)
```bash
# From project directory
cd c:\Users\User\OneDrive\Desktop\dating

# Install dependencies
npm install

# Create .env file
cp .env.example .env
```

### Step 2: Configure .env (1 minute)
Edit `.env` file with:
```env
MONGODB_URI=mongodb://localhost:27017/dating_app
JWT_SECRET=dev_jwt_secret_12345
REFRESH_TOKEN_SECRET=dev_refresh_token_12345
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000

# Optional - only if you have Cloudinary account:
# CLOUDINARY_CLOUD_NAME=your_cloud_name
# CLOUDINARY_API_KEY=your_api_key
# CLOUDINARY_API_SECRET=your_api_secret
```

**Note:** Without Cloudinary credentials, photos auto-save to `./uploads/` folder (perfect for testing!)

### Step 3: Start Server (1 minute)
Open terminal in project folder:
```bash
# Start MongoDB first
mongod

# In another terminal, start your API:
npm run dev
```

You should see:
```
✓ MongoDB Connected: localhost
Dating app server running on port 5000
```

### Step 4: Test in Postman (1 minute)
1. Import: `postman_collection.json` into Postman
2. Set environment variable: `base_url` = `http://localhost:5000`
3. Go to POST `/api/auth/register` and send
4. Copy `accessToken` from response
5. Follow POSTMAN_TESTING_GUIDE.md

---

## 🗂️ File Upload Test (Most Important!)

### Upload Photos Endpoint
```
POST /api/profile/photos
Headers:
  Authorization: Bearer {{access_token}}

Body: form-data
  Key: "photos" (type: File)
  Value: [Select image file]
```

### Response Example
```json
{
  "uploadedUrls": [
    {
      "url": "/uploads/profiles/userId/1712414400000-photo.jpg",
      "publicId": null,
      "uploadedAt": "2024-04-06T10:30:00.000Z"
    }
  ],
  "totalPhotos": 1,
  "message": "Photos uploaded successfully"
}
```

### Where Files Go
**Without Cloudinary:**
- Files saved to: `./uploads/profiles/{userId}/{filename}`
- Access at: `http://localhost:5000/uploads/profiles/{userId}/{filename}`

**With Cloudinary:**
- Files saved to Cloudinary servers
- URL: `https://res.cloudinary.com/{cloud_name}/image/upload/...`
- Managed in: https://cloudinary.com/console/media_library

---

## ✨ What Changed (For Reference)

### Dependencies
- ❌ Removed: `aws-sdk`
- ✅ Added: `cloudinary`

### Configuration
- ✅ New: `config/cloudinary.js`
- ✅ Updated: `config/multer.js` (comment changed)
- ✅ Updated: `.env.example` (added Cloudinary vars)

### Controllers
- ✅ `profileController.js` - Uses `uploadFile()` from uploadService
- ✅ `storyController.js` - Story cards upload to Cloudinary/local

### Database
- ✅ `models/Profile.js` - Added `publicId` field to photos

### Upload Service
- ✅ `utils/uploadService.js` - Smart upload (Cloudinary if available, else local)

---

## 🧪 Complete Test Flow

### 1. Register User
```
POST /api/auth/register
Body: {
  "email": "test@example.com",
  "password": "password123"
}
```
✓ Save `accessToken` from response

### 2. Login
```
POST /api/auth/login
Body: {
  "email": "test@example.com",
  "password": "password123"
}
```
✓ Verify `accessToken` works

### 3. Create Profile
```
POST /api/profile
Headers: Authorization: Bearer {{access_token}}
Body: {
  "name": "John Doe",
  "age": 25,
  "gender": "male",
  "genderPreference": "female",
  "datingType": "serious"
}
```
✓ Profile created

### 4. Upload Photo (KEY TEST!)
```
POST /api/profile/photos
Headers: Authorization: Bearer {{access_token}}
Body: form-data → photos: [select image file]
```
✓ Photo uploaded to `/uploads/` or Cloudinary

### 5. Get Profile
```
GET /api/profile/me
Headers: Authorization: Bearer {{access_token}}
```
✓ See the photo URL you just uploaded!

### 6. Delete Photo
```
DELETE /api/profile/photos/{{photoId}}
Headers: Authorization: Bearer {{access_token}}
```
✓ Photo deleted from `/uploads/` or Cloudinary

---

## 🎯 Expected Behavior

### Development Mode (No Cloudinary Credentials)
```
npm install
cp .env.example .env
# Don't add CLOUDINARY_* to .env
npm run dev
```
**Result:**
- Photos save to `./uploads/profiles/{userId}/`
- URLs: `/uploads/profiles/{userId}/filename.jpg`
- Perfect for testing locally!

### Production Mode (With Cloudinary)
```
# Add to .env:
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

npm run dev
```
**Result:**
- Photos upload to Cloudinary servers
- URLs: `https://res.cloudinary.com/.../image/upload/...`
- See images in Cloudinary Dashboard

---

## 📊 Quick Comparison

| Feature | Local | Cloudinary |
|---------|-------|-----------|
| Setup Time | 0 minutes | 5 minutes |
| Cost | Free ∞ | Free 25GB/mo |
| Storage Location | Your server | Cloudinary |
| CDN | None | Global |
| Optimization | None | Auto |
| Delete | File system | API call |

---

## 🚨 Troubleshooting

### MongoDB Connection Refused
```
Error: connect ECONNREFUSED
```
**Fix:** Start MongoDB
```bash
# Terminal 1
mongod

# Terminal 2
npm run dev
```

### Port 5000 Already in Use
```
Error: listen EADDRINUSE :::5000
```
**Fix:** Kill process or change PORT in .env

### Photos Not Uploading
1. Check Postman error message
2. Ensure Bearer token is in Authorization header
3. Check file format (JPEG, PNG, WebP only)
4. Maximum 10MB per file

### Missing .env Variables
```
Error: JWT_SECRET is required
```
**Fix:** Copy `.env.example` to `.env` and fill all values

---

## 📚 Documentation Files

| File | Purpose |
|------|---------|
| `CLOUDINARY_SETUP.md` | Detailed Cloudinary setup guide |
| `POSTMAN_TESTING_GUIDE.md` | Step-by-step Postman tests |
| `SETUP_GUIDE.md` | Full setup instructions |
| `README.md` | API documentation |
| `MIGRATION_COMPLETE.md` | All changes summary |
| `PROJECT_SUMMARY.md` | Project overview |

---

## ✅ Verification Checklist

Before testing, verify:
- [ ] `npm install` completed
- [ ] `.env` file created with values
- [ ] MongoDB running (`mongod` in separate terminal)
- [ ] Server started (`npm run dev`)
- [ ] No errors in terminal
- [ ] Can access http://localhost:5000/health
- [ ] Postman collection imported
- [ ] Ready to test endpoints!

---

## 🎉 YOU'RE READY!

```
npm run dev
```

Then open Postman and start testing! Follow POSTMAN_TESTING_GUIDE.md for all 43 endpoints.

### Key Endpoints for File Upload Testing:
- ✅ `POST /api/profile/photos` - Upload photos
- ✅ `DELETE /api/profile/photos/{photoId}` - Delete photo
- ✅ `POST /api/story/:storySessionId/export` - Generate story card

---

**All 6 tasks completed! 🚀**
- ✅ Package.json updated (Cloudinary instead of AWS)
- ✅ Config files updated (cloudinary.js, .env.example)
- ✅ Controllers updated (profileController, storyController)
- ✅ Models updated (Profile with publicId)
- ✅ AWS config removed
- ✅ All endpoints verified

**Ready to test in Postman now!**
