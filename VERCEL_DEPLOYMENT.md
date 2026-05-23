# Vercel Deployment Guide - Startup-Hunter

## Prerequisites

1. **Vercel Account** - Sign up at [vercel.com](https://vercel.com)
2. **GitHub Account** - Already connected (carrerpath20-sys)
3. **Database** - MySQL database with connection string
4. **Environment Variables** - From Manus platform

## Deployment Steps

### Step 1: Connect GitHub to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Select "Import Git Repository"
4. Search for `startup-hunter` repository
5. Click "Import"

### Step 2: Configure Environment Variables

In the Vercel dashboard, add these environment variables:

**Required Variables:**
```
DATABASE_URL=mysql://user:password@host:port/database
JWT_SECRET=your-secret-key-here
VITE_APP_ID=your-manus-app-id
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://auth.manus.im
OWNER_OPEN_ID=your-owner-id
OWNER_NAME=Your Name
BUILT_IN_FORGE_API_URL=https://api.manus.im
BUILT_IN_FORGE_API_KEY=your-api-key
VITE_FRONTEND_FORGE_API_URL=https://api.manus.im
VITE_FRONTEND_FORGE_API_KEY=your-frontend-key
VITE_APP_TITLE=Startup-Hunter
```

### Step 3: Deploy

1. Click "Deploy"
2. Wait for build to complete (usually 2-5 minutes)
3. Once deployed, you'll get a URL like: `https://startup-hunter-xxx.vercel.app`

## Important Notes

### Database Connection
- Make sure your database allows connections from Vercel IP ranges
- Vercel IPs: https://vercel.com/docs/concepts/edge-network/regions

### Build Configuration
- Build command: `pnpm build`
- Output directory: `dist`
- Install command: `pnpm install`

### Node.js Version
- Vercel uses Node.js 18+ by default
- This project requires Node.js 18+

## Troubleshooting

### Build Fails
- Check build logs in Vercel dashboard
- Ensure all environment variables are set
- Verify database connection string is correct

### Database Connection Error
- Test connection string locally
- Check database firewall settings
- Ensure database user has proper permissions

### Environment Variables Not Working
- Redeploy after adding/changing variables
- Use `vercel env pull` to verify locally

## Custom Domain

1. Go to Project Settings > Domains
2. Add your custom domain
3. Update DNS records as instructed by Vercel
4. Wait for DNS propagation (usually 24-48 hours)

## Monitoring

- **Vercel Dashboard**: Monitor deployments and performance
- **Analytics**: Built-in analytics in Vercel dashboard
- **Logs**: Check function logs for errors

## Rollback

If something goes wrong:
1. Go to Deployments tab
2. Find previous working deployment
3. Click the three dots menu
4. Select "Promote to Production"

## Support

For issues:
- Check Vercel documentation: https://vercel.com/docs
- Contact Vercel support: https://vercel.com/support
- Check application logs in Vercel dashboard
