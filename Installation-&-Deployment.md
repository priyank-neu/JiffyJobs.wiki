## Running Locally (Development Mode)

### Backend Setup
1. Clone the repository:
   git clone https://github.com/<your-repo>](https://github.com/priyank-neu/JiffyJobs
2. Enter backend folder:
   cd backend
3. Install dependencies:
   npm install
4. Create .env file with DATABASE_URL and JWT keys.
5. Run Prisma migrations:
   npx prisma migrate dev
6. Start development server:
   npm run dev

### Frontend Setup
1. Enter frontend folder:
   cd frontend
2. Install dependencies:
   npm install
3. Create .env file with VITE_API_URL
4. Start app:
   npm run dev

## Production Deployment

### Backend
Deployed on Render  

### Frontend
Deployed on Vercel  
Live Website: https://jiffy-jobs.vercel.app/login

Both deployments are automated using GitHub Actions (CI/CD workflows).
