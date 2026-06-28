# Auth App Backend

## Setup Instructions

### 1. Install Dependencies
```bash
cd auth-app-backend
npm install
```

### 2. Configure Environment Variables
Create a `.env` file and add:
```
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key_min_32_characters
```

### 3. Get MongoDB Connection String
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account
3. Create a new cluster
4. Click "Connect" -> "Connect your application"
5. Copy the connection string
6. Replace `<password>` with your database password

### 4. Run Locally
```bash
npm run dev
```

## Deploy to Vercel

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Login to Vercel
```bash
vercel login
```

### Step 3: Deploy
```bash
vercel
```

### Step 4: Add Environment Variables on Vercel
1. Go to your project on Vercel dashboard
2. Settings -> Environment Variables
3. Add:
   - `MONGODB_URI`
   - `JWT_SECRET`
   - `PORT`

### Step 5: Redeploy
```bash
vercel --prod
```

## API Endpoints

### Register/Signup
- **POST** `/api/auth/signup`
- Body:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "phone": "1234567890"
}
```

### Login
- **POST** `/api/auth/login`
- Body:
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```
