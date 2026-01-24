## **AUTHENTICATION FLOWS**

### **User Registration & Login**
- Send OTP (email or phone)
- Verify OTP → receive access & refresh tokens
- Auto-create user account if new
- Auto-create wallet for new users
- Refresh access token using refresh token
- Logout (client discards tokens)
- Get current user profile (roles, band/club/fan status)

---

## **BAND OWNER FLOWS**

### **Band Registration & Profile**
- Register as band owner → assign BAND_OWNER role → send welcome notification
- Get band profile
- Update band profile
- View dashboard (members, gigs, connections, inquiries, verification status)

### **Band Content Management**
- Upload gallery images (with title/description)
- View gallery items
- Delete gallery items
- Add videos (YouTube/other sources)
- View videos
- Delete videos

### **Band Member Management**
- Invite band members (email/phone) → generate invite token
- View all band members
- Track member invite status (PENDING/ACCEPTED)

### **Gig Management**
- Create gigs (title, description, venue, dates, pricing)
- View all band gigs
- Update gig details/status
- Delete gigs

### **Connection & Messaging**
- View connection requests (filter by status: PENDING/APPROVED/REJECTED)
- Approve connection request → deduct credits → create chat → send notification
- Reject connection request
- View all chats
- Get chat messages (auto-mark as read)
- Send messages in chats
- Track unread message counts

### **Verification**
- Request verification badge (if not already verified)
- Check verification status

---

## **CLUB OWNER FLOWS**

### **Club Registration & Profile**
- Register as club owner → assign CLUB_OWNER role → send welcome notification
- Get club profile
- Update club profile
- View dashboard (members, connections, inquiries)

### **Club Content Management**
- Upload gallery images
- View gallery items
- Delete gallery items
- Add videos
- View videos
- Delete videos

### **Club Member Management**
- Invite club members (email/phone)
- View all club members
- Track member invite status

### **Connection & Messaging**
- View connection requests (filter by status)
- Approve connection request → deduct credits → create chat → send notification
- Reject connection request
- View all chats
- Get chat messages (auto-mark as read)
- Send messages in chats
- Track unread message counts

---

## **FAN FLOWS**

### **Fan Registration & Profile**
- Register as fan → assign FAN role → send welcome notification
- Get fan profile
- Update fan profile (bio, favorite genres, location)

### **Discovery & Browsing**
- Browse bands (search, filter by genre/city)
- View band details
- View band gallery
- View band videos
- Browse clubs (search, filter by venue type/city)
- View club details
- View club gallery
- View club videos
- Browse gigs (filter by city/date range)
- View gig details (band info, venue, pricing)

### **Connection & Messaging**
- Send connection request to band (with optional message)
- Send connection request to club (with optional message)
- View all chats
- Get chat messages (auto-mark as read)
- Send messages in chats
- Track unread message counts

---

## **WALLET & NOTIFICATIONS FLOWS**

### **Wallet Management** (All Authenticated Users)
- View wallet balance & stats (total purchased, total spent)
- View transaction history (filter by type: PURCHASE/DEDUCTION/REFUND)
- Credits deducted when approving connection requests

### **Notification Management** (All Authenticated Users)
- View notifications (filter unread only)
- Get unread notification count
- Mark notification as read
- Mark all notifications as read
- Receive notifications for:
  - Welcome messages
  - Connection requests
  - Connection approvals
  - New messages

---

## **PUBLIC (UNAUTHENTICATED) FLOWS**

### **Public Browsing**
- Browse bands (search, filter by genre/city, verified only)
- View band details
- View band gallery
- View band videos
- Browse clubs (search, filter by venue type/city)
- View club details
- View club gallery
- View club videos
- Browse gigs (filter by city/date range)
- View gig details

### **Website Features**
- View testimonials (featured only option)
- View FAQs (filter by category)
- Submit contact form inquiry
- View active event promotions

---

## **ADMIN FLOWS**

### **Dashboard & Analytics**
- View admin dashboard (total users, bands, clubs, fans, gigs, inquiries, pending verifications)

### **User Management**
- List users (search, filter by role/blocked status)
- View user details
- Block/unblock users

### **Band Management**
- List bands (search, filter by verification status)
- View band details
- Approve/reject band verification requests
- Add admin notes to verification requests

### **Club Management**
- List clubs (search)
- View club details

### **Inquiry Management**
- List website inquiries (filter by read status)
- Mark inquiry as read

### **Verification Management**
- List verification requests (filter by status: PENDING/APPROVED/REJECTED/UNDER_REVIEW)
- Review verification requests with band details

### **Data Export**
- Export users as CSV
- Export bands as CSV
- Export clubs as CSV

---

## **CROSS-CUTTING FLOWS**

### **Credit System**
- Credits deducted when band/club owners approve connection requests
- Transaction history tracked for all credit operations
- Wallet auto-created for new users

### **Notification System**
- Automatic notifications for:
  - Welcome messages on registration
  - Connection requests received
  - Connection approvals
  - New messages in chats

### **Connection Request Flow**
1. Fan sends connection request to band/club
2. Band/club owner receives notification
3. Owner views pending requests
4. Owner approves (deducts credits) or rejects
5. If approved: chat created, both parties notified
6. Both parties can message in the chat

### **Multi-Role Support**
- Users can have multiple roles (BAND_OWNER, CLUB_OWNER, FAN)
- Profile endpoint shows all roles and associated entities