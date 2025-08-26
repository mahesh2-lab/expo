# InterviewPro AI: Modern SaaS Platform Design

## Design System

### Color Palette
- **Primary**: #4F46E5 (Indigo)
- **Secondary**: #10B981 (Emerald)
- **Accent**: #F59E0B (Amber)
- **Neutral**: 
  - #FFFFFF (White)
  - #F3F4F6 (Light Gray)
  - #9CA3AF (Medium Gray)
  - #1F2937 (Dark Gray)
  - #111827 (Near Black)
- **Feedback Colors**:
  - Success: #10B981 (Emerald)
  - Warning: #F59E0B (Amber)
  - Error: #EF4444 (Red)
  - Info: #3B82F6 (Blue)

### Typography
- **Primary Font**: Inter (Sans-serif)
- **Heading Sizes**:
  - H1: 36px/2.25rem (mobile: 28px/1.75rem)
  - H2: 30px/1.875rem (mobile: 24px/1.5rem)
  - H3: 24px/1.5rem (mobile: 20px/1.25rem)
  - H4: 20px/1.25rem (mobile: 18px/1.125rem)
- **Body Text**: 16px/1rem (mobile: 14px/0.875rem)
- **Small Text**: 14px/0.875rem (mobile: 12px/0.75rem)

### Spacing System
- Base unit: 4px
- Spacing scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, 96px

### UI Components
- **Buttons**:
  - Primary: Filled indigo with white text
  - Secondary: Outlined indigo with indigo text
  - Tertiary: Text-only indigo
  - Disabled: Light gray with medium gray text
- **Cards**: White background with subtle shadow, 8px border radius
- **Inputs**: Light gray background, 6px border radius, indigo focus state
- **Avatars**: Circle for users, rounded square for AI
- **Progress Indicators**: Emerald for primary progress, amber for achievements

## Mockups

### 1. Landing Page

#### Hero Section
- **Headline**: "Master Your Interviews with AI-Powered Practice"
- **Subheadline**: "Upload your resume, select a job, and practice with our AI interviewer to get personalized feedback and improve your skills."
- **CTA Button**: "Start Free Interview" (Primary)
- **Secondary CTA**: "See How It Works" (Secondary)
- **Visual**: Split screen with illustration of a person talking to an AI interviewer on a laptop/mobile device
- **Trust Indicators**: "Used by 10,000+ job seekers" with logos of recognizable companies/universities

#### Value Proposition Section
- Three-column layout (stacks to single column on mobile):
  1. **Icon + Heading**: "Personalized Questions"
     **Text**: "AI analyzes your resume and job description to create tailored interview questions."
  2. **Icon + Heading**: "Real-time Feedback"
     **Text**: "Get instant analysis of your answers with actionable improvement tips."
  3. **Icon + Heading**: "Track Progress"
     **Text**: "Monitor your improvement over time with detailed performance metrics."

#### How It Works Section
- Four-step process with numbers and illustrations:
  1. **Upload Resume**: "Upload your resume or LinkedIn profile"
  2. **Select Job**: "Choose a job description or paste one from a listing"
  3. **Practice Interview**: "Complete a mock interview with our AI interviewer"
  4. **Get Feedback**: "Receive detailed feedback and improvement suggestions"

#### Testimonials Section
- Carousel of user testimonials with photos, names, and job titles
- Success metrics: "93% of users report improved interview confidence"

#### Pricing Section
- Three-tier pricing cards:
  1. **Free**: Basic features, limited interviews
  2. **Pro**: $19/month, unlimited interviews, advanced feedback
  3. **Enterprise**: Custom pricing, team management, analytics

#### Footer
- Links to About, Privacy, Terms, Contact
- Social media icons
- Newsletter signup

### 2. User Dashboard

#### Header
- Logo (left)
- Navigation: Dashboard, Interviews, Resume, Job Descriptions, Reports
- User profile dropdown (right)

#### Welcome Section
- Personalized greeting: "Welcome back, [Name]"
- Quick stats: Interviews completed, average score, streak days
- "Continue where you left off" card with last interview session

#### Main Dashboard Widgets (Grid Layout)
1. **Resume & Job Widget**:
   - Resume status with thumbnail
   - Current job description with match percentage
   - Quick action buttons: "Update Resume", "Change Job"

2. **Interview Progress Widget**:
   - Circular progress chart showing overall improvement
   - Key metrics: Communication, Technical Knowledge, Problem-Solving
   - "Start New Interview" button

3. **Recent Feedback Widget**:
   - Latest interview score with date
   - Top 3 strengths and areas for improvement
   - "View Full Report" link

4. **Practice Streak Widget**:
   - Calendar heatmap showing activity
   - Current streak counter
   - "Keep your streak" reminder

5. **Recommended Practice Widget**:
   - AI-suggested interview types based on performance
   - Skill-building exercises
   - "Try This Next" button

#### Mobile Dashboard
- Stacked card layout
- Swipeable widgets
- Simplified metrics
- Prominent "New Interview" FAB (Floating Action Button)

### 3. Resume + Job Description Input Screen

#### Resume Upload Section
- Drag-and-drop area with cloud icon
- "Upload Resume (PDF, DOCX, TXT)" text
- Alternative options:
  - "Import from LinkedIn" button
  - "Use Previous Resume" dropdown
  - "Create New Resume" link

#### Resume Preview
- Document thumbnail with filename
- Parsed information preview:
  - Skills (tags)
  - Experience (timeline)
  - Education (list)
- "Edit Parsed Data" option

#### Job Description Section
- Three tabs:
  1. **Paste JD**: Text area with placeholder "Paste job description here"
  2. **Import JD**: Search bar for job sites (LinkedIn, Indeed, Glassdoor)
  3. **Templates**: Categorized job templates by industry/role

#### Job Description Analysis
- Key requirements highlighted
- Skills match visualization (your skills vs. job requirements)
- "Optimize Resume for This Job" suggestion

#### Action Buttons
- "Save and Continue" (Primary)
- "Skip for Now" (Tertiary)

### 4. Mock Interview Screen

#### Interview Setup Modal
- Interview type selection (Technical, Behavioral, HR, Case Study)
- Difficulty level (Beginner, Intermediate, Expert)
- Duration setting (15, 30, 45 minutes)
- Mode selection (Text, Voice, Video)
- "Start Interview" button

#### Interview Interface (Text Mode)
- AI interviewer avatar and name at top
- Chat-style interface:
  - AI questions in left-aligned bubbles
  - User answers in right-aligned bubbles
- Current question prominently displayed
- Text input area with "Send" button
- Interview progress bar
- Timer showing elapsed/remaining time
- Note-taking panel (collapsible)
- "End Interview" button

#### Interview Interface (Voice/Video Mode)
- AI interviewer video/avatar (top half)
- User video feed (bottom half, can be minimized)
- Current question displayed as caption
- Audio waveform visualization
- Recording indicator
- Controls: Mute, Camera toggle, End
- Same progress elements as text mode

#### Post-Question Feedback (Optional)
- Quick feedback after each answer (collapsible)
- Confidence score
- Key points covered/missed
- "Next Question" button

### 5. Feedback Report Screen

#### Report Header
- Interview type and date
- Overall score (0-100) with visual gauge
- Time taken and questions answered
- Share/Export options

#### Performance Summary
- Radar chart showing scores across categories:
  - Communication
  - Technical Knowledge
  - Problem-Solving
  - Confidence
  - Relevance
- Comparison to previous interviews (trend line)

#### Question-by-Question Analysis
- Expandable sections for each question
- Your answer (with option to play audio/video)
- Strengths highlighted in green
- Areas for improvement highlighted in amber
- STAR method evaluation for each answer
- Sample "ideal answer" for comparison

#### Key Insights
- AI-generated bullet points on overall performance
- Specific actionable recommendations
- Suggested resources for improvement

#### Next Steps
- "Practice Again" button
- "Focus on [Weakness]" targeted practice
- "Share with Mentor" option

### 6. Job Description Template Library

#### Search and Filter
- Search bar: "Search by role, skill, or company"
- Filter pills: Industry, Experience Level, Job Type
- Sort options: Popularity, Relevance, Date Added

#### Template Grid
- Cards for each template with:
  - Job title
  - Company type
  - Difficulty level (1-5 stars)
  - Preview snippet
  - "Use Template" button

#### Template Detail Modal
- Full job description text
- Key requirements highlighted
- Skills needed (tags)
- "Use This Template" button
- "Customize Template" option

#### Recently Used
- Horizontal scrolling list of recently used templates
- Quick access to frequently used templates

### 7. Admin Panel

#### Admin Dashboard
- User statistics:
  - Total users
  - Active users (daily/weekly/monthly)
  - Interview completions
  - Average scores
- Revenue metrics
- System health indicators

#### User Management
- User table with:
  - Name
  - Email
  - Subscription type
  - Activity level
  - Actions (View, Edit, Delete)
- Search and filter options
- Bulk actions

#### Content Management
- Job template editor
- Question bank management
- Feedback template customization
- AI training data review

#### Subscription Management
- Subscription plans editor
- Coupon code generation
- Invoice history
- Payment processor integration

#### Analytics
- Usage patterns visualization
- Retention metrics
- Feature popularity
- Performance by user segment

### 8. Pricing Page

#### Pricing Header
- "Choose the Right Plan for Your Interview Success"
- "All plans include core features and a 7-day free trial"
- Toggle: Monthly/Annual (save 20%)

#### Pricing Cards
1. **Free Plan**:
   - $0/month
   - 3 mock interviews
   - Basic feedback
   - Resume parsing
   - Limited templates
   - "Get Started" button

2. **Pro Plan** (Highlighted):
   - $19/month
   - Unlimited interviews
   - Advanced feedback reports
   - All interview modes
   - All job templates
   - Progress tracking
   - "Start Free Trial" button

3. **Enterprise Plan**:
   - Custom pricing
   - Team management
   - Custom templates
   - Analytics dashboard
   - Dedicated support
   - White labeling options
   - "Contact Sales" button

#### Feature Comparison Table
- Detailed breakdown of all features by plan
- Checkmarks for included features
- Tooltips for feature explanations

#### FAQ Section
- Common questions about pricing and features
- Expandable answers

## Mobile-First Considerations

### Responsive Design Principles
- Fluid layouts that adapt to any screen size
- Touch-friendly UI elements (minimum 44x44px touch targets)
- Bottom navigation bar on mobile
- Collapsible sections to preserve vertical space
- Reduced visual elements on smaller screens

### Mobile-Specific Features
- Voice input option for text fields
- Simplified interview UI for small screens
- Offline mode for interview preparation
- Push notifications for reminders and streaks
- Optimized data usage for video interviews

### Performance Optimization
- Lazy loading of images and heavy content
- Reduced animations on low-power devices
- Efficient caching of job templates and resources
- Progressive loading of feedback reports

## Technical Implementation Notes

### Frontend
- Next.js + React for frontend
- Tailwind CSS for styling
- Framer Motion for animations
- React Query for data fetching
- Zustand for state management

### Backend
- Node.js/Express API
- PostgreSQL for structured data
- MongoDB for unstructured data (interview transcripts)
- Redis for caching

### AI Components
- GPT-4/Claude for Q&A and feedback
- Whisper for speech-to-text
- ElevenLabs for AI voice
- spaCy for resume parsing
- Custom NLP models for job description analysis

### Integration Points
- OAuth for social login
- Stripe for payment processing
- SendGrid for email notifications
- JobSpy/APIs for job listings
- AWS S3 for file storage

## Accessibility Considerations

- WCAG 2.1 AA compliance throughout
- Keyboard navigation support
- Screen reader compatibility
- Color contrast ratios meeting standards
- Alternative text for all images
- Captions for video content
- Voice control options
- Adjustable text size
- Dark mode support

