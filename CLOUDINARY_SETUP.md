# Cloudinary Setup Guide for Dating App

## 🎯 Quick Start with Cloudinary

### Step 1: Create Cloudinary Account (Free)
1. Go to https://cloudinary.com
2. Sign up for free account
3. Verify your email
4. Go to Dashboard

### Step 2: Get Your Credentials
In your Cloudinary Dashboard:
1. Copy your **Cloud Name**
2. Copy your **API Key**
3. Generate/Copy your **API Secret** (from Settings → Security)

### Step 3: Add to .env File
```env
CLOUDINARY_CLOUD_NAME=your_cloud_name_here
CLOUDINARY_API_KEY=your_api_key_here
CLOUDINARY_API_SECRET=your_api_secret_here
```

### Step 4: Install Dependencies
```bash
npm install
```

### Step 5: Test File Upload
1. Register a user in Postman
2. Create a profile
3. Upload a photo using the `/api/profile/photos` endpoint
4. Check your Cloudinary Dashboard → Media Library to see uploaded image

---

## 📁 How It Works

### File Upload Flow
```
User uploads photo
    ↓
Multer captures file in memory
    ↓
uploadService checks if Cloudinary configured
    ↓
If YES → Upload to Cloudinary (fast, remote, automatic optimization)
If NO → Save to ./uploads/ folder (local, no credentials needed)
    ↓
Return URL to client
    ↓
Store URL + publicId in MongoDB Profile
```

### File Delete Flow
```
User deletes photo
    ↓
Get publicId from database
    ↓
If Cloudinary → Use publicId to delete from Cloudinary
If Local → Delete from ./uploads/ folder
    ↓
Remove from MongoDB
```

---

## ✨ Features

### Cloudinary Benefits
- ✅ **No Setup Needed for Dev** - Works with local storage by default
- ✅ **Free Tier** - 25 GB of bandwidth per month
- ✅ **Auto Optimization** - Images automatically scaled and compressed
- ✅ **CDN** - Images served from global CDN (faster loading)
- ✅ **Transformations** - Built-in image manipulation
- ✅ **Secure Upload** - Files never touch your server storage

### When Cloudinary Is Useful
- Production deployment
- Large user bases (storage concerns)
- Want automatic image optimization
- Global users (CDN speeds up image delivery)
- Don't want to manage server storage

### Local Storage (Default)
- No configuration needed
- Perfect for development
- Files stored in `./uploads/` folder
- Works offline
- Change to Cloudinary anytime by adding credentials

---

## 🧪 Testing Upload Endpoints

### Test 1: Upload Photos to Cloudinary
```bash
# Setup
1. Add CLOUDINARY_* to .env
2. npm install
3. npm run dev

# Register
POST /api/auth/register
Body: {
  "email": "test@example.com",
  "password": "password123"
}

# Copy accessToken from response

# Create Profile
POST /api/profile
Headers: Authorization: Bearer {{token}}
Body: {
  "name": "John Doe",
  "age": 25,
  "gender": "male",
  "genderPreference": "female",
  "datingType": "serious"
}

# Upload Photo
POST /api/profile/photos
Headers: Authorization: Bearer {{token}}
Body: form-data
  Key: "photos" (type: File)
  Value: [Select an image file]

# Expected Response
{
  "uploadedUrls": [
    {
      "url": "https://res.cloudinary.com/your-cloud-name/image/upload/...",
      "publicId": "dating_app/profiles/userId/...",
      "uploadedAt": "2024-04-06T..."
    }
  ],
  "totalPhotos": 1,
  "message": "Photos uploaded successfully"
}

# Verify in Cloudinary Dashboard
1. Go to https://cloudinary.com/console
2. Click Media Library
3. See dating_app folder with your photos
```

### Test 2: Without Cloudinary (Local Storage)
```bash
# Setup
1. DON'T add CLOUDINARY_* to .env
2. npm install
3. npm run dev

# Follow same upload steps above

# Expected Response (URL will be local)
{
  "uploadedUrls": [
    {
      "url": "/uploads/profiles/userId/1712414400000-photo.jpg",
      "publicId": null,
      "uploadedAt": "2024-04-06T..."
    }
  ],
  "totalPhotos": 1,
  "message": "Photos uploaded successfully"
}

# Verify Files
1. Check ./uploads/profiles/userId/ folder
2. See your uploaded image file
3. Access it at http://localhost:5000/uploads/profiles/userId/filename.jpg
```

### Test 3: Delete Photo
```bash
# Get photoId from previous upload response

DELETE /api/profile/photos/{{photoId}}
Headers: Authorization: Bearer {{token}}

# Expected Response
{
  "message": "Photo deleted successfully",
  "totalPhotos": 0
}

# Verify
- If Cloudinary: Image removed from Media Library
- If Local: Image file deleted from ./uploads/
```

---

## 🔄 Switching Between Cloudinary and Local

### To Add Cloudinary Later
```env
# Add to .env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Restart server
npm run dev
```

### To Go Back to Local
```env
# Remove or comment out
# CLOUDINARY_CLOUD_NAME=...
# CLOUDINARY_API_KEY=...
# CLOUDINARY_API_SECRET=...

# Restart server
npm run dev
```

---

## 📝 Cloudinary URLs in MongoDB

### URL Format
**Cloudinary:**
```
https://res.cloudinary.com/{cloud_name}/image/upload/{public_id}
```

**Local:**
```
/uploads/profiles/{userId}/{filename}
```

Both are stored in the database and work seamlessly!

---

## ⚠️ Common Issues

### Issue: "Cloudinary Not Connected"
```
⚠ Cloudinary Connection Warning: CLOUDINARY_CLOUD_NAME is required
```
**Fix:**
- Add `CLOUDINARY_CLOUD_NAME` to `.env`
- Restart server with `npm run dev`
- Or just use local storage (no fix needed)

### Issue: Image Upload Fails with Cloudinary
```
Error: Invalid cloud name
```
**Fix:**
- Go to https://cloudinary.com/console
- Copy exact **Cloud Name** from dashboard
- Paste in `.env` exactly as shown
- Make sure there are no extra spaces

### Issue: Photos Not Appearing
**If using Cloudinary:**
- Check if upload response has `publicId`
- Verify in Cloudinary Media Library
- Check network tab in browser DevTools

**If using Local:**
- Check if `/uploads/` folder exists
- Verify file appears in `./uploads/profiles/userId/`
- Access via `http://localhost:5000/uploads/...`

---

## 🚀 Production Checklist

### Before Deploying to Production
- [ ] Use Cloudinary (not local storage)
- [ ] Set all `CLOUDINARY_*` env variables
- [ ] Test photo upload in Postman
- [ ] Verify images appear in Cloudinary Dashboard
- [ ] Test photo deletion
- [ ] Test story export (generates card image)

### Environment Setup
```env
# Production .env
CLOUDINARY_CLOUD_NAME=your_production_cloud_name
CLOUDINARY_API_KEY=your_production_api_key
CLOUDINARY_API_SECRET=your_production_api_secret
MONGODB_URI=your_production_mongodb_uri
NODE_ENV=production
PORT=5000
```

---

## 📚 Useful Links

- **Cloudinary Sign Up:** https://cloudinary.com
- **Cloudinary Dashboard:** https://cloudinary.com/console
- **Cloudinary Docs:** https://cloudinary.com/documentation
- **Cloudinary Node SDK:** https://cloudinary.com/documentation/node_integration

---

## 🎉 You're All Set!

Your Dating App API now supports:
- ✅ Cloudinary uploads (with auto optimization)
- ✅ Local file storage (for development)
- ✅ Seamless switching between both
- ✅ Automatic photo deletion
- ✅ Story card image generation

**Start testing now with:** `npm run dev`
