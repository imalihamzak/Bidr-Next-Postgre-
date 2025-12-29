# bidr API Documentation

**Base URL:** `https://bidr.live` (or your production URL)

**Version:** 1.0

---

## Authentication

All protected endpoints require authentication. The API supports two authentication methods:

### 1. Bearer Token (Recommended for Mobile)
Include the Supabase access token in the Authorization header:
```
Authorization: Bearer <supabase_access_token>
```

### 2. Cookies (Web only)
For web applications, authentication is handled via cookies automatically.

**Getting the Access Token:**
- After user signs in via Supabase Auth, you'll receive an access token
- Store this token and include it in all API requests
- Token expires after a set period - refresh using Supabase's refresh token mechanism

---

## API Endpoints

### Authentication & User

#### Get Current User Profile
```
GET /api/user/profile
```
**Auth:** Required  
**Response:**
```json
{
  "id": "user-uuid",
  "email": "user@example.com",
  "name": "User Name",
  "user_role": "bidder" | "seller",
  "created_at": "2024-01-01T00:00:00Z"
}
```

---

### Auctions

#### List Auctions
```
GET /api/auctions
```
**Auth:** Optional (public auctions visible to all)  
**Query Parameters:**
- `status` - Filter by status: `active`, `ended`, `completed`, `all` (default: `active`)
- `seller_id` - Filter by seller ID
- `limit` - Number of results (default: 50)
- `offset` - Pagination offset

**Response:**
```json
{
  "auctions": [
    {
      "id": "auction-uuid",
      "title": "Auction Title",
      "description": "Description",
      "starting_price": 10.00,
      "current_price": 35.00,
      "seller_id": "seller-uuid",
      "end_time": "2024-12-31T23:59:59Z",
      "status": "active",
      "primary_image": "https://...",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "count": 10
}
```

#### Get Single Auction
```
GET /api/auctions/{id}
```
**Auth:** Optional  
**Response:** Single auction object (same structure as above)

#### Create Auction
```
POST /api/auctions
```
**Auth:** Required (Seller only)  
**Request Body:**
```json
{
  "title": "Auction Title",
  "description": "Description",
  "starting_price": 10.00,
  "reserve_price": 20.00,
  "end_time": "2024-12-31T23:59:59Z",
  "category": "Electronics",
  "images": ["https://image1.jpg", "https://image2.jpg"]
}
```
**Response:**
```json
{
  "success": true,
  "auction": { /* auction object */ }
}
```

#### Complete Auction
```
POST /api/auctions/{id}/complete
```
**Auth:** Required (Seller only)  
**Response:**
```json
{
  "success": true,
  "message": "Auction completed successfully"
}
```

---

### Bids

#### List Bids
```
GET /api/bids
```
**Auth:** Required  
**Query Parameters:**
- `auction_id` - Filter by auction ID
- `user_id` - Filter by user ID (bidder)
- `status` - Filter by bid status

**Response:**
```json
{
  "bids": [
    {
      "id": "bid-uuid",
      "auction_id": "auction-uuid",
      "bidder_id": "user-uuid",
      "amount": 35.00,
      "status": "active" | "winning" | "outbid",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

#### Place Bid
```
POST /api/bids
```
**Auth:** Required (Bidder only)  
**Request Body:**
```json
{
  "auction_id": "auction-uuid",
  "amount": 40.00,
  "payment_method": "card" | "bidcoin"
}
```
**Response:**
```json
{
  "success": true,
  "bid": { /* bid object */ },
  "paymentIntent": { /* Stripe payment intent (if card) */ }
}
```

---

### Raffles

#### List Raffles
```
GET /api/raffles
```
**Auth:** Optional  
**Query Parameters:**
- `status` - Filter by status: `active`, `ended`, `completed` (default: `active`)

**Response:**
```json
{
  "raffles": [
    {
      "id": "raffle-uuid",
      "title": "Raffle Title",
      "description": "Description",
      "ticket_price": 5.00,
      "max_entries": 100,
      "tickets_sold": 50,
      "end_time": "2024-12-31T23:59:59Z",
      "status": "active",
      "primary_image_url": "https://..."
    }
  ]
}
```

#### Get Single Raffle
```
GET /api/raffles/{id}
```
**Auth:** Optional  
**Response:** Single raffle object

#### Purchase Raffle Tickets
```
POST /api/raffles/{id}/purchase
```
**Auth:** Required  
**Request Body:**
```json
{
  "quantity": 5,
  "useBidcoins": false
}
```
**Response:**
```json
{
  "success": true,
  "purchaseId": "purchase-uuid",
  "entriesAdded": 5,
  "paymentIntent": { /* Stripe payment intent (if card) */ }
}
```

#### Get Raffle Entries
```
GET /api/raffles/{id}/entries
```
**Auth:** Required  
**Response:**
```json
{
  "entries": [
    {
      "id": "entry-uuid",
      "raffle_id": "raffle-uuid",
      "buyer_id": "user-uuid",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "userEntryCount": 5
}
```

---

### BidCoins

#### Get BidCoin Balance
```
GET /api/bidcoins/me
```
**Auth:** Required  
**Response:**
```json
{
  "balance": 500.00,
  "transactions": [
    {
      "id": "transaction-uuid",
      "type": "earn" | "spend",
      "amount": 10.00,
      "description": "Transaction description",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

#### Get BidCoin History
```
GET /api/bidcoins/history
```
**Auth:** Required  
**Query Parameters:**
- `limit` - Number of results
- `offset` - Pagination offset

**Response:** Array of transactions

#### Earn BidCoins
```
POST /api/bidcoins/earn
```
**Auth:** Required  
**Request Body:**
```json
{
  "amount": 10.00,
  "reason": "signup_bonus" | "referral" | "purchase"
}
```

#### Spend BidCoins
```
POST /api/bidcoins/spend
```
**Auth:** Required  
**Request Body:**
```json
{
  "amount": 5.00,
  "reason": "bid" | "raffle_ticket"
}
```

---

### Payments

#### Get Payment Methods
```
GET /api/payment-methods
```
**Auth:** Required  
**Response:**
```json
{
  "paymentMethods": [
    {
      "id": "pm_xxx",
      "type": "card",
      "card": {
        "brand": "visa",
        "last4": "4242",
        "exp_month": 12,
        "exp_year": 2025
      }
    }
  ]
}
```

#### Add Payment Method
```
POST /api/payment-methods
```
**Auth:** Required  
**Request Body:**
```json
{
  "paymentMethodId": "pm_xxx"
}
```

#### Get Payment History
```
GET /api/payments/history
```
**Auth:** Required  
**Response:** Array of payment transactions

#### Process Payment
```
POST /api/payments/process
```
**Auth:** Required  
**Request Body:**
```json
{
  "paymentIntentId": "pi_xxx"
}
```

#### Confirm Payment
```
POST /api/payments/confirm
```
**Auth:** Required  
**Request Body:**
```json
{
  "paymentIntentId": "pi_xxx"
}
```

#### Refund Payment
```
POST /api/payments/refund
```
**Auth:** Required  
**Request Body:**
```json
{
  "paymentIntentId": "pi_xxx",
  "amount": 10.00
}
```

#### Verify Payment
```
GET /api/payments/verify?paymentIntentId=pi_xxx
```
**Auth:** Required  
**Response:** Payment details including platform fees

---

### Seller Endpoints

#### Get Seller Analytics
```
GET /api/seller/analytics
```
**Auth:** Required (Seller only)  
**Response:**
```json
{
  "totalRevenue": 1000.00,
  "totalAuctions": 10,
  "activeAuctions": 3,
  "completedAuctions": 7,
  "totalBids": 50
}
```

#### Get Seller Payouts
```
GET /api/seller/payouts
```
**Auth:** Required (Seller only)  
**Response:**
```json
{
  "summary": {
    "total_completed": 1000.00,
    "allocated_total": 800.00,
    "available": 200.00,
    "stripe_account_id": "acct_xxx"
  },
  "payouts": [
    {
      "id": "payout-uuid",
      "status": "paid" | "processing" | "requested",
      "amount_total": 200.00,
      "currency": "usd",
      "requested_at": "2024-01-01T00:00:00Z",
      "paid_at": "2024-01-02T00:00:00Z"
    }
  ]
}
```

#### Request Payout
```
POST /api/seller/payouts
```
**Auth:** Required (Seller only)  
**Response:**
```json
{
  "success": true,
  "payout": { /* payout object */ }
}
```

#### Connect Stripe Account
```
POST /api/stripe-connect
```
**Auth:** Required (Seller only)  
**Response:**
```json
{
  "success": true,
  "onboardingUrl": "https://connect.stripe.com/...",
  "accountId": "acct_xxx"
}
```

#### Get Stripe Connect Status
```
GET /api/stripe-connect
```
**Auth:** Required (Seller only)  
**Response:**
```json
{
  "isConnected": true,
  "isComplete": true,
  "accountId": "acct_xxx",
  "account": {
    "charges_enabled": true,
    "payouts_enabled": true,
    "details_submitted": true
  }
}
```

---

### Referrals

#### Get Referral Info
```
GET /api/referrals/me
```
**Auth:** Required  
**Response:**
```json
{
  "referral_code": "ABC123",
  "total_referrals": 5,
  "total_earned": 50.00
}
```

#### Get Referral History
```
GET /api/referrals/history
```
**Auth:** Required  
**Response:** Array of referral transactions

#### Claim Referral Bonus
```
POST /api/referrals/claim
```
**Auth:** Required  
**Request Body:**
```json
{
  "referral_code": "ABC123"
}
```

---

### Profile

#### Upload Profile Picture
```
POST /api/profile/upload-picture
```
**Auth:** Required  
**Request:** Multipart form data with `image` file  
**Response:**
```json
{
  "success": true,
  "imageUrl": "https://..."
}
```

---

### Subscriptions

#### Get User Subscription
```
GET /api/user/subscription
```
**Auth:** Required  
**Response:**
```json
{
  "plan": "free" | "premium",
  "status": "active" | "cancelled",
  "expires_at": "2024-12-31T23:59:59Z"
}
```

---

## Error Responses

All endpoints return errors in this format:

```json
{
  "error": "Error message here"
}
```

**Common HTTP Status Codes:**
- `200` - Success
- `400` - Bad Request (invalid parameters)
- `401` - Unauthorized (missing or invalid token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `500` - Internal Server Error

---

## Currency

All monetary values are in **USD** (US Dollars). Prices are stored as decimals (e.g., `35.00` for $35.00), not cents.

---

## Rate Limiting

API rate limits may apply. If you exceed limits, you'll receive a `429 Too Many Requests` response.

---

## Webhooks

### Stripe Webhooks
```
POST /api/webhooks/stripe
```
**Note:** This endpoint is for Stripe to send webhook events. Do not call this directly from your mobile app.

---

## Testing

For testing, you can use:
- **Base URL:** `https://bidr.live` (production) or `http://localhost:3000` (development)
- **Test Mode:** Use Stripe test keys for payment testing

---

## Support

For API support, contact: support@bidr.sg

---

## Notes for Mobile Developers

1. **Authentication:** Use Supabase Auth SDK to get access tokens
2. **Token Refresh:** Implement token refresh logic - tokens expire after a set period
3. **Error Handling:** Always check response status codes and handle errors gracefully
4. **Image URLs:** All image URLs are absolute URLs - use them directly in your image components
5. **Pagination:** Use `limit` and `offset` parameters for paginated endpoints
6. **Real-time Updates:** Consider using Supabase Realtime subscriptions for live auction updates
7. **Payment Flow:** For card payments, you'll receive a Stripe PaymentIntent - use Stripe SDK to confirm payments

---

## Example Request (cURL)

```bash
# Get auctions
curl -X GET "https://bidr.live/api/auctions?status=active&limit=10" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

# Place a bid
curl -X POST "https://bidr.live/api/bids" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "auction_id": "auction-uuid",
    "amount": 40.00,
    "payment_method": "card"
  }'
```

---

**Last Updated:** January 2024




