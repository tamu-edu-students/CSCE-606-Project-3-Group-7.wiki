# BLIMP: A Proximity Chat Application
### _A location-based chat application where Texas A&M University students can send and view messages within a 500-meter radius of their current location._
---
## Features

### 🔐 **User Authentication & Profiles**
- TAMU Google OAuth 2.0 login
- Anonymous display names (e.g., "Anonymous Reveille")
- TAMU email domain restriction (@tamu.edu only)
- Account deletion support

### 📍 **Location-Based Messaging**
- Messages tagged with location at send-time
- 500-meter visibility radius (fixed)
- Real-time distance calculations using ECEF coordinates
- Automatic filtering of messages outside radius

### 💬 **Chat Features**
- Send text messages
- View messages near your current location
- See distance to each message
- Messages ordered by proximity (closest first)

### 👥 **Admin Tools**
- Admin users can view all messages (bypass radius filter)
- Content moderation capabilities

---

## Technology Stack

- **Backend:** Ruby on Rails 8.0.3
- **Database:** SQLite3 (development), PostgreSQL (production)
- **Authentication:** OmniAuth + Google OAuth 2.0
- **Testing:** RSpec (96% coverage), Cucumber
- **Location:** ECEF Cartesian coordinates for distance calculations
- **Deployment:** Heroku
---
# Technical Documentation - Setup & Deployment

## Prerequisites

- Ruby 3.4.5
- Rails 8.0.3
- PostgreSQL (for production)
- SQLite3 (for development/testing)
- Git
- Heroku CLI
- Google Cloud Console account

---

## Part 1: Local Development Setup

### 1. Clone Repository
```bash
git clone https://github.com/tamu-edu-students/CSCE-606-Project-3-Group-7.git
cd CSCE-606-Project-3-Group-7
```

### 2. Install Dependencies
```bash
# Install Ruby gems
bundle install

# Install JavaScript packages (if needed)
npm install
```

### 3. Configure Environment Variables

Create `.env` file in project root:
```bash
touch .env
```

Add your Google OAuth credentials:
```
GOOGLE_CLIENT_ID=your_client_id_from_google_console
GOOGLE_CLIENT_SECRET=your_client_secret_from_google_console
```

**⚠️ Important:** 
- No quotes around values
- Add `.env` to `.gitignore` (already done)
- Never commit credentials to Git

### 4. Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project: "Proximity Chat App"
3. Navigate to **APIs & Services** → **Credentials**
4. Click **Create Credentials** → **OAuth 2.0 Client ID**
5. Configure OAuth consent screen:
   - User Type: External
   - App name: "Proximity Chat"
   - User support email: your email
   - Authorized domains: `localhost` (for dev)
6. Create OAuth Client ID:
   - Application type: Web application
   - Authorized redirect URIs:
     - `http://localhost:3000/auth/google_oauth2/callback` (development)
     - `https://your-app-name.herokuapp.com/auth/google_oauth2/callback` (production)
7. Copy **Client ID** and **Client Secret** to `.env` file

### 5. Setup Database
```bash
# Create database
rails db:create

# Run migrations
rails db:migrate

# Optional: Seed data
rails db:seed
```

### 6. Run Tests
```bash
# Run RSpec unit tests
bundle exec rspec

# Run Cucumber acceptance tests
bundle exec cucumber

# View coverage report
open coverage/index.html
```

All tests should pass with >90% coverage.

### 7. Start Development Server
```bash
rails server
```

Visit `http://localhost:3000` and test Google OAuth login.

---

## Part 2: Heroku Deployment

### 1. Install Heroku CLI
```bash
# macOS
brew tap heroku/brew && brew install heroku

# Or download from: https://devcenter.heroku.com/articles/heroku-cli
```

Verify installation:
```bash
heroku --version
```

### 2. Login to Heroku
```bash
heroku login
```

This opens browser for authentication.

### 3. Create Heroku App
```bash
# Create app (replace with your desired name)
heroku create tamu-proximity-chat

# Or let Heroku generate name:
heroku create
```

**Note:** App will be available at `https://tamu-proximity-chat.herokuapp.com`

### 4. Add PostgreSQL Database
```bash
heroku addons:create heroku-postgresql:mini
```

This provisions a PostgreSQL database (free tier: mini).

### 5. Configure Environment Variables on Heroku
```bash
heroku config:set GOOGLE_CLIENT_ID=your_client_id_here
heroku config:set GOOGLE_CLIENT_SECRET=your_client_secret_here
heroku config:set RAILS_MASTER_KEY=$(cat config/master.key)
```

**Update Google OAuth redirect URI:**
1. Go back to Google Cloud Console
2. Add production callback URL: `https://your-app-name.herokuapp.com/auth/google_oauth2/callback`
3. Save

### 6. Deploy to Heroku
```bash
# Make sure you're on main branch
git checkout main

# Push to Heroku
git push heroku main
```

Heroku will:
- Detect Rails app
- Install dependencies
- Compile assets
- Deploy application

### 7. Run Database Migrations
```bash
heroku run rails db:migrate
```

### 8. Verify Deployment
```bash
# Open app in browser
heroku open

# Check logs
heroku logs --tail
```

---

## Part 3: Continuous Deployment (Optional)

### Setup GitHub Actions for Auto-Deploy

Create `.github/workflows/deploy.yml`:
```yaml
name: Deploy to Heroku

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.4.5
      - name: Install dependencies
        run: bundle install
      - name: Run tests
        run: |
          bundle exec rspec
          bundle exec cucumber
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: akhileshns/heroku-deploy@v3.12.12
        with:
          heroku_api_key: ${{secrets.HEROKU_API_KEY}}
          heroku_app_name: "your-app-name"
          heroku_email: "your-email@example.com"
```

Add Heroku API key to GitHub secrets:
1. Get API key: `heroku auth:token`
2. GitHub repo → Settings → Secrets → New repository secret
3. Name: `HEROKU_API_KEY`, Value: your token

---

## Troubleshooting

### OAuth Errors

**Error:** `redirect_uri_mismatch`
- **Solution:** Check Google Console redirect URIs match exactly
- Development: `http://localhost:3000/auth/google_oauth2/callback`
- Production: `https://your-app.herokuapp.com/auth/google_oauth2/callback`

**Error:** `Only TAMU emails allowed`
- **Solution:** Use @tamu.edu Google account, not personal Gmail

### Database Errors

**Error:** `PG::ConnectionBad`
- **Solution:** Check Heroku PostgreSQL addon is provisioned: `heroku addons`
- Restart dynos: `heroku restart`

**Error:** `Migrations pending`
- **Solution:** Run: `heroku run rails db:migrate`

### Deployment Failures

**Error:** Build failed
- **Solution:** Check `Gemfile.lock` is committed: `git add Gemfile.lock`
- Check Ruby version matches Heroku: `cat .ruby-version`

**Error:** Assets not compiling
- **Solution:** Precompile locally: `RAILS_ENV=production rails assets:precompile`
- Commit: `git add public/assets`

### Heroku Commands Cheatsheet
```bash
# View logs
heroku logs --tail

# Open Rails console
heroku run rails console

# Restart app
heroku restart

# Check config vars
heroku config

# Open app
heroku open

# Check dyno status
heroku ps

# Run migrations
heroku run rails db:migrate

# Reset database (⚠️ destroys data)
heroku pg:reset DATABASE_URL
heroku run rails db:migrate
```

---

## Performance Optimization (Production)

### 1. Enable Caching
```bash
heroku run rails cache:enable
```

### 2. Scale Dynos (if needed)
```bash
# Check current dynos
heroku ps

# Scale web dynos
heroku ps:scale web=2
```

### 3. Add Redis for Caching (Optional)
```bash
heroku addons:create heroku-redis:mini
```

---

## Security Checklist

- ✅ Environment variables set via `heroku config`
- ✅ `.env` in `.gitignore`
- ✅ `config/master.key` not committed
- ✅ HTTPS enforced (automatic on Heroku)
- ✅ CSRF protection enabled
- ✅ OAuth 2.0 for authentication
- ✅ Email domain restriction (@tamu.edu)

---

## Support

For issues:
1. Check [Heroku Status](https://status.heroku.com/)
2. Review logs: `heroku logs --tail`
3. Check GitHub Issues
4. Contact team via course Slack
---
# User Guide - Proximity Chat Application

## Getting Started

### 1. Sign Up / Log In

1. Visit the application homepage
2. Click **"Sign in with Google"**
3. Choose your **TAMU Google account** (must end with @tamu.edu)
4. Grant permissions when prompted
5. You'll be automatically logged in with an anonymous username

**Note:** Only @tamu.edu email addresses are allowed.

---

### 2. Understanding Your Profile

After logging in, you'll see:
- **Display Name:** Random anonymous name (e.g., "Anonymous Raccoon")
- **Avatar:** Your Google profile picture (stripped for privacy)
- **Email:** Your TAMU email (visible only to you)

---

## Using the App

### Viewing Nearby Messages

1. **Allow location access** when prompted by your browser
2. Your location is used to find messages within **500 meters**
3. Messages appear in a feed, ordered by distance (closest first)
4. Each message shows:
   - Message content
   - Sender's anonymous username
   - Distance from you (e.g., "150m away")
   - Time sent

### Sending a Message

1. Type your message in the text box
2. Click **"Send"**
3. Your message is tagged with your **current location**
4. Other users within 500m will see your message

**Important:** Your location is captured at the moment you send the message. If you move, your old messages stay at the original location.

---

## Key Concepts

### 500-Meter Radius

- All messages have a **fixed visibility radius of 500 meters**
- You can only see messages sent within 500m of your current location
- You cannot change this radius (it's a design feature for local conversations)

### Location Privacy

- Your exact coordinates are **never shown** to other users
- Only the **distance** (e.g., "200m away") is displayed
- Messages store location as a snapshot, not real-time tracking

### Anonymous Identities

- All usernames are anonymous (e.g., "Anonymous Aggie", "Anonymous Howdy")
- Your TAMU email is used for authentication only
- No personal information is displayed to other users

---

## Admin Features

If you're an admin user:
- You can see **all messages**, regardless of radius
- You have access to moderation tools
- You can delete inappropriate content

---

## Troubleshooting

### "Only TAMU email addresses allowed"
- Make sure you're using your @tamu.edu Google account
- Personal Gmail accounts won't work

### "No messages nearby"
- There may not be any messages within 500m
- Try moving to a busier area on campus
- Or be the first to send a message!

### Location not working
- Check browser permissions: Settings → Privacy → Location
- Make sure location services are enabled on your device
- Try refreshing the page

---

## Privacy & Safety

- Don't share personal information in messages
- Report inappropriate content to admins
- Remember: messages are visible to anyone within 500m
- Your account can be deleted at any time from your profile
---
# User Stories

## Feature 1: User Authentication & Profiles

| ID | User Story | SMART Acceptance Criteria |
|----|-----------|---------------------------|
| **US1.1** | As a user, I can sign up using email and password so I can have a personal account. | - Google OAuth integration working<br>- Only @tamu.edu emails accepted<br>- User record created in database<br>- Redirect to homepage after signup |
| **US1.2** | As a user, I can log in and log out securely. | - OAuth flow completes successfully<br>- Session persists across page loads<br>- Logout clears session<br>- Redirect to homepage after logout |
| **US1.3** | As a user, I can update my display name and profile picture. | - Display name editable via profile page<br>- Avatar URL stored in database<br>- Google profile images automatically stripped<br>- Changes reflected immediately |
| **US1.4** | As a user, I can delete my account. | - Delete button visible on profile<br>- Confirmation modal appears<br>- Soft delete using `deleted_at` timestamp<br>- User messages cascade deleted |

---

## Feature 2: Location Tracking

| ID | User Story | SMART Acceptance Criteria |
|----|-----------|---------------------------|
| **US2.1** | As a system, I store user's current location. | - ECEF coordinates (x, y, z) stored<br>- Location timestamp recorded<br>- Database fields: ecef_x, ecef_y, ecef_z, location_updated_at |
| **US2.2** | As a system, I update location when user moves. | - Location updates via JavaScript Geolocation API<br>- Coordinates converted from lat/lng to ECEF<br>- Update endpoint accessible<br>- Timestamp refreshed on each update |

---

## Feature 3: Messaging

| ID | User Story | SMART Acceptance Criteria |
|----|-----------|---------------------------|
| **US3.1** | As a user, I can send a text message. | - Message form with text input<br>- POST endpoint creates Message record<br>- Message associated with current user<br>- Confirmation flash message appears |
| **US3.2** | As a user, I can view a list of messages. | - GET endpoint returns messages<br>- Messages displayed in feed/list<br>- Ordered by distance (closest first)<br>- Pagination for large lists |
| **US3.3** | As a system, I store message metadata. | - Fields: body, created_at, ecef_x/y/z, user_id<br>- Foreign key to User<br>- NOT NULL constraints on required fields<br>- Timestamps auto-generated |
| **US3.4** | As a system, I calculate distance between user and messages. | - Euclidean distance formula: √[(x₂-x₁)² + (y₂-y₁)² + (z₂-z₁)²]<br>- Distance returned in meters<br>- RSpec tests pass with 0.01m tolerance |

---

## Feature 4: Radius-Based Filtering

| ID | User Story | SMART Acceptance Criteria |
|----|-----------|---------------------------|
| **US4.1** | As a user, I will have a visibility radius set (500m). | - Constant `VISIBILITY_RADIUS_METERS = 500`<br>- Default parameter in `within_radius` scope<br>- Cannot be configured by users |
| **US4.2** | As a user, I only see messages from users within that radius. | - SQL query filters by distance ≤ 500m<br>- Bounding box optimization for performance<br>- Messages outside radius excluded<br>- RSpec tests verify filtering |
| **US4.3** | As a system, I calculate distances using stored coordinates. | - ECEF coordinates from Message table<br>- No external API calls for distance<br>- Calculation in SQLite using POW and SQRT<br>- Indexed for query performance |

---

## Feature 5: Message Display

| ID | User Story | SMART Acceptance Criteria |
|----|-----------|---------------------------|
| **US5.1** | As a user, I see timestamp on each message. | - `created_at` displayed<br>- Formatted as relative time (e.g., "5 minutes ago")<br>- Tooltip shows exact timestamp |
| **US5.2** | As a user, I see sender's anonymous name. | - Display name from User model<br>- Format: "Anonymous [Animal]"<br>- No real names or emails shown |
| **US5.3** | As a user, I see distance to each message. | - Distance calculated via `distance_to` method<br>- Formatted: "150m away" or "0.5km away"<br>- Updates dynamically if user moves |
| **US5.4** | As a user, messages are ordered by proximity. | - SQL ORDER BY distance ASC<br>- Closest message appears first<br>- Distance included in SELECT for sorting |

---

## Feature 6: Admin Tools

| ID | User Story | SMART Acceptance Criteria |
|----|-----------|---------------------------|
| **US6.1** | As an admin, I have elevated privileges. | - `is_admin` boolean field<br>- Admin flag set in database<br>- Middleware checks admin status |
| **US6.2** | As an admin, I can view all messages. | - Radius filter bypassed for admins<br>- "View All" link visible only to admins<br>- Pagination for large datasets |
| **US6.3** | As an admin, I can moderate content. | - Delete button on messages (admin only)<br>- Ban user feature<br>- Audit log of admin actions |

---

## Model Descriptions

### User
**Purpose:** Authentication, profile, admin flag, and location tracking.

**Core Fields:**
- `email` :string (unique, indexed) - TAMU email for OAuth
- `name` :string - Full name from Google
- `display_name` :string - Anonymous username
- `avatar_url` :string - Profile picture URL
- `provider` :string - OAuth provider (google_oauth2)
- `uid` :string - Google user ID
- `is_admin` :boolean - Admin privileges
- `deleted_at` :datetime - Soft delete timestamp

**Associations:**
- `has_many :messages, dependent: :destroy`

**Validations:**
- Email must match `@tamu.edu` domain

---

### Message
**Purpose:** Chat messages with location snapshot and metadata.

**Core Fields:**
- `body` :text - Message content
- `ecef_x` :float - X coordinate in ECEF (meters)
- `ecef_y` :float - Y coordinate in ECEF (meters)
- `ecef_z` :float - Z coordinate in ECEF (meters)

**Associations:**
- `belongs_to :user`

**Validations:**
- Body, ecef_x, ecef_y, ecef_z must be present

**Methods:**
- `distance_to(x, y, z)` - Calculate distance to point
- `within_radius(x, y, z, radius=500)` - Find nearby messages
---
## Team

**Course:** CSCE 606 - Software Engineering  
**Semester:** Fall 2024  
**Institution:** Texas A&M University

---

## License

This project is part of an academic course assignment.