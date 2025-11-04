# Auto-Highlight External Downloader

External video downloader and processor service for Auto-Highlight. This service handles video downloading (yt-dlp), processing (FFmpeg), and storage (S3), bypassing Replit's limitations.

## Features

- Downloads YouTube videos using latest yt-dlp
- Processes video clips with FFmpeg (extract, resize, concatenate)
- Uploads processed videos to S3-compatible storage
- Sends webhook notifications back to Replit app
- Supports concurrent job processing with configurable limits

## Requirements

- Docker (for deployment)
- S3-compatible storage (Cloudflare R2, AWS S3, DigitalOcean Spaces)
- Replit Auto-Highlight app (webhook endpoint)

## Environment Variables

Create a `.env` file based on `.env.example`:

```bash
# Server Configuration
PORT=3000

# Replit Webhook Configuration
REPLIT_WEBHOOK_URL=https://your-app.replit.app/api/webhook
REPLIT_API_KEY=your_shared_api_key_here

# S3 Configuration
S3_ACCESS_KEY_ID=your_s3_access_key_id
S3_SECRET_ACCESS_KEY=your_s3_secret_access_key
S3_BUCKET_NAME=autohighlight-media
S3_REGION=auto
S3_ENDPOINT=https://your-account-id.r2.cloudflarestorage.com

# Optional
TEMP_DIR=/tmp/autohighlight
MAX_CONCURRENT_JOBS=1
```

## Deployment Options

### Option 1: Railway

1. Install Railway CLI:
   ```bash
   npm install -g @railway/cli
   ```

2. Login and create project:
   ```bash
   railway login
   railway init
   ```

3. Set environment variables:
   ```bash
   railway variables set REPLIT_WEBHOOK_URL=https://your-app.replit.app/api/webhook
   railway variables set REPLIT_API_KEY=your_shared_api_key
   railway variables set S3_ACCESS_KEY_ID=your_key
   railway variables set S3_SECRET_ACCESS_KEY=your_secret
   railway variables set S3_BUCKET_NAME=autohighlight-media
   railway variables set S3_REGION=auto
   railway variables set S3_ENDPOINT=https://your-endpoint.r2.cloudflarestorage.com
   ```

4. Deploy:
   ```bash
   railway up
   ```

5. Get your deployment URL:
   ```bash
   railway domain
   ```

6. Update Replit app environment variables:
   ```
   DOWNLOADER_API_URL=https://your-worker.railway.app/process
   DOWNLOADER_API_KEY=your_shared_api_key
   BASE_URL=https://your-app.replit.app
   ```

### Option 2: Fly.io

1. Install Fly CLI:
   ```bash
   curl -L https://fly.io/install.sh | sh
   ```

2. Login and create app:
   ```bash
   fly auth login
   fly launch --no-deploy
   ```

3. Set secrets:
   ```bash
   fly secrets set REPLIT_WEBHOOK_URL=https://your-app.replit.app/api/webhook
   fly secrets set REPLIT_API_KEY=your_shared_api_key
   fly secrets set S3_ACCESS_KEY_ID=your_key
   fly secrets set S3_SECRET_ACCESS_KEY=your_secret
   fly secrets set S3_BUCKET_NAME=autohighlight-media
   fly secrets set S3_REGION=auto
   fly secrets set S3_ENDPOINT=https://your-endpoint.r2.cloudflarestorage.com
   ```

4. Deploy:
   ```bash
   fly deploy
   ```

5. Get your app URL and update Replit environment variables

### Option 3: Google Cloud Run

1. Build and push Docker image:
   ```bash
   gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/autohighlight-downloader
   ```

2. Deploy to Cloud Run:
   ```bash
   gcloud run deploy autohighlight-downloader \
     --image gcr.io/YOUR_PROJECT_ID/autohighlight-downloader \
     --platform managed \
     --region us-central1 \
     --allow-unauthenticated \
     --set-env-vars REPLIT_WEBHOOK_URL=https://your-app.replit.app/api/webhook \
     --set-env-vars REPLIT_API_KEY=your_shared_api_key \
     --set-env-vars S3_ACCESS_KEY_ID=your_key \
     --set-env-vars S3_SECRET_ACCESS_KEY=your_secret \
     --set-env-vars S3_BUCKET_NAME=autohighlight-media \
     --set-env-vars S3_REGION=auto \
     --set-env-vars S3_ENDPOINT=https://your-endpoint.r2.cloudflarestorage.com
   ```

3. Get the Cloud Run URL and update Replit environment variables

### Option 4: Render

1. Connect your GitHub repository to Render
2. Create a new Web Service
3. Set environment variables in Render dashboard
4. Deploy automatically on push

## API Endpoints

### POST /process

Process a video job. **Requires authentication.**

**Headers:**
```
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

**Request Body:**
```json
{
  "jobId": "123",
  "videoId": "dQw4w9WgXcQ",
  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "clips": [
    { "start": 10.5, "end": 20.5, "score": 0.95 },
    { "start": 45.0, "end": 55.0, "score": 0.87 }
  ],
  "outputFormat": {
    "width": 1080,
    "height": 1920,
    "maxDuration": 60
  }
}
```

**Response:**
```json
{
  "status": "accepted",
  "jobId": "123",
  "message": "Job accepted and processing started"
}
```

**Webhook Callback:**
After processing completes, sends POST to `REPLIT_WEBHOOK_URL` with:
```json
{
  "jobId": "123",
  "status": "completed",
  "clipUrl": "https://s3-endpoint/bucket/highlights/123/output.mp4",
  "duration": 30.5,
  "fileSize": 5242880
}
```

### GET /health

Health check endpoint.

**Response:**
```json
{
  "status": "healthy",
  "activeJobs": 0,
  "maxConcurrentJobs": 1
}
```

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create `.env` file with required variables

3. Run development server:
   ```bash
   npm run dev
   ```

4. Test the endpoint:
   ```bash
   curl -X POST http://localhost:3000/process \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer your_api_key_here" \
     -d '{"jobId":"test","videoId":"dQw4w9WgXcQ","videoUrl":"https://www.youtube.com/watch?v=dQw4w9WgXcQ","clips":[{"start":10,"end":20,"score":0.9}],"outputFormat":{"width":1080,"height":1920,"maxDuration":60}}'
   ```

## Cost Estimates

- **Railway**: $5-10/month (500 hours free tier)
- **Fly.io**: $5-10/month (generous free tier)
- **Google Cloud Run**: $0-5/month (pay per use)
- **Render**: $7/month (starter plan)
- **Cloudflare R2**: $0-3/month (10GB storage free)

**Total**: $5-13/month for external processing

## Troubleshooting

### yt-dlp download fails
- Check video URL is accessible
- Verify yt-dlp is latest version: `yt-dlp --version`
- Update: `yt-dlp -U`

### FFmpeg processing fails
- Check clip timestamps are valid
- Verify video has both audio and video streams
- Check temp directory has sufficient space

### S3 upload fails
- Verify S3 credentials are correct
- Check S3 endpoint URL format
- Ensure bucket exists and has write permissions

### Webhook not received
- Verify `REPLIT_WEBHOOK_URL` is correct
- Check `REPLIT_API_KEY` matches between services
- Review Replit app logs for webhook errors

## License

MIT
