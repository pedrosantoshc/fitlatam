# Product Requirements Document (PRD)
## LATAM Fitness App - "FitLatam" (Working Title)

**Version:** 1.0  
**Date:** November 16, 2024  
**Author:** Product Team  
**Status:** Draft for Development

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Business Context & Need](#business-context--need)
3. [Product Vision & Goals](#product-vision--goals)
4. [Target Users](#target-users)
5. [Feature Requirements](#feature-requirements)
6. [Technical Requirements](#technical-requirements)
7. [Development Phases](#development-phases)
8. [Success Metrics](#success-metrics)
9. [Risks & Mitigations](#risks--mitigations)

---

## Executive Summary

### Problem Statement
Current fitness apps in LATAM fall into three categories:
1. **Trainer-focused apps** (MPFit) - Lock users out of workout creation without a trainer
2. **Simple trackers** (Strong, Hevy) - English-only, no social features, not LATAM-aware
3. **Social fitness apps** (Gymrats) - Lack structured workout tracking and trainer features

None integrate the practical tools LATAM users and trainers need: WhatsApp communication, PIX payments, async workout logging, and culturally relevant challenge templates.

### Solution
A two-sided platform (Client App + Coach Platform) that combines:
- **Hevy/Strong**: Workout builder & tracking
- **Gymrats**: Social challenges with viral user-created public challenges
- **FitnessAI**: AI-assisted workout planning
- **LATAM Practicality**: WhatsApp integration, PIX invoicing, Portuguese/Spanish/English

### Market Opportunity
- **Brazil fitness market**: 9.6M gym members, 34,509 fitness facilities
- **LATAM fitness app users**: Expected to reach 53.7M by 2025
- **Competitor weakness**: No major player owns "workout tracking + challenges + LATAM-first"

### Success Metrics (12 Months)
- 1M+ users (primarily Brazil)
- 10K+ trainers on platform
- 100K+ user-created challenges
- $2M ARR (coaches + premium users)

---

## Business Context & Need

### Current Market Landscape

#### LATAM-Born Competitors
1. **Gympass** (Brazil) - $2.2B valuation
   - Focus: Multi-gym membership platform (B2B)
   - Weakness: Not personal workout tracking
   
2. **InstaFit** (Mexico) - 1M+ downloads
   - Focus: Audio workout content library
   - Weakness: No custom workout creation

3. **MPFit** (Various)
   - Focus: Trainer-client platform
   - Weakness: Users locked out without trainer

#### Global Apps with LATAM Presence
1. **Strong** - 5M users globally
   - Strength: Simple workout logger
   - Weakness: No AI, no challenges, English-only
   
2. **Hevy** - Growing user base
   - Strength: Beautiful UI, great workout builder
   - Weakness: No challenges, English-only, no LATAM features
   
3. **FitnessAI** - $1.2M ARR
   - Strength: AI workout generation
   - Weakness: Strength-only, no social, English-only

### Market Gap
**No app offers:**
- Workout tracking + creation for everyone (not just trainers)
- Social challenges integrated with structured workouts
- LATAM-practical features (WhatsApp, PIX, Portuguese/Spanish)
- User-created public challenges for viral growth
- Trainer business tools (invoicing, client management)

### Business Objectives

#### Primary Objectives
1. **User Acquisition**: Reach 1M users in Brazil within 12 months
2. **Trainer Adoption**: Onboard 10K trainers (10% conversion from free users)
3. **Engagement**: 60% MAU (Monthly Active Users) from total users
4. **Revenue**: $2M ARR from coaches ($29.99/mo) + premium users ($9.99/mo)

#### Secondary Objectives
1. Build largest LATAM workout challenge community
2. Establish brand as "Hevy for LATAM"
3. Create network effects through viral challenges
4. Expand to Mexico, Argentina, Colombia by Month 18

---

## Product Vision & Goals

### Vision Statement
"Empower every person in LATAM to achieve their fitness goals through intelligent workout tracking, social accountability, and accessible professional coaching."

### Product Goals

#### For Solo Users (70% of market)
- Create and log workouts easily (live or async)
- Join challenges for motivation and accountability
- Track progress with beautiful analytics
- Optional AI assistance for workout planning

#### For Coached Users (20% of market)
- Receive professional workout programs from trainers
- Approve/reject workouts with feedback
- Share progress with coach via familiar tools (WhatsApp)
- Participate in trainer-led challenges

#### For Trainers/Coaches (10% of market)
- Manage unlimited clients efficiently
- Build and assign workout programs at scale
- Track client progress and adherence
- Invoice and manage payments (PIX)
- Communicate via WhatsApp (familiar workflow)
- Create challenges for client retention

### Product Principles

1. **Simplicity Over Features**: Remove complexity, keep what matters
2. **LATAM-First**: Design for local behaviors (WhatsApp, PIX, events)
3. **Accessibility**: Everyone can create workouts, not just trainers
4. **Accountability**: Challenges and approval systems drive commitment
5. **Beautiful Design**: Strava-level aesthetics, not dated fitness UI
6. **Practical Tools**: Match local workflows (WhatsApp > in-app chat)

---

## Target Users

### Primary Personas

#### 1. Solo User - "Marina" (Age 28, São Paulo)
**Demographics:**
- Marketing professional
- Earns R$5,000/month
- Works out 3-4x/week
- Uses WhatsApp daily, Instagram frequently

**Goals:**
- Get fit for Carnaval/summer
- Track workout progress
- Stay motivated with friends
- Don't want to pay for personal trainer

**Pain Points:**
- Existing apps are in English
- Hard to stay consistent alone
- No good way to compete with friends
- Can't log past workouts (forgot to log)

**How We Help:**
- Portuguese interface
- User-created challenges with friends
- Async workout logging
- Beautiful progress tracking

#### 2. Coached User - "Carlos" (Age 35, Rio de Janeiro)
**Demographics:**
- Accountant
- Earns R$8,000/month
- Has personal trainer (R$300/month)
- Serious about fitness goals

**Goals:**
- Follow trainer's program properly
- Track progress for accountability
- Communicate easily with trainer
- See results over time

**Pain Points:**
- MPFit is clunky, can't create own workouts
- Can't give feedback on workouts easily
- Hard to share progress with trainer
- Payment tracking is messy

**How We Help:**
- Approve/reject workouts with feedback
- WhatsApp integration with trainer
- Clear progress tracking
- Payment invoicing system

#### 3. Personal Trainer - "Ana" (Age 32, Belo Horizonte)
**Demographics:**
- Full-time personal trainer
- 15 active clients
- Charges R$250-400/month per client
- Revenue: R$4,500/month

**Goals:**
- Manage more clients efficiently
- Create programs faster
- Track client adherence
- Get paid on time
- Reduce admin work

**Pain Points:**
- MPFit doesn't have invoicing
- Clients forget to log workouts
- Hard to track who paid
- Communication scattered (WhatsApp, SMS, calls)
- Can't scale beyond 20 clients

**How We Help:**
- Fast workout builder with templates
- Client adherence tracking
- Invoicing with PIX integration
- WhatsApp integration (centralized)
- Can manage 50+ clients efficiently

#### 4. Challenge Creator - "Lucas" (Age 24, Florianópolis)
**Demographics:**
- Fitness influencer (50K Instagram followers)
- Earns via sponsorships
- Creates fitness content
- Highly engaged community

**Goals:**
- Engage followers with challenges
- Grow audience
- Monetize community
- Create viral content

**Pain Points:**
- No good platform for fitness challenges
- Can't track participants easily
- Hard to create urgency
- Limited engagement tools

**How We Help:**
- Create public challenges easily
- Viral sharing (WhatsApp, Instagram)
- LATAM event templates (Carnaval)
- Leaderboards and engagement
- Potential to become trainer on platform

---

## Feature Requirements

### Feature Organization
- **MVP** (Months 1-3): Core functionality to launch
- **Phase 2** (Months 4-6): Social & viral growth features
- **Backlog** (Months 7+): Advanced features & scale

---

## MVP FEATURES (Months 1-3)

### 1. User Authentication & Profiles

#### User Registration
- Email/password signup
- Google OAuth
- Apple Sign-In
- Email verification
- Password reset

#### User Profile
- Basic info (name, email, phone)
- WhatsApp number (required)
- Profile photo upload
- Bio/description
- Fitness goals (dropdown)
- Experience level (beginner, intermediate, advanced)
- Available equipment (multi-select)
- Injuries/limitations (free text)
- Language preference (Portuguese, Spanish, English)
- Unit preferences (kg/lbs, cm/in)
- Dark mode toggle

### 2. Exercise Library

#### Core Library
- 100 exercises (curated starter set)
- Exercise categories:
  - Strength (upper body, lower body, core)
  - Cardio
  - Flexibility
  - Functional
- Exercise details:
  - Name
  - Description/instructions
  - Primary muscle
  - Secondary muscles
  - Equipment needed
  - Movement type
  - Difficulty level
  - Video demonstration (YouTube links initially)
  - Animated GIF/images

#### Search & Filter
- Search by exercise name
- Filter by equipment
- Filter by muscle group
- Filter by difficulty
- Recent exercises
- Favorite exercises

#### Custom Exercises
- Unlimited custom exercise creation
- Upload video (MP4, max 50MB)
- Or add YouTube link
- Add photos (3 max)
- Step-by-step instructions
- Select muscles targeted
- Select equipment
- Add to personal library

### 3. Workout Logging (Client App)

#### Live Workout Logging
- Start workout session
- Add exercises from library or custom
- Log each set:
  - Weight (kg or lbs)
  - Reps completed
  - RPE (1-10 scale)
  - Set type (Normal, Warm-up, Drop, Failure)
  - Notes per set
- Rest timer with notifications
- Replace exercise mid-workout
- Reorder exercises (drag-and-drop)
- Save workout
- Duration auto-calculated

#### Async Workout Logging ⭐
- "Log Past Workout" button
- Calendar date picker
- Time picker
- Same workout builder as live
- Clearly marked as "Logged Retrospectively"
- Cannot log future workouts

#### Workout Templates (User-Created)
- Save workout as template
- Name template
- Add template description
- Organize templates in folders
- Duplicate template
- Edit template
- Delete template
- Quick-start from template

### 4. Progress Tracking (Client App)

#### Personal Records
- PR tracking per exercise
- Best set (highest weight × reps)
- Best volume set (weight × reps)
- 1RM estimation
- PR notifications on new record
- PR history

#### Workout History
- Calendar view (workouts marked)
- List view (sortable by date)
- Filter by exercise
- Filter by date range
- Search workouts
- Workout details view
- Edit past workouts
- Delete workouts

#### Body Metrics
- Weight tracking
  - Manual entry
  - Graph visualization
  - Goal weight
  - Progress toward goal
- Body measurements
  - Waist, chest, arms, thighs, etc.
  - Manual entry
  - History graph
- Progress photos
  - Front, side, back views
  - Date stamps
  - Before/after comparisons
  - Private by default (only coach sees)

#### Analytics Dashboard
- Total workouts logged
- Total volume lifted
- Total sets completed
- Workout frequency (per week)
- Consistency streak (consecutive days)
- Most trained muscles
- Favorite exercises
- Average workout duration

### 5. Workout Builder (Client App)

#### Create Workout
- Workout name
- Workout description/notes
- Add exercises (search library)
- Configure per exercise:
  - Sets (quantity)
  - Reps (number or range)
  - Weight target
  - RPE target
  - Rest timer (seconds)
  - Exercise notes
- Supersets (pair 2+ exercises)
- Reorder exercises
- Duplicate exercises
- Remove exercises
- Save as template
- Save and start workout

### 6. Coach Connection (Client App)

#### Receiving Assigned Workouts
- View assigned program
- See program description
- See scheduled workouts
- View upcoming workout details
- Access exercise videos/instructions

#### Workout Approval System ⭐
- New workout notification
- Review workout details
- **Approve** button:
  - Workout moved to "Ready to Start"
  - Can start immediately
- **Reject** button:
  - Select rejection reason:
    * "Too difficult"
    * "Too easy"
    * "Don't have this equipment"
    * "Injury/pain in [body part]"
    * "Other" (free text)
  - Feedback saved
  - Opens WhatsApp with pre-filled message:
    * "Hi [Coach Name], I reviewed the workout '[Workout Name]' and I have concerns: [Rejection Reason]. Can we adjust it?"
- View approval status (pending, approved, rejected)
- Cannot modify assigned workouts

#### WhatsApp Communication ⭐
- "Contact Coach" button on profile
- Opens WhatsApp with coach's number
- Pre-filled message templates:
  * "Question about today's workout"
  * "Need exercise substitution"
  * "Report pain/injury"
  * "General question"
- No in-app chat

#### Progress Sharing with Coach
- Upload progress photos (coach receives notification)
- Log body measurements (coach can view)
- Upload bioimpedance data:
  * Photo of InBody scan
  * OR manual entry of key metrics
- Respond to coach's data requests (notification-based)

### 7. Client Management (Coach App)

#### Dashboard
- Total clients (active/inactive)
- Active clients (worked out in last 7 days)
- Weekly active clients chart
- Recent client activities feed
- Pending workout approvals (count)
- Outstanding invoices (total R$)
- Quick actions:
  * Add client
  * Create workout
  * Create invoice
  * View program library

#### Client List
- All clients view
- Sort by:
  * Name
  * Last active
  * Adherence %
  * Program assigned
- Filter by:
  * Active/inactive
  * Program
  * Tags
- Search by name
- Client status indicators

#### Client Profile (Detailed)
- **Basic Info**:
  * Name, email, phone
  * WhatsApp number (clickable link) ⭐
  * Profile photo
  * Join date
  * Tags/labels (custom)
- **WhatsApp Quick Action**:
  * "Contact via WhatsApp" button
  * Opens WhatsApp Web/App
  * Pre-filled greeting
- **Current Program**:
  * Program name
  * Week X of Y
  * Next scheduled workout
  * Approval status
- **Activity Feed**:
  * Last 7 days (default)
  * Filter: 30 days, 90 days, all time
  * Workout completed
  * Workout rejected (shows feedback)
  * Photo uploaded
  * Measurement updated
- **Statistics**:
  * Total workouts logged
  * Adherence % (completed vs assigned)
  * Average RPE
  * Total volume lifted
  * Consistency streak
- **Body Metrics**:
  * Weight graph (history)
  * Body measurements table
  * Bioimpedance data (if provided)
- **Progress Photos**:
  * Timeline view
  * Before/after comparison
  * Date stamps
- **Exercise Performance**:
  * Search any exercise
  * View progression graph
  * PRs achieved
- **Invoices**:
  * All invoices (paid/unpaid)
  * Total owed
  * Payment history
- **Private Notes**:
  * Coach-only notes
  * Free text area

#### Client Onboarding
- "Add Client" button
- Send invite email
- OR share invite link (WhatsApp)
- Client receives:
  * Welcome message
  * App download links
  * Signup instructions
- Onboarding questionnaire (client fills):
  * Goals
  * Experience level
  * Available equipment
  * Injuries/limitations
  * Preferred workout days
  * WhatsApp number ⭐

### 8. Workout Builder (Coach App)

#### Individual Workout Creation
- Workout name (e.g., "Upper A")
- Workout description/notes
- Enable RPE toggle
- Add exercises:
  * Search library (400+ exercises)
  * Filter by equipment
  * Filter by muscle
  * Add custom exercises
- Configure per exercise:
  * Sets (quantity)
  * Reps or rep range (e.g., 8-12)
  * Weight target (optional)
  * RPE target (optional)
  * Rest timer (seconds)
  * Set types (Normal, Warm-up, Failure, Drop)
  * Exercise notes (cues for client)
- Supersets:
  * Pair 2+ exercises
  * Rest after superset
- Circuits:
  * 3+ exercises in sequence
- Reorder exercises (drag-and-drop)
- Duplicate exercises
- Remove exercises
- **Workout Summary**:
  * Total sets
  * Muscle distribution chart
  * Estimated duration
- Save to program library
- Assign to client(s)

#### Exercise Library (Coach)
- Access full library (400+ exercises)
- Create unlimited custom exercises
- Custom exercise details:
  * Name
  * Instructions
  * Primary/secondary muscles
  * Equipment
  * Video (upload MP4 or YouTube link)
  * Photos
- Custom exercises saved to personal library
- Share with team (if on team plan)

### 9. Program Builder (Coach App)

#### Create Training Program
- Program name (e.g., "12-Week Strength")
- Program description
- Duration (weeks)
- Add workouts to program:
  * Create new workout
  * Import from library
  * Duplicate existing workout
- Schedule workouts:
  * Specific days (Mon, Wed, Fri)
  * OR flexible (3x per week)
- Deload weeks (optional)
- Progression notes
- Save to program library

#### Program Library
- All saved programs
- Organize in folders:
  * By goal (strength, hypertrophy, fat loss)
  * By experience level
  * By equipment
  * By client
- Search programs
- Filter programs
- Duplicate programs
- Edit programs
- Delete programs
- Pre-made templates (starter pack):
  * Beginner Full Body (3x/week)
  * Upper/Lower Split (4x/week)
  * Push/Pull/Legs (6x/week)
  * Strength Focus (4x/week)

#### Assign Program to Client
- Select program from library
- Select client(s)
- Set start date
- Customize per client (optional):
  * Modify exercises
  * Adjust volume
  * Change schedule
  * Edit notes
- Assign button
- Client receives notification
- Program appears in client app (pending approval)

### 10. Progress Tracking (Coach App)

#### Client Activity Monitoring
- View all completed workouts
- Workout approval tracking:
  * Pending approvals
  * Approved workouts
  * Rejected workouts (with feedback)
- Adherence tracking:
  * Workouts completed vs assigned
  * % adherence
  * Consistency streak
  * Missed workouts (highlights)
- RPE tracking:
  * Average RPE per workout
  * RPE trends (graph)
  * Identify overtraining (RPE consistently >8)
  * Identify undertraining (RPE consistently <5)

#### Progress Data Requests ⭐
- **Request Progress Photo**:
  * Click "Request Photo" button
  * Optional: Add note (e.g., "Please take front view")
  * Client receives in-app notification
  * Track status: Pending / Completed
- **Request Body Measurements**:
  * Select measurements (weight, waist, arms, etc.)
  * Optional: Add note
  * Client receives notification
  * Track status
- **Request Bioimpedance Data**:
  * Client uploads InBody scan photo
  * OR manually enters data
  * Client receives notification
  * Track status
- View all requested data:
  * Requests sent
  * Completion rate
  * Pending requests

#### View Progress Data
- Progress photos timeline
- Measurements history (graphs)
- Bioimpedance data history
- Weight progression graph
- Before/after photo comparisons

### 11. Invoicing & Payments (Coach App) ⭐

#### Pricing Setup
- Navigate to Settings → Pricing
- Set pricing model:
  * Hourly rate (R$ per session)
  * Monthly rate (R$ per month)
  * Package rate (e.g., 10 sessions for R$ 800)
  * Custom rate (per client)
- Payment methods:
  * PIX (primary)
  * Bank transfer
  * Cash
  * Card (offline)
- Add payment details:
  * PIX key (CPF, email, phone, random key)
  * Bank account number (optional)
  * Payment instructions (free text)

#### Create Invoice
- Click "Create Invoice"
- Select client
- Select service:
  * Monthly plan
  * Hourly sessions
  * Package
  * Custom
- Enter amount (R$)
- Set due date
- Add description/notes
- Optional: Attach CPF/CNPJ for tax
- Save as draft OR Send immediately
- Client receives notification

#### Invoice Templates
- Save frequently used invoices as templates
- Quick-create from template
- Edit template amounts before sending

#### Recurring Invoices
- Set up auto-recurring (monthly)
- Select client(s)
- Set amount
- Set day of month (e.g., 1st of each month)
- Auto-generate and send
- Can pause/stop recurring

#### Invoice Management
- View all invoices:
  * List view (sortable)
  * Filter by status:
    - Draft
    - Sent
    - Paid
    - Overdue
    - Cancelled
  * Filter by client
  * Filter by date range
- Invoice actions:
  * Edit (if draft)
  * Send (if draft)
  * Mark as paid (manually)
  * Cancel
  * Duplicate
  * Download PDF

#### Payment Confirmation
- When client pays:
  * Coach marks invoice as "Paid"
  * Add payment date
  * Add payment method used
  * Optional: Upload payment receipt
- Client can also mark as paid (coach must confirm)

#### Payment Reminders
- Auto-send reminder 3 days before due date
- Auto-send reminder on due date
- Auto-send overdue reminder (1 day after)
- Coach can manually send reminder

#### Financial Reports
- Revenue dashboard:
  * Total revenue this month
  * Outstanding payments (R$)
  * Overdue invoices (R$)
  * Payment trends (graph)
- Export reports:
  * CSV export
  * Filter by date range
  * Filter by client
  * Filter by status
- Reports:
  * Monthly revenue report
  * Client payment history
  * Outstanding invoices report

### 12. Invoicing (Client App) ⭐

#### View Invoices
- "Invoices" tab in app
- List of invoices from coach:
  * Invoice number
  * Amount (R$)
  * Due date
  * Status (Unpaid, Paid, Overdue)
  * Service description

#### Invoice Details
- Tap invoice to view:
  * Amount due (R$)
  * Due date
  * Service description
  * Coach name
  * Invoice date
  * Payment status

#### Payment Instructions
- **PIX Payment**:
  * Coach's PIX key displayed
  * "Copy PIX Key" button (one-tap)
  * Shows as: "PIX Key: [email@example.com] (Copied!)"
  * Optional: Coach's QR code (if provided)
- **Bank Transfer**:
  * Bank name
  * Account number
  * Routing number
  * "Copy Account Number" button
- **Other Methods**:
  * Coach's instructions (free text)

#### Mark Invoice as Paid
- "I Paid This Invoice" button
- Optional: Upload payment receipt (photo)
- Select payment method used
- Add payment date
- Submit
- Notification sent to coach
- Status changes to "Pending Confirmation"
- Coach confirms → Status: "Paid"

#### Payment History
- "Payment History" tab
- All past invoices
- Total spent (all time)
- Filter by year/month

### 13. WhatsApp Integration ⭐

#### Client App
- "Contact Coach" button on coach profile
- Opens WhatsApp (Web or App)
- Pre-filled with coach's number
- Pre-filled message templates (selectable):
  * "Hi [Coach Name], I have a question about today's workout..."
  * "Hi [Coach Name], I need an exercise substitution..."
  * "Hi [Coach Name], I'm experiencing pain in [body part]..."
  * "Hi [Coach Name], I'd like to discuss my program..."

#### Coach App
- WhatsApp icon on each client card
- Click → Opens WhatsApp
- Pre-filled with client's number
- Pre-filled message templates (selectable):
  * "Hi [Client Name], checking in on your progress..."
  * "Hi [Client Name], great job on today's workout!"
  * "Hi [Client Name], let's adjust your program..."
  * "Hi [Client Name], reminder about your workout today!"

#### Bulk Messaging (Coach)
- Select multiple clients
- "Send WhatsApp Message" button
- Opens WhatsApp Web for each (sequential)
- Use case: Group announcements, reminders

**Note**: No WhatsApp API. Just deep links to WhatsApp app with pre-filled messages.

### 14. Notifications (Push & In-App)

#### Client Notifications
- New workout assigned (push + in-app)
- Workout approval pending (in-app badge)
- Coach requested progress photo (push + in-app)
- Coach requested measurements (push + in-app)
- New invoice from coach (push + in-app)
- Invoice due tomorrow (push)
- Invoice overdue (push)
- New PR achieved (in-app)
- Consistency streak (in-app): "7 days in a row!"

#### Coach Notifications
- Client rejected workout (push + in-app, shows feedback)
- Client completed workout (in-app)
- Client posted progress photo (in-app)
- Client updated measurements (in-app)
- Invoice marked as paid by client (push + in-app, needs confirmation)
- Client hasn't worked out in 7 days (in-app)

### 15. Mobile Coach App

#### Features (iOS & Android)
- Log client workouts during 1-on-1 sessions
- Add/remove exercises on the go
- Track weights, reps, duration
- Rest timer access
- Replace exercises
- Mark sets (warm-up, drop, failure)
- WhatsApp quick link per client
- View client activity feed
- Quick program edits
- Request progress data (photo, measurements)
- View workout approval status
- Create/send invoices
- Receive notifications

### 16. Settings & Account

#### User Settings (Client)
- Edit profile information
- Change password
- Email preferences
- Push notification preferences
- Language (Portuguese, Spanish, English)
- Units (kg/lbs, cm/in)
- Dark mode
- Privacy settings:
  * Profile visibility (public/private)
  * Progress photo visibility (coach only/public)
- Delete account
- Data export (CSV)

#### Coach Settings
- Edit business profile:
  * Business name
  * Logo
  * Bio
  * Certifications
  * WhatsApp business number ⭐
  * Website/social links
  * Tax ID (CPF/CNPJ)
- Payment details (PIX key)
- Pricing setup
- Notification preferences
- Team management (if applicable)
- Subscription management
- Delete account

---

## PHASE 2 FEATURES (Months 4-6) - Social & Viral Growth

### 1. Challenges ⭐⭐⭐ (PRIMARY VIRAL FEATURE)

#### Challenge Types
1. Friend Challenges (invite-only)
2. Trainer-Led Challenges (coach creates for clients)
3. **User-Created Public Challenges** ⭐ (anyone can create & share)

#### Create Challenge (User/Coach)
- Click "Create Challenge"
- Challenge details:
  * Challenge name (e.g., "21 Days to Carnaval")
  * Description
  * Challenge photo/banner (upload)
  * Duration (days/weeks)
  * Start date
  * End date (auto-calculated or custom)
  * Scoring system (select):
    - Workouts completed
    - Total volume lifted
    - Consistency streaks (consecutive days)
    - Custom points per workout
    - Combination
  * Privacy:
    - Private (invite-only)
    - Public (anyone can join via link/discovery)
- Create button
- Share challenge

#### LATAM Event Templates ⭐
- Pre-made challenge templates:
  * "X Days to Carnaval" (auto-calculates days until Carnaval)
  * "X Days to Reveillon" (New Year's Eve)
  * "Summer Body Challenge"
  * "Beach Season Prep"
  * "New Year, New You"
  * Custom
- One-tap to create from template
- Auto-fills details, just edit and share

#### Share Challenge
- Shareable link (WhatsApp, Instagram, Twitter)
  * Example: fitlatam.app/challenge/21-dias-carnaval-2025
- QR code generation
- "Copy Link" button
- Direct share buttons:
  * Share to WhatsApp
  * Share to Instagram Story
  * Share to Facebook
  * Copy link
- Embed code (for websites/blogs)

#### Public Challenge Discovery
- "Discover Challenges" tab in app
- Browse trending challenges:
  * Most participants
  * Starting soon
  * Recently created
- Search by name/keyword
- Filter by:
  * Duration (1 week, 2 weeks, 1 month, etc.)
  * Type (workouts, volume, streaks)
  * Start date
  * Privacy (public only)
- "Challenges Near Me" (same city, based on location)
- Featured challenges (editor picks)

#### Join Challenge
- Tap "Join Challenge" button
- Confirm participation
- Added to leaderboard
- Receive challenge notifications

#### Challenge Participation

**During Challenge:**
- Log workouts normally
- Workouts auto-count toward challenge
- Post workout photos (optional):
  * "Proof of work"
  * Shows in challenge feed
- View leaderboard:
  * Your rank
  * Top 10
  * Friends only
  * All participants
- View participants' workout photos
- React to photos (kudos/likes)
- Leave comments on photos

**Challenge Feed:**
- Activity feed of challenge participants
- Shows:
  * Workout completed ("[Name] completed [Workout]")
  * Workout photo posted
  * Kudos received
  * Milestones ("First workout!", "10 workouts!")
- Sort by recent/popular

**Challenge Chat:**
- Group chat for challenge participants
- Post messages
- Reply to messages
- React to messages (emoji)
- Pin important messages (challenge creator only)
- No media sharing (keeps it light)

**Leaderboard:**
- View rankings:
  * Daily leaderboard (resets daily)
  * Weekly leaderboard
  * Monthly leaderboard
  * All-time leaderboard (for challenge duration)
- Scoring based on challenge rules
- Your position highlighted
- Top 3 highlighted (gold, silver, bronze)
- View other user's profile (if public)

**Challenge Notifications:**
- New participant joined
- You've been overtaken in rankings
- You moved up in rankings
- Challenge milestone reached (e.g., "10 workouts completed!")
- Challenge ending soon (24 hours)
- Challenge ended (final results)
- Someone liked your workout photo
- New comment on your photo

#### Challenge Management (Creator)
- View all participants (list)
- Participant statistics:
  * Total workouts logged
  * Average workouts per person
  * Most active participant
  * Engagement rate
- Pin messages in chat (important announcements)
- Remove participant (if needed, with reason)
- Edit challenge details (before start)
- Cancel challenge (before start)
- Delete challenge (if creator)
- Duplicate challenge (create new with same settings)

#### Challenge Completion
- Challenge ends automatically on end date
- Final leaderboard locked
- Winners announced:
  * 1st place
  * 2nd place
  * 3rd place
- Badges awarded:
  * Winner badge
  * Participation badge
  * Consistency badge (no missed days)
  * Most Improved badge
- Share results:
  * Screenshot of final leaderboard
  * Personal stats summary
  * Share to social media

### 2. Team Features (For Gyms/Multi-Coach)

#### Create Team
- Click "Create Team"
- Team name
- Upload team logo
- Team description
- Invite coaches (email)

#### Team Roles
- **Owner** (creator):
  * Full access
  * Add/remove coaches
  * Manage all clients
  * Access all programs
  * Billing admin
- **Admin**:
  * Add/remove member coaches
  * View all clients
  * Edit all programs
  * No billing access
- **Member**:
  * View own clients only
  * Access shared program library
  * Create/edit own programs

#### Team Management
- View team members
- Assign clients to coaches
- Reassign clients (between coaches)
- Remove coaches from team
- Promote/demote roles

#### Shared Program Library
- All coaches contribute programs
- All coaches can access
- Use each other's programs
- Copy and customize
- Collaborate on program building

### 3. Advanced Analytics

#### Client App Analytics
- Weekly summary report:
  * Total workouts
  * Total volume
  * Most trained muscles
  * Consistency
  * Average RPE
- Monthly summary report
- Volume trends (graph by muscle group)
- Workout frequency trends
- RPE trends (fatigue monitoring)
- Personal records timeline

#### Coach App Analytics
- Client adherence dashboard:
  * Overall adherence %
  * Individual client adherence
  * Trends (improving/declining)
- Client progression dashboard:
  * Volume progression per client
  * Strength gains per client
  * Body composition changes
- Program effectiveness:
  * Which programs have best adherence
  * Average RPE by program
- Client retention metrics

---

## BACKLOG FEATURES (Months 7+)

### 1. AI Features

#### AI Workout Assistant (Chat) ⭐
- Chat interface in app
- Ask questions:
  * "I have 30 minutes and dumbbells, what should I do?"
  * "What can I do instead of squats if my knee hurts?"
  * "How do I improve my bench press?"
- AI provides:
  * Workout suggestions
  * Exercise substitutions
  * Form tips
  * Programming advice
- Based on:
  * User's equipment
  * User's experience level
  * User's injury history
  * Exercise science database (RAG)

#### Exercise Substitution Intelligence
- Click "Substitute Exercise" during workout
- AI suggests alternatives based on:
  * Same muscle groups
  * Available equipment
  * Injury considerations
  * Similar movement patterns
- Show 3-5 options with rationale

#### AI Workout Generator (Premium Feature)
- "Generate Workout" button
- Input parameters:
  * Goal (strength, hypertrophy, endurance)
  * Duration (30, 45, 60 minutes)
  * Equipment available
  * Experience level
  * Body part focus (optional)
- AI generates complete workout:
  * Exercise selection
  * Sets, reps, rest periods
  * Progression scheme
- Based on:
  * User's training history
  * Progressive overload principles
  * Body composition data (if available)
- Save as template
- Start workout immediately

#### AI Nutrition Planner (Premium Feature)
- "Generate Meal Plan" button
- Input parameters:
  * Goal (muscle gain, fat loss, maintenance)
  * Dietary preferences (omnivore, vegetarian, vegan)
  * Allergies/restrictions
  * Meals per day
  * Budget level
- AI generates:
  * Daily macro targets (protein, carbs, fat)
  * Meal suggestions
  * Shopping list
- Based on:
  * Body composition
  * Activity level
  * Nutrition science database

### 2. Health App Integration ⭐

#### Apple Health Integration
- Connect to Apple Health
- Import data:
  * Daily steps
  * Heart rate (during workouts)
  * Sleep duration
  * Active calories
  * Resting heart rate
- Export data:
  * Workouts logged
  * Calories burned (estimated)
  * Weight changes
- Auto-attribute calories to workouts:
  * "Today's workout burned ~350 calories (based on heart rate)"

#### Google Fit Integration
- Connect to Google Fit
- Same import/export as Apple Health
- Compatible with Android devices

### 3. Advanced Challenge Features

#### Trainer-Led Challenges with Prizes
- Trainer creates challenge
- Set entry fee (R$)
- Prize pool (winner takes all or split)
- Payment via PIX
- Automatic payout to winners

#### Team Challenges
- Create teams within challenge
- Team scoring (combined total)
- Team leaderboard
- Team chat

#### Recurring Challenges
- "Monthly Strength Challenge"
- Auto-generates each month
- Consistent rules
- Persistent community

### 4. Social Features

#### Follow System
- Follow other users
- View followers/following
- Activity feed from followed users (optional)

#### Workout Sharing
- Share individual workouts publicly
- Others can "use this workout"
- Like/comment on workouts

### 5. Advanced Trainer Features

#### Workout Templates Library
- Pre-made workout templates
- Organized by:
  * Goal
  * Experience level
  * Equipment
  * Duration
- Coach can browse and use
- Save to personal library

#### Automated Programming
- Set progression rules
- Auto-increase weight when RPE <7
- Auto-deload when RPE >9
- Progressive overload automation

#### Client Progress Reports
- Auto-generate monthly report
- Shows:
  * Workouts completed
  * Adherence %
  * Volume progression
  * Body composition changes
  * Photos comparison
- Export as PDF
- Email to client

### 6. Monetization Features

#### In-App Purchases
- Premium workout templates ($2.99)
- Premium challenge entry ($4.99)
- Specialized programs ($19.99)

#### Marketplace
- Trainers sell programs
- Revenue split (70/30)
- Browse/purchase programs
- Reviews and ratings

### 7. Advanced Customization

#### Custom Branding (Coach)
- Upload custom logo
- Set brand colors
- Custom welcome message
- Branded client app experience
- White-label option (enterprise)

#### Workout Builder Enhancements
- Video recording in-app (form checks)
- Draw on photos (highlight form issues)
- Voice notes per exercise
- Workout complexity score
- Estimated calorie burn

### 8. Integration Enhancements

#### Wearable Integration
- Polar heart rate monitors
- Garmin devices
- Fitbit devices
- Samsung Galaxy Watch

#### Calendar Integration
- Sync with Google Calendar
- Sync with Apple Calendar
- Show scheduled workouts
- Workout reminders

### 9. Community Features

#### Forums/Groups
- Topic-based groups
- Q&A sections
- Success stories
- Moderated by admins

#### Live Events
- Virtual group workouts
- Trainer-led live sessions
- Event calendar

---

## Technical Requirements

### Tech Stack

#### Mobile Apps (Client & Coach)

**Framework**: React Native with Expo
- **Why**: 
  * Single codebase for iOS + Android
  * Fast development with AI tools (Cursor/Claude Code)
  * Excellent documentation
  * Great community support
  * Expo simplifies: camera, video, permissions, health data
  * Hot reload for rapid iteration

**Language**: TypeScript
- Type safety
- Better developer experience
- Fewer runtime errors

**UI Library**: React Native Paper
- Material Design components
- Theming support
- Accessibility built-in
- Works great with Expo

**State Management**: Zustand
- Simple, minimal boilerplate
- Works well with AI-generated code
- Easier than Redux

**Navigation**: React Navigation
- Standard for React Native
- Deep linking support
- Nested navigators

**Forms**: React Hook Form
- Performant
- Easy validation
- TypeScript support

**Charts**: Victory Native
- Beautiful charts
- Responsive
- Touch interactions

**Image Handling**:
- Expo Image Picker (camera, gallery)
- Expo Image Manipulator (resize, compress)
- React Native Fast Image (caching)

**Video**:
- Expo AV (video player)
- Expo Camera (video recording)
- Video compression before upload

**Offline Support**:
- AsyncStorage (simple key-value)
- WatermelonDB (if complex offline needs)

#### Backend

**Platform**: Supabase
- **Why**:
  * PostgreSQL database (relational, robust)
  * Built-in authentication (email, OAuth)
  * File storage (videos, photos)
  * Real-time subscriptions (for challenges)
  * Row-level security (RLS)
  * Edge functions (serverless)
  * RESTful API auto-generated
  * Excellent docs
  * Generous free tier

**Authentication**: Supabase Auth
- Email/password
- Google OAuth
- Apple Sign-In
- Magic links
- Session management

**Database**: PostgreSQL (via Supabase)
- Relational database (better for structured data than NoSQL)
- JSONB for flexible fields (scoring rules, etc.)
- Full-text search
- Triggers and functions

**File Storage**: Supabase Storage
- S3-compatible
- CDN integration
- Image transformations
- Access control via RLS

**Real-time**: Supabase Realtime
- For challenge leaderboards
- Live workout updates (coach watching client)
- Notifications

**Edge Functions**: Supabase Functions (Deno)
- For complex business logic
- Payment webhook handling
- Email sending
- Scheduled jobs (recurring invoices)

**Alternative Consideration**: Firebase
- Pros: Easier real-time, better for MVP speed
- Cons: NoSQL (harder for relational data), more expensive at scale
- Decision: Supabase better long-term

#### Integrations

**Health Data**:
- Apple Health: `react-native-health` or Expo-compatible wrapper
- Google Fit: `react-native-google-fit` or Expo-compatible wrapper

**WhatsApp**: 
- Deep links only (no API)
- Format: `whatsapp://send?phone=[number]&text=[message]`
- Fallback: `https://wa.me/[number]?text=[message]`

**Social Sharing**:
- Expo Sharing API
- Native share sheets (iOS/Android)

**Analytics**:
- Expo Analytics (PostHog or Amplitude)
- Track key events:
  * User signup
  * Workout logged
  * Challenge joined
  * Invoice paid
  * etc.

**Error Tracking**: Sentry
- Crash reporting
- Error monitoring
- Performance monitoring

**Push Notifications**: Expo Notifications
- Local notifications (rest timer)
- Remote notifications (via Supabase Functions)

#### Infrastructure

**Hosting**:
- **Supabase**: Database, Auth, Storage, Functions
- **Expo**: App builds and distribution
- **Vercel** (optional): If need custom web dashboard

**CDN**: Supabase Storage with CDN
- Exercise videos
- User photos
- App assets

**CI/CD**:
- **EAS (Expo Application Services)**: Build and deploy
- Automated builds on git push
- TestFlight (iOS) and Internal Testing (Android)

**Development Environment**:
- **Cursor**: Primary IDE (AI-assisted)
- **Claude Code**: For complex features
- **Expo Go**: Quick testing on physical devices
- **Expo Dev Client**: For testing with native modules

### Data Structure

#### Database Schema

```sql
-- ============================================
-- USERS & AUTHENTICATION
-- ============================================

-- Extends Supabase auth.users
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'coach', 'admin')),
  email VARCHAR(255) NOT NULL UNIQUE,
  full_name VARCHAR(255),
  avatar_url TEXT,
  bio TEXT,
  whatsapp_number VARCHAR(20), -- Required for communication
  language VARCHAR(5) DEFAULT 'pt', -- pt, es, en
  unit_preference VARCHAR(10) DEFAULT 'metric', -- metric or imperial
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  deleted_at TIMESTAMPTZ -- Soft delete
);

-- User fitness profile
CREATE TABLE user_fitness_profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  fitness_goal VARCHAR(50), -- 'strength', 'hypertrophy', 'fat_loss', 'endurance'
  experience_level VARCHAR(20), -- 'beginner', 'intermediate', 'advanced'
  available_equipment TEXT[], -- Array: ['dumbbells', 'barbell', 'bench']
  injuries_limitations TEXT,
  preferred_workout_days INTEGER[], -- [1,3,5] = Mon, Wed, Fri
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);

-- Coach business profile
CREATE TABLE coach_profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  business_name VARCHAR(255),
  business_logo_url TEXT,
  certifications TEXT[],
  website_url TEXT,
  instagram_handle VARCHAR(100),
  -- Pricing
  hourly_rate DECIMAL(10,2),
  monthly_rate DECIMAL(10,2),
  -- Payment details
  pix_key VARCHAR(255), -- CPF, email, phone, or random key
  bank_account_number VARCHAR(100),
  tax_id VARCHAR(20), -- CPF or CNPJ
  payment_instructions TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);

-- ============================================
-- EXERCISES
-- ============================================

CREATE TABLE exercises (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  instructions TEXT, -- Step-by-step
  primary_muscle VARCHAR(100),
  secondary_muscles TEXT[], -- Array of muscle groups
  equipment VARCHAR(100),
  difficulty_level VARCHAR(20), -- 'beginner', 'intermediate', 'advanced'
  video_url TEXT, -- YouTube link or Supabase storage URL
  thumbnail_url TEXT,
  animation_url TEXT, -- GIF
  movement_type VARCHAR(50), -- 'push', 'pull', 'squat', 'hinge', etc.
  is_custom BOOLEAN DEFAULT FALSE,
  created_by UUID REFERENCES profiles(id), -- NULL if system exercise
  is_public BOOLEAN DEFAULT TRUE, -- Custom exercises can be private
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

-- Index for search
CREATE INDEX idx_exercises_name ON exercises USING GIN (to_tsvector('portuguese', name));
CREATE INDEX idx_exercises_muscle ON exercises(primary_muscle);
CREATE INDEX idx_exercises_equipment ON exercises(equipment);

-- ============================================
-- WORKOUTS & PROGRAMS
-- ============================================

CREATE TABLE workouts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  created_by UUID REFERENCES profiles(id) ON DELETE SET NULL,
  is_template BOOLEAN DEFAULT FALSE, -- Is this a reusable template?
  folder_name VARCHAR(100), -- For organization
  estimated_duration_minutes INTEGER,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

-- Exercises within a workout
CREATE TABLE workout_exercises (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workout_id UUID REFERENCES workouts(id) ON DELETE CASCADE,
  exercise_id UUID REFERENCES exercises(id) ON DELETE SET NULL,
  order_index INTEGER NOT NULL, -- Order in workout
  sets INTEGER NOT NULL,
  reps VARCHAR(20), -- Can be "10" or "8-12" (range)
  weight_target DECIMAL(6,2),
  rpe_target INTEGER CHECK (rpe_target BETWEEN 1 AND 10),
  rest_seconds INTEGER,
  set_type VARCHAR(20) DEFAULT 'normal', -- 'normal', 'warmup', 'drop', 'failure'
  notes TEXT, -- Exercise-specific notes (cues)
  superset_group INTEGER, -- Exercises with same number are in superset
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_workout_exercises_workout ON workout_exercises(workout_id);
CREATE INDEX idx_workout_exercises_order ON workout_exercises(workout_id, order_index);

-- Training programs (collection of workouts)
CREATE TABLE programs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  created_by UUID REFERENCES profiles(id) ON DELETE SET NULL,
  duration_weeks INTEGER,
  folder_name VARCHAR(100),
  is_template BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

-- Workouts within a program (scheduled)
CREATE TABLE program_workouts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  program_id UUID REFERENCES programs(id) ON DELETE CASCADE,
  workout_id UUID REFERENCES workouts(id) ON DELETE CASCADE,
  week_number INTEGER,
  day_of_week INTEGER, -- 1=Mon, 7=Sun, NULL=flexible
  order_index INTEGER, -- If multiple workouts on same day
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_program_workouts_program ON program_workouts(program_id);

-- ============================================
-- COACH-CLIENT RELATIONSHIP
-- ============================================

CREATE TABLE coach_clients (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  coach_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  client_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  status VARCHAR(20) DEFAULT 'active', -- 'active', 'inactive', 'pending'
  tags TEXT[], -- Labels for organization
  private_notes TEXT, -- Coach-only notes
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(coach_id, client_id)
);

CREATE INDEX idx_coach_clients_coach ON coach_clients(coach_id);
CREATE INDEX idx_coach_clients_client ON coach_clients(client_id);

-- Assigned programs to clients
CREATE TABLE client_programs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  coach_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  client_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  program_id UUID REFERENCES programs(id) ON DELETE SET NULL,
  start_date DATE NOT NULL,
  status VARCHAR(20) DEFAULT 'active', -- 'active', 'completed', 'cancelled'
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_client_programs_client ON client_programs(client_id);
CREATE INDEX idx_client_programs_coach ON client_programs(coach_id);

-- Workout approval system
CREATE TABLE workout_approvals (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  client_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  workout_id UUID REFERENCES workouts(id) ON DELETE CASCADE,
  assigned_by UUID REFERENCES profiles(id), -- Coach
  assigned_date DATE NOT NULL,
  approval_status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'approved', 'rejected'
  rejection_reason VARCHAR(100), -- 'too_hard', 'too_easy', 'no_equipment', 'injury', 'other'
  rejection_notes TEXT,
  approved_at TIMESTAMPTZ,
  rejected_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_workout_approvals_client ON workout_approvals(client_id);
CREATE INDEX idx_workout_approvals_status ON workout_approvals(approval_status);

-- Progress data requests from coach
CREATE TABLE progress_requests (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  coach_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  client_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  request_type VARCHAR(50) NOT NULL, -- 'photo', 'measurements', 'bioimpedance'
  request_note TEXT,
  status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'completed'
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_progress_requests_client ON progress_requests(client_id);

-- ============================================
-- WORKOUT LOGS
-- ============================================

CREATE TABLE workout_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  workout_id UUID REFERENCES workouts(id) ON DELETE SET NULL, -- NULL if custom workout
  workout_name VARCHAR(255) NOT NULL, -- Denormalized for history
  completed_at TIMESTAMPTZ NOT NULL, -- Can be past date (async logging)
  duration_seconds INTEGER,
  notes TEXT,
  is_async_logged BOOLEAN DEFAULT FALSE, -- Was this logged retrospectively?
  average_rpe DECIMAL(3,1), -- Calculated from sets
  created_at TIMESTAMPTZ DEFAULT NOW(), -- When it was logged (different from completed_at)
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_workout_logs_user ON workout_logs(user_id);
CREATE INDEX idx_workout_logs_completed ON workout_logs(completed_at);
CREATE INDEX idx_workout_logs_created ON workout_logs(created_at);

-- Sets within workout logs
CREATE TABLE workout_log_sets (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workout_log_id UUID REFERENCES workout_logs(id) ON DELETE CASCADE,
  exercise_id UUID REFERENCES exercises(id) ON DELETE SET NULL,
  exercise_name VARCHAR(255) NOT NULL, -- Denormalized
  order_index INTEGER NOT NULL,
  set_number INTEGER NOT NULL,
  weight DECIMAL(6,2),
  reps INTEGER,
  rpe INTEGER CHECK (rpe BETWEEN 1 AND 10),
  set_type VARCHAR(20) DEFAULT 'normal',
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_workout_log_sets_log ON workout_log_sets(workout_log_id);
CREATE INDEX idx_workout_log_sets_exercise ON workout_log_sets(exercise_id);

-- Personal records
CREATE TABLE personal_records (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  exercise_id UUID REFERENCES exercises(id) ON DELETE CASCADE,
  record_type VARCHAR(50), -- '1rm_calculated', 'best_set_volume', 'max_weight', 'max_reps'
  value DECIMAL(10,2),
  workout_log_id UUID REFERENCES workout_logs(id) ON DELETE SET NULL,
  achieved_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, exercise_id, record_type) -- One PR per type per exercise
);

CREATE INDEX idx_prs_user ON personal_records(user_id);

-- ============================================
-- BODY METRICS & PROGRESS
-- ============================================

CREATE TABLE body_measurements (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  measurement_date DATE NOT NULL,
  weight DECIMAL(5,2),
  body_fat_percentage DECIMAL(4,2),
  waist_cm DECIMAL(5,2),
  chest_cm DECIMAL(5,2),
  arms_cm DECIMAL(5,2),
  thighs_cm DECIMAL(5,2),
  -- Add more measurements as needed
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_body_measurements_user ON body_measurements(user_id);
CREATE INDEX idx_body_measurements_date ON body_measurements(measurement_date);

-- Bioimpedance data (InBody scans)
CREATE TABLE bioimpedance_data (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  measurement_date DATE NOT NULL,
  scan_photo_url TEXT, -- Photo of InBody printout
  -- Key metrics (can be expanded)
  body_fat_percentage DECIMAL(4,2),
  skeletal_muscle_mass DECIMAL(5,2),
  body_water_percentage DECIMAL(4,2),
  visceral_fat_level INTEGER,
  bmr INTEGER, -- Basal metabolic rate
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_bioimpedance_user ON bioimpedance_data(user_id);

-- Progress photos
CREATE TABLE progress_photos (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  photo_date DATE NOT NULL,
  photo_url TEXT NOT NULL,
  photo_type VARCHAR(20), -- 'front', 'side', 'back'
  notes TEXT,
  visibility VARCHAR(20) DEFAULT 'coach_only', -- 'coach_only', 'public'
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_progress_photos_user ON progress_photos(user_id);
CREATE INDEX idx_progress_photos_date ON progress_photos(photo_date);

-- ============================================
-- INVOICING & PAYMENTS
-- ============================================

CREATE TABLE invoices (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  invoice_number VARCHAR(50) UNIQUE, -- Auto-generated (e.g., INV-2024-001)
  coach_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  client_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  amount DECIMAL(10,2) NOT NULL,
  currency VARCHAR(5) DEFAULT 'BRL',
  service_description TEXT,
  due_date DATE NOT NULL,
  status VARCHAR(20) DEFAULT 'draft', -- 'draft', 'sent', 'paid', 'overdue', 'cancelled'
  payment_date DATE,
  payment_method VARCHAR(50), -- 'pix', 'bank_transfer', 'cash', 'card'
  payment_receipt_url TEXT,
  is_recurring BOOLEAN DEFAULT FALSE,
  recurrence_day INTEGER, -- Day of month (1-31)
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_invoices_coach ON invoices(coach_id);
CREATE INDEX idx_invoices_client ON invoices(client_id);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_invoices_due ON invoices(due_date);

-- Invoice number sequence
CREATE SEQUENCE invoice_number_seq START 1;

-- ============================================
-- CHALLENGES
-- ============================================

CREATE TABLE challenges (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  banner_url TEXT,
  created_by UUID REFERENCES profiles(id) ON DELETE SET NULL,
  challenge_type VARCHAR(50), -- 'friend', 'trainer_led', 'public'
  privacy VARCHAR(20) DEFAULT 'private', -- 'private', 'public'
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  scoring_system JSONB NOT NULL, -- Flexible scoring rules
  /*
    Example scoring_system:
    {
      "type": "workouts_completed",
      "points_per_workout": 10,
      "bonus_streak": 5,
      "custom_rules": {
        "workout_with_photo": 5
      }
    }
  */
  status VARCHAR(20) DEFAULT 'upcoming', -- 'upcoming', 'active', 'completed', 'cancelled'
  participant_count INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_challenges_type ON challenges(challenge_type);
CREATE INDEX idx_challenges_privacy ON challenges(privacy);
CREATE INDEX idx_challenges_dates ON challenges(start_date, end_date);
CREATE INDEX idx_challenges_status ON challenges(status);

-- Challenge participants
CREATE TABLE challenge_participants (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  challenge_id UUID REFERENCES challenges(id) ON DELETE CASCADE,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  score DECIMAL(10,2) DEFAULT 0,
  rank INTEGER, -- Updated periodically
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(challenge_id, user_id)
);

CREATE INDEX idx_challenge_participants_challenge ON challenge_participants(challenge_id);
CREATE INDEX idx_challenge_participants_user ON challenge_participants(user_id);
CREATE INDEX idx_challenge_participants_score ON challenge_participants(challenge_id, score DESC);

-- Challenge workouts (for tracking/display)
CREATE TABLE challenge_workouts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  challenge_id UUID REFERENCES challenges(id) ON DELETE CASCADE,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  workout_log_id UUID REFERENCES workout_logs(id) ON DELETE CASCADE,
  photo_url TEXT, -- "Proof of work"
  points_earned DECIMAL(8,2),
  posted_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_challenge_workouts_challenge ON challenge_workouts(challenge_id);
CREATE INDEX idx_challenge_workouts_user ON challenge_workouts(user_id);

-- Challenge chat messages
CREATE TABLE challenge_messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  challenge_id UUID REFERENCES challenges(id) ON DELETE CASCADE,
  user_id UUID REFERENCES profiles(id) ON DELETE SET NULL,
  message TEXT NOT NULL,
  is_pinned BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_challenge_messages_challenge ON challenge_messages(challenge_id);
CREATE INDEX idx_challenge_messages_created ON challenge_messages(created_at);

-- ============================================
-- TEAMS (For Multi-Coach Gyms)
-- ============================================

CREATE TABLE teams (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(255) NOT NULL,
  logo_url TEXT,
  description TEXT,
  owner_id UUID REFERENCES profiles(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE team_members (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  role VARCHAR(20) DEFAULT 'member', -- 'owner', 'admin', 'member'
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(team_id, user_id)
);

CREATE INDEX idx_team_members_team ON team_members(team_id);
CREATE INDEX idx_team_members_user ON team_members(user_id);

-- ============================================
-- NOTIFICATIONS
-- ============================================

CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  notification_type VARCHAR(50) NOT NULL,
  title VARCHAR(255) NOT NULL,
  body TEXT,
  data JSONB, -- Additional data (e.g., workout_id, invoice_id)
  is_read BOOLEAN DEFAULT FALSE,
  is_push_sent BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_notifications_user ON notifications(user_id);
CREATE INDEX idx_notifications_read ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_created ON notifications(created_at);

-- ============================================
-- ANALYTICS & TRACKING
-- ============================================

CREATE TABLE user_events (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES profiles(id) ON DELETE SET NULL,
  event_name VARCHAR(100) NOT NULL,
  event_data JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_user_events_user ON user_events(user_id);
CREATE INDEX idx_user_events_name ON user_events(event_name);
CREATE INDEX idx_user_events_created ON user_events(created_at);
```

#### Row-Level Security (RLS) Policies

Key RLS policies to implement:

```sql
-- Profiles: Users can view own profile, coaches can view clients
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY profiles_select_own ON profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY profiles_select_coach_clients ON profiles
  FOR SELECT USING (
    id IN (
      SELECT client_id FROM coach_clients
      WHERE coach_id = auth.uid()
    )
  );

-- Workout logs: Users see own, coaches see clients'
ALTER TABLE workout_logs ENABLE ROW LEVEL SECURITY;

CREATE POLICY workout_logs_select_own ON workout_logs
  FOR SELECT USING (user_id = auth.uid());

CREATE POLICY workout_logs_select_coach_clients ON workout_logs
  FOR SELECT USING (
    user_id IN (
      SELECT client_id FROM coach_clients
      WHERE coach_id = auth.uid()
    )
  );

-- Invoices: Both parties can view
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;

CREATE POLICY invoices_select ON invoices
  FOR SELECT USING (
    coach_id = auth.uid() OR client_id = auth.uid()
  );

-- Challenges: Public challenges visible to all, private to participants
ALTER TABLE challenges ENABLE ROW LEVEL SECURITY;

CREATE POLICY challenges_select_public ON challenges
  FOR SELECT USING (privacy = 'public' OR created_by = auth.uid());

CREATE POLICY challenges_select_participant ON challenges
  FOR SELECT USING (
    id IN (
      SELECT challenge_id FROM challenge_participants
      WHERE user_id = auth.uid()
    )
  );

-- Similar policies for all tables...
```

---

## Development Phases

### Pre-Development (Week 0)

#### Setup & Planning
1. **Development Environment**
   - Install Node.js, Expo CLI, Cursor
   - Set up Supabase project
   - Configure TypeScript
   - Set up Git repository
   - Configure ESLint, Prettier

2. **Design System**
   - Define color palette (primary, secondary, accents)
   - Typography scale (headings, body, labels)
   - Spacing system (4px, 8px, 16px, 24px, 32px)
   - Component library (buttons, inputs, cards)
   - Icon set (Material Icons or Feather)

3. **Project Structure**
   - Set up folder structure:
     ```
     /src
       /components
       /screens
       /navigation
       /services (API calls)
       /hooks
       /utils
       /constants
       /types (TypeScript)
     /assets
       /images
       /videos
     ```

4. **Supabase Configuration**
   - Create database tables (from schema above)
   - Set up RLS policies
   - Configure storage buckets:
     * exercise-videos
     * progress-photos
     * user-avatars
   - Set up authentication providers
   - Create edge functions folder

---

### MVP - PHASE 1 (Months 1-3)

**Goal**: Launch functional app for users and coaches to create, assign, and log workouts with invoicing.

#### Month 1: Foundation & Authentication

**Week 1-2: Authentication & User Management**
1. Implement authentication screens:
   - Signup screen (email/password)
   - Login screen
   - Password reset
   - OAuth (Google, Apple)
2. Profile creation flow
3. User profile screen (view/edit)
4. Coach profile setup (business details, PIX key)
5. WhatsApp number collection
6. Language selection
7. Unit preferences

**Week 3-4: Exercise Library**
1. Seed database with 100 exercises
2. Exercise library screen:
   - List view
   - Search functionality
   - Filter by equipment
   - Filter by muscle
3. Exercise detail screen:
   - Video player
   - Instructions
   - Muscle diagram
4. Custom exercise creation:
   - Form with all fields
   - Video upload (Expo ImagePicker)
   - Photo upload
   - Save to personal library
5. Favorite exercises functionality

#### Month 2: Workout Logging & Creation

**Week 5-6: Workout Logging (Client App)**
1. Workout logging flow:
   - Start workout screen
   - Exercise selection from library
   - Set logging interface:
     * Weight input
     * Reps input
     * RPE selection
     * Set type tags
     * Notes field
   - Rest timer with notifications
   - Superset support
   - Exercise substitution mid-workout
   - Save workout
2. Async workout logging:
   - Date picker (calendar)
   - Time picker
   - "Log Past Workout" button
   - Validation (can't log future)
3. Workout templates:
   - Save workout as template
   - Template library
   - Folder organization
   - Quick-start from template

**Week 7-8: Progress Tracking**
1. Personal records system:
   - PR calculation per exercise
   - PR notifications
   - PR history view
2. Workout history:
   - Calendar view
   - List view
   - Workout details
   - Edit/delete workouts
3. Body metrics:
   - Weight tracking (form + graph)
   - Measurements tracking
   - Progress photos upload
4. Analytics dashboard:
   - Total volume
   - Workout frequency
   - Muscle distribution chart
   - Consistency streak

#### Month 3: Coach Features & Invoicing

**Week 9-10: Coach Platform - Workout Builder**
1. Workout builder interface:
   - Workout creation form
   - Exercise library integration
   - Drag-and-drop exercise ordering
   - Set configuration (sets, reps, weight, RPE, rest)
   - Superset/circuit builder
   - Workout summary
   - Save to library
2. Program builder:
   - Multi-week program creation
   - Workout scheduling
   - Program library
   - Folder organization
3. Exercise library for coaches:
   - Full library access
   - Custom exercise creation
   - Exercise management

**Week 11: Coach Platform - Client Management**
1. Client management:
   - Dashboard overview
   - Client list (sort, filter, search)
   - Client profiles:
     * Basic info
     * WhatsApp link ⭐
     * Activity feed
     * Statistics
     * Body metrics
     * Progress photos
     * Private notes
2. Client onboarding:
   - Invite via email/link
   - Onboarding questionnaire
   - WhatsApp number collection

**Week 12: Workout Assignment & Approval**
1. Assign workout/program to client:
   - Select client(s)
   - Set start date
   - Customize per client
   - Send notification
2. Workout approval system (client app):
   - Review assigned workout
   - Approve button
   - Reject with feedback:
     * Reason selection
     * Free text notes
     * WhatsApp pre-fill ⭐
3. Approval tracking (coach app):
   - Pending approvals dashboard
   - View rejection feedback
   - Modify and reassign

**Week 13: Invoicing System**
1. Coach invoicing setup:
   - Pricing configuration
   - PIX key setup
   - Payment instructions
2. Invoice creation:
   - Invoice form (client, amount, due date, description)
   - Invoice templates
   - Recurring invoices setup
3. Invoice management:
   - Invoice list (filter, sort)
   - Invoice statuses
   - Mark as paid
   - Payment reminders
4. Client invoice view:
   - Invoice list
   - Invoice details
   - PIX key copy ⭐
   - Mark as paid (with receipt)
   - Payment history
5. Financial reports:
   - Revenue dashboard
   - Export CSV

**Week 14: WhatsApp Integration & Polish**
1. WhatsApp integration:
   - Deep link implementation
   - Pre-filled messages (client)
   - Pre-filled messages (coach)
   - Bulk messaging (coach)
2. Progress data requests:
   - Request photo (coach → notification → client)
   - Request measurements
   - Request bioimpedance data
   - Track request status
3. Polish & bug fixes:
   - UI/UX refinements
   - Performance optimization
   - Error handling
   - Loading states

**Week 15: Testing & Launch Prep**
1. Testing:
   - End-to-end user flows
   - Edge cases
   - Offline functionality
   - Different devices (iOS, Android)
   - Different screen sizes
2. Beta testing:
   - TestFlight (iOS)
   - Internal Testing (Android)
   - Invite 20-30 beta testers
   - Collect feedback
   - Fix critical bugs
3. Launch prep:
   - App store listings (screenshots, descriptions)
   - Marketing materials
   - Landing page
   - Social media accounts
   - Launch plan

**Week 16: MVP Launch**
1. Submit to app stores
2. Monitor for crashes/bugs
3. Respond to user feedback
4. Quick hotfixes if needed

---

### PHASE 2 (Months 4-6) - Social & Viral Growth

**Goal**: Add challenges (with user-created public challenges) to drive viral growth and engagement.

#### Month 4: Challenge Infrastructure

**Week 17-18: Challenge Core**
1. Challenge data models (already in schema)
2. Challenge creation flow:
   - Create challenge form:
     * Name, description
     * Banner upload
     * Duration
     * Start/end dates
     * Scoring system configuration
     * Privacy (private/public)
   - LATAM event templates ⭐:
     * Pre-configured templates
     * Auto-calculate days until event
     * One-tap creation
   - Save and create
3. Challenge management (creator):
   - Edit challenge (before start)
   - View participants
   - Pin messages
   - Remove participants
   - Delete/cancel challenge

**Week 19-20: Challenge Participation**
1. Join challenge:
   - Browse challenges (trending, search, filter)
   - "Challenges Near Me" (location-based)
   - Challenge detail screen
   - Join button
2. Challenge activity:
   - Log workouts (auto-counts toward challenge)
   - Post workout photos
   - View challenge feed (participant activities)
   - React to photos (kudos)
   - Comment on photos
3. Leaderboard:
   - Real-time rankings
   - Daily/weekly/monthly views
   - Your position highlighted
   - Top 3 highlighted
   - User profiles (if public)

#### Month 5: Challenge Social Features

**Week 21: Challenge Chat & Notifications**
1. Challenge chat:
   - Group chat interface
   - Post messages
   - Reply to messages
   - React to messages
   - Pin messages (creator only)
2. Challenge notifications:
   - New participant
   - Rank changes
   - Milestones
   - Challenge ending soon
   - Challenge ended

**Week 22: Challenge Sharing & Discovery**
1. Challenge sharing:
   - Shareable link generation
   - QR code generation
   - Copy link button
   - Direct share (WhatsApp, Instagram, etc.)
   - Embed code (for blogs)
2. Public challenge discovery:
   - "Discover" tab in app
   - Trending challenges
   - Search by keyword
   - Filters (duration, type, date)
   - Featured challenges

**Week 23: Challenge Completion & Rewards**
1. Challenge end logic:
   - Auto-end on end date
   - Final leaderboard lock
   - Calculate winners
2. Badges & rewards:
   - Winner badges (1st, 2nd, 3rd)
   - Participation badges
   - Consistency badges
   - Display on profile
3. Share results:
   - Results summary screen
   - Share to social media
   - Personal stats

**Week 24: Trainer-Led Challenges**
1. Coach challenge creation:
   - Same flow as user challenges
   - Assign to specific clients
   - Custom scoring for clients
2. Client challenge participation:
   - View trainer-led challenges
   - Join challenge
   - Compete with other clients

#### Month 6: Team Features & Analytics

**Week 25-26: Team Features**
1. Team creation:
   - Create team (gym/multi-coach)
   - Team name, logo
   - Invite coaches
2. Team management:
   - Roles (owner, admin, member)
   - View team members
   - Assign/reassign clients
   - Remove coaches
3. Shared program library:
   - All coaches contribute
   - Access each other's programs
   - Copy and customize
   - Collaborate

**Week 27: Advanced Analytics**
1. Client app analytics:
   - Weekly/monthly summary reports
   - Volume trends by muscle
   - Workout frequency trends
   - RPE trends (fatigue)
   - PR timeline
2. Coach app analytics:
   - Client adherence dashboard
   - Progression dashboard
   - Program effectiveness
   - Client retention metrics

**Week 28: Polish & Growth Prep**
1. Performance optimization:
   - Image lazy loading
   - Database query optimization
   - Reduce bundle size
2. Bug fixes from user feedback
3. Growth preparation:
   - Influencer partnerships
   - Content creation (how-to videos)
   - Social media campaign
   - Referral program planning

---

### BACKLOG (Months 7+)

**Note**: These features are not prioritized by timeline but by category.

#### AI Features

**AI Workout Assistant**
- Steps:
  1. Set up vector database (Pinecone or Weaviate)
  2. Populate with exercise science papers/articles
  3. Implement RAG (Retrieval-Augmented Generation):
     - User asks question
     - Search vector DB for relevant context
     - Pass to Claude API with context
     - Return answer with citations
  4. Chat UI in app
  5. Conversation history
  6. Pre-defined questions (quick access)

**Exercise Substitution**
- Steps:
  1. Build exercise similarity matrix:
     - Same muscles
     - Similar movement patterns
     - Equipment overlap
  2. Implement substitution logic:
     - User clicks "Substitute"
     - System finds 3-5 alternatives
     - User selects and replaces
  3. Consider injury/limitations
  4. Show rationale for each suggestion

**AI Workout Generator**
- Steps:
  1. Design input form (goal, duration, equipment, etc.)
  2. Implement generation logic:
     - Query user's training history
     - Apply progressive overload
     - Select exercises based on parameters
     - Configure sets/reps/rest
  3. Generate workout
  4. Allow edits before saving
  5. Track AI-generated workout performance

**AI Nutrition Planner**
- Steps:
  1. Design input form (goal, preferences, restrictions)
  2. Calculate macro targets:
     - Based on body composition
     - Activity level
     - Goals
  3. Meal plan generation:
     - Search recipe database
     - Match macros
     - Consider preferences
  4. Shopping list generation
  5. Daily logging (optional)

#### Health App Integration

**Apple Health**
- Steps:
  1. Install react-native-health or equivalent
  2. Request permissions (steps, heart rate, sleep, etc.)
  3. Import data:
     - Daily steps
     - Heart rate during workouts
     - Sleep duration
     - Active calories
  4. Export data:
     - Workouts logged
     - Calories burned (estimated)
  5. Calorie attribution:
     - "Workout burned ~350 cal (based on heart rate)"
  6. Health dashboard in app

**Google Fit**
- Same steps as Apple Health, Android-specific library

#### Advanced Challenge Features

**Paid Challenges with Prizes**
- Steps:
  1. Add entry fee field to challenge
  2. Implement PIX payment collection (external)
  3. Track payments in database
  4. Calculate prize pool
  5. Winner payout logic
  6. Compliance (tax, legal)

**Team Challenges**
- Steps:
  1. Add team creation to challenge
  2. Participants join teams
  3. Team scoring (aggregate)
  4. Team leaderboard
  5. Team chat

**Recurring Challenges**
- Steps:
  1. Recurring challenge setup (monthly, etc.)
  2. Auto-generation logic
  3. Persistent rules
  4. Notification to past participants

#### Social Features

**Follow System**
- Steps:
  1. Follow/unfollow functionality
  2. Followers/following lists
  3. Activity feed from followed users
  4. Privacy controls

**Workout Sharing**
- Steps:
  1. "Share Workout" button
  2. Public workout view
  3. "Use This Workout" button
  4. Like/comment on workouts

#### Advanced Trainer Features

**Pre-Made Templates**
- Steps:
  1. Create library of expert-made templates
  2. Categorize (goal, level, equipment)
  3. Coach can browse and use
  4. Customization before assigning

**Automated Programming**
- Steps:
  1. Define progression rules:
     - Increase weight when RPE <7
     - Deload when RPE >9
  2. Auto-adjust workouts based on client performance
  3. Coach reviews before auto-assign

**Client Progress Reports**
- Steps:
  1. Auto-generate monthly PDF
  2. Include: adherence, volume, body comp, photos
  3. Email to client
  4. Coach can customize before sending

#### Monetization

**In-App Purchases**
- Steps:
  1. Implement in-app purchase (Expo IAP)
  2. Premium templates ($2.99)
  3. Challenge entry ($4.99)
  4. Programs ($19.99)

**Marketplace**
- Steps:
  1. Trainers upload programs for sale
  2. Browse/purchase interface
  3. Revenue split (70/30)
  4. Reviews and ratings
  5. Payment processing

#### Advanced Customization

**Custom Branding (Coach)**
- Steps:
  1. Upload custom logo
  2. Set brand colors (theming)
  3. Custom welcome message
  4. Client app shows coach branding
  5. White-label option (enterprise tier)

**Workout Builder Enhancements**
- Video recording in-app (form checks)
- Draw on photos (annotate)
- Voice notes per exercise
- Complexity score calculation
- Calorie burn estimation

#### Integration Enhancements

**Wearable Integration**
- Steps per wearable:
  1. SDK integration (Polar, Garmin, Fitbit)
  2. Import workout data
  3. Heart rate tracking
  4. Auto-log workouts from wearable

**Calendar Integration**
- Steps:
  1. Sync with Google/Apple Calendar
  2. Show scheduled workouts
  3. Reminders
  4. Edit in calendar syncs to app

#### Community Features

**Forums/Groups**
- Steps:
  1. Group creation (topic-based)
  2. Post/reply functionality
  3. Moderation tools
  4. Q&A format

**Live Events**
- Steps:
  1. Event calendar
  2. Virtual group workouts
  3. Live video integration
  4. Trainer-led live sessions

---

## Success Metrics

### North Star Metric
**Monthly Active Users (MAU)** completing at least one workout

### Key Performance Indicators (KPIs)

#### User Acquisition
- Total users (target: 1M in 12 months)
- New signups per week
- User source (organic, referral, influencer, ads)
- Conversion rate (visitor → signup)
- Cost per acquisition (if running ads)

#### Engagement
- **Daily Active Users (DAU)**
- **Monthly Active Users (MAU)**
- DAU/MAU ratio (stickiness) - target: >40%
- Workouts logged per user per month - target: 8+
- Avg time in app per session
- Features used per session

#### Challenges (Viral Growth)
- User-created challenges per week - target: 1,000+ (Month 6)
- Avg participants per challenge - target: 15+
- Challenge completion rate - target: >60%
- Viral coefficient (invites per user) - target: >1.5
- WhatsApp shares per challenge

#### Coach Metrics
- Total coaches - target: 10K (Month 12)
- Coaches with >5 clients - target: 5K
- Avg clients per coach - target: 8
- Coach retention (Month 3) - target: >80%
- Invoices created per month

#### Revenue
- **Annual Recurring Revenue (ARR)** - target: $2M (Month 12)
- Monthly Recurring Revenue (MRR)
- Premium user conversion - target: 10%
- Coach subscription conversion - target: 15% (of trainers)
- Avg revenue per user (ARPU)
- Lifetime value (LTV)
- Churn rate - target: <5% monthly

#### Retention
- Day 1 retention - target: >70%
- Day 7 retention - target: >50%
- Day 30 retention - target: >40%
- Month 3 retention - target: >30%
- Coach retention - target: >80%

#### Product Quality
- App crash rate - target: <1%
- Bug report volume
- App store rating - target: 4.5+ stars
- NPS (Net Promoter Score) - target: >50
- Support ticket volume
- Avg response time

#### Business Health
- Customer Acquisition Cost (CAC)
- LTV:CAC ratio - target: >3:1
- Burn rate (if funded)
- Months of runway
- Gross margin

---

## Risks & Mitigations

### Technical Risks

**Risk 1: Performance Issues with Large User Base**
- **Impact**: Slow app, bad UX, churn
- **Likelihood**: Medium
- **Mitigation**:
  * Database indexing from day 1
  * Pagination everywhere
  * Image compression and CDN
  * Regular performance audits
  * Load testing before scale

**Risk 2: Data Loss**
- **Impact**: User trust destroyed, legal issues
- **Likelihood**: Low (with Supabase)
- **Mitigation**:
  * Supabase automatic backups
  * Daily database snapshots
  * Test restore procedures
  * Offline-first architecture for workouts

**Risk 3: Security Breach**
- **Impact**: User data compromised, legal issues, brand damage
- **Likelihood**: Low-Medium
- **Mitigation**:
  * Row-level security (RLS) from day 1
  * Regular security audits
  * HTTPS only
  * Secure password storage (Supabase handles)
  * LGPD/GDPR compliance

**Risk 4: Third-Party Dependency Failure**
- **Impact**: App broken, users can't access
- **Likelihood**: Low
- **Mitigation**:
  * Use established services (Supabase, Expo)
  * Monitor uptime
  * Fallback mechanisms where possible
  * Diversify critical services

### Product Risks

**Risk 5: Low User Adoption**
- **Impact**: Business failure
- **Likelihood**: Medium
- **Mitigation**:
  * Strong beta testing (validate problem/solution fit)
  * Influencer partnerships before launch
  * Freemium model (low barrier to entry)
  * User-created challenges (viral growth)
  * Beautiful design (word of mouth)

**Risk 6: Challenge Feature Doesn't Drive Engagement**
- **Impact**: Miss growth targets
- **Likelihood**: Medium
- **Mitigation**:
  * Test challenges in beta
  * LATAM event templates (cultural fit)
  * Easy sharing (WhatsApp, Instagram)
  * Leaderboard gamification
  * Monitor challenge metrics closely

**Risk 7: Coaches Don't Convert**
- **Impact**: Revenue miss
- **Likelihood**: Medium
- **Mitigation**:
  * Invoicing as key value prop
  * WhatsApp integration (familiar)
  * Free tier for coaches (try before buy)
  * Client base already on platform
  * Competitive pricing

**Risk 8: Competitors Launch Similar Features**
- **Impact**: Lose differentiation
- **Likelihood**: High (eventually)
- **Mitigation**:
  * Move fast (6-month to MVP + Phase 2)
  * LATAM-first (hard for global apps to copy)
  * Network effects (challenges)
  * Superior design
  * Community building

### Business Risks

**Risk 9: Can't Monetize Users**
- **Impact**: Business not sustainable
- **Likelihood**: Medium
- **Mitigation**:
  * Multiple revenue streams (premium users + coaches)
  * Test pricing early
  * Monitor conversion funnels
  * A/B test pricing
  * Coach tier higher margin

**Risk 10: Regulatory Issues (Brazil)**
- **Impact**: Legal fines, forced changes
- **Likelihood**: Low-Medium
- **Mitigation**:
  * LGPD compliance from day 1
  * Privacy policy
  * Terms of service
  * User consent management
  * Legal review before launch

**Risk 11: Funded Competitor Enters Market**
- **Impact**: Outspent on marketing
- **Likelihood**: Medium
- **Mitigation**:
  * Build community (harder to replicate)
  * LATAM cultural fit (they won't get it)
  * User-created content (challenges)
  * Speed to market
  * Consider fundraising if needed

### Operational Risks

**Risk 12: Can't Support Growth**
- **Impact**: Bad UX, churn
- **Likelihood**: Medium (if successful)
- **Mitigation**:
  * Use scalable infrastructure (Supabase)
  * Automated customer support (FAQ, chatbot)
  * Hire support team when needed
  * Monitor support metrics

**Risk 13: Content Moderation (Challenges, Photos)**
- **Impact**: Inappropriate content, brand damage
- **Likelihood**: Medium
- **Mitigation**:
  * Community guidelines
  * Reporting mechanism
  * Human moderation team (when scale)
  * Automated filters (AI-based)
  * User verification for public challenges

---

## Appendices

### Appendix A: Glossary

- **Async Logging**: Ability to log workouts from past dates (not real-time)
- **RPE**: Rate of Perceived Exertion (1-10 scale)
- **1RM**: One-Rep Max (heaviest weight for one rep)
- **PIX**: Brazilian instant payment system
- **RLS**: Row-Level Security (database access control)
- **MAU**: Monthly Active Users
- **ARR**: Annual Recurring Revenue
- **LATAM**: Latin America
- **Carnaval**: Brazilian carnival (major cultural event)
- **Reveillon**: New Year's Eve (major celebration in Brazil)

### Appendix B: User Stories

**As a Solo User:**
- I want to create my own workouts so I can train without a trainer
- I want to log workouts from yesterday so I don't lose my streak
- I want to join a "21 Days to Carnaval" challenge so I stay motivated
- I want to see my progress over time so I know I'm improving
- I want to share my challenge results on Instagram so my friends see

**As a Coached User:**
- I want to review workouts before starting so I can flag issues
- I want to reject a workout if I don't have equipment so my coach knows
- I want to message my coach on WhatsApp so I can ask questions easily
- I want to upload progress photos when requested so my coach sees my results
- I want to see my invoices so I know when to pay my coach

**As a Coach:**
- I want to build workouts quickly so I can manage more clients
- I want to track client adherence so I know who needs a nudge
- I want to invoice clients easily so I get paid on time
- I want to message clients on WhatsApp so communication is centralized
- I want to request progress photos so I can monitor results

**As a Challenge Creator:**
- I want to create a "30 Days to Summer" challenge so my followers engage
- I want to share my challenge on WhatsApp so my friends join
- I want to see who's winning so I can celebrate top performers
- I want to pin important messages so everyone sees the rules

### Appendix C: Competitor Feature Comparison

| Feature | FitLatam | Hevy | Strong | FitnessAI | MPFit | Gymrats |
|---------|----------|------|--------|-----------|-------|---------|
| Workout Builder | ✅ | ✅ | ✅ | ❌ | Coach only | ❌ |
| Async Logging | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ✅ |
| Exercise Library | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Custom Exercises | ✅ | ✅ | ✅ | ❌ | Coach only | ❌ |
| Progress Tracking | ✅ | ✅ | ✅ | ✅ | ✅ | Basic |
| Challenges | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| User-Created Challenges | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| AI Features | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Trainer Platform | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| Invoicing | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| WhatsApp Integration | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Portuguese/Spanish | ✅ | ❌ | ❌ | ❌ | ⚠️ | ❌ |
| PIX Support | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Health App Sync | Phase 3 | ✅ | ✅ | ❌ | ⚠️ | ✅ |

**Legend**: ✅ Full support, ⚠️ Partial support, ❌ Not supported

---

**END OF PRD**

This PRD is a living document and will be updated as features are developed and priorities shift. Version control via Git.