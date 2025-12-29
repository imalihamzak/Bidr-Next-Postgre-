# Postman Collection Setup Guide

## Import the Collection

1. Open Postman
2. Click **Import** button (top left)
3. Select the file: `bidr-api.postman_collection.json`
4. Click **Import**

## Set Up Environment Variables

### Create Environment

1. Click **Environments** in the left sidebar
2. Click **+** to create a new environment
3. Name it: `bidr Production` or `bidr Development`

### Add Variables

**⚠️ IMPORTANT: You MUST set `supabase_url` and `supabase_anon_key` before testing Session APIs!**

Add these variables:

| Variable | Initial Value | Where to Find It |
|----------|---------------|------------------|
| `base_url` | `https://bidr.live` | Production URL |
| `supabase_url` | `https://your-project.supabase.co` | **Supabase Dashboard → Settings → API → Project URL** |
| `supabase_anon_key` | (leave empty) | **Supabase Dashboard → Settings → API → Project API keys → anon/public** |
| `access_token` | (leave empty) | From login/signup response |
| `refresh_token` | (leave empty) | From login/signup response |
| `reset_token` | (leave empty) | From password reset email |

**How to Find Your Supabase Credentials:**

1. Go to [Supabase Dashboard](https://app.supabase.com)
2. Select your project
3. Go to **Settings** → **API**
4. Copy:
   - **Project URL** → Use for `supabase_url` (format: `https://xxxxx.supabase.co`)
   - **anon/public key** → Use for `supabase_anon_key`

**For Development:**
- `base_url`: `http://localhost:3000`
- `supabase_url`: Same as production (your Supabase project URL)
- `supabase_anon_key`: Same as production (your Supabase anon key)

### Get Access Token

1. Sign in to your bidr account via the web app
2. Open browser DevTools (F12)
3. Go to **Application** tab → **Cookies**
4. Find the cookie named `sb-<project-ref>-auth-token`
5. Copy the access token value
6. Or use Supabase Auth SDK to get the token programmatically

### Use the Environment

1. Select your environment from the dropdown (top right)
2. Update `access_token` variable with your token
3. All requests will now use these variables

## Authentication

### Session APIs (Supabase Auth)

The app uses **Supabase Auth** for authentication. Session APIs are in the "Authentication > Session APIs" folder:

1. **Sign Up** - Create new account
2. **Sign In (Login)** - Login with email/password
3. **Forgot Password** - Request password reset email
4. **Reset Password** - Reset password with token from email
5. **Refresh Token** - Get new access token
6. **Get Current User** - Get authenticated user info
7. **Sign Out** - Logout

**Important:** After login/signup, save the `access_token` from the response to use with other API endpoints.

### Other APIs (Bearer Token)

All other endpoints use **Bearer Token** authentication. 

**To set your token:**
1. Login using "Sign In (Login)" endpoint
2. Copy `access_token` from response
3. Update the `access_token` variable in your environment
4. All other requests will automatically use this token

## Testing Endpoints

### Public Endpoints (No Auth Required)
- `GET /api/auctions` - List auctions
- `GET /api/auctions/:id` - Get single auction
- `GET /api/raffles` - List raffles
- `GET /api/raffles/:id` - Get single raffle

### Protected Endpoints (Auth Required)
All other endpoints require authentication. Make sure you:
1. Have a valid access token
2. Set the `access_token` variable in your environment
3. The collection will automatically add `Authorization: Bearer <token>` header

## Example Workflow

1. **Set Supabase Credentials (REQUIRED FIRST STEP)**
   - ⚠️ **You MUST do this first or Session APIs will fail!**
   - Go to Postman → Environments → Select your environment
   - Set `supabase_url` to your actual Supabase URL (e.g., `https://abcdefgh.supabase.co`)
   - Set `supabase_anon_key` to your actual Supabase anon key
   - Get these from Supabase Dashboard → Settings → API

2. **Sign Up or Sign In**
   - Use "Sign Up" or "Sign In (Login)" endpoint
   - Copy `access_token` from response
   - Set `access_token` in environment variables

3. **Test Protected Endpoints**
   - All other endpoints will automatically use the `access_token`
   - Test public endpoints (auctions, raffles) - no auth needed
   - Test protected endpoints (bids, profile, etc.) - auth required

4. **Refresh Token When Expired**
   - If token expires, use "Refresh Token" endpoint
   - Update `access_token` with new token

## Notes

- All monetary values are in **USD**
- Prices are in dollars (not cents), e.g., `35.00` for $35.00
- Replace `:id` placeholders with actual UUIDs
- Check response status codes (200 = success, 401 = unauthorized, etc.)

## Troubleshooting

**401 Unauthorized:**
- Check if your token is valid
- Token might have expired - get a new one
- Make sure token is set in environment variables

**404 Not Found:**
- Check if the endpoint URL is correct
- Verify the base_url is set correctly
- Make sure you're using the correct environment

**500 Internal Server Error:**
- Check server logs
- Verify request body format is correct
- Contact support if issue persists

---

**Need Help?** Contact: support@bidr.sg


