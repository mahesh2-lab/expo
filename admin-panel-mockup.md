# InterviewPro AI - Admin Panel

```
┌─────────────────────────────────────────────────────────────────────────┐
│ ┌─────────┐                                                   ┌─────┐   │
│ │INTERVIEW│  Dashboard  Users  Content  Subscriptions  Analytics  │ JD ▼│   │
│ │PRO AI   │                                                   └─────┘   │
│ └─────────┘                                                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Admin Dashboard                                                       │
│  ───────────────                                                       │
│  Welcome back, Admin. Here's an overview of your platform.              │
│                                                                         │
│  ┌───────────────────────┐  ┌───────────────────────┐  ┌───────────────────────┐ │
│  │                       │  │                       │  │                       │ │
│  │  Total Users          │  │  Active Users         │  │  Interviews           │ │
│  │                       │  │                       │  │                       │ │
│  │  12,458               │  │  4,872                │  │  28,935               │ │
│  │  ▲ 15% this month     │  │  ▲ 8% this week       │  │  ▲ 23% this month     │ │
│  │                       │  │                       │  │                       │ │
│  │  [CHART: User growth] │  │  [CHART: Daily active]│  │  [CHART: Interviews]  │ │
│  │                       │  │                       │  │                       │ │
│  └───────────────────────┘  └───────────────────────┘  └───────────────────────┘ │
│                                                                         │
│  ┌───────────────────────┐  ┌───────────────────────┐  ┌───────────────────────┐ │
│  │                       │  │                       │  │                       │ │
│  │  Revenue              │  │  Conversion Rate      │  │  System Health        │ │
│  │                       │  │                       │  │                       │ │
│  │  $48,250              │  │  12.8%                │  │  99.98%               │ │
│  │  ▲ 18% this month     │  │  ▲ 2.3% this month    │  │  ▲ 0.1% this week     │ │
│  │                       │  │                       │  │                       │ │
│  │  [CHART: Revenue]     │  │  [CHART: Conversion]  │  │  [CHART: Uptime]      │ │
│  │                       │  │                       │  │                       │ │
│  └───────────────────────┘  └───────────────────────┘  └───────────────────────┘ │
│                                                                         │
│  Recent Activity                                                       │
│  ───────────────                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  Date       | User           | Action                | Details    │  │
│  │  ─────────────────────────────────────────────────────────────────  │  │
│  │  2025-05-24 | jessica@ex.com | Completed Interview   | Technical  │  │
│  │  2025-05-24 | michael@ex.com | Upgraded to Pro       | $19/month  │  │
│  │  2025-05-24 | sarah@ex.com   | Updated Resume        | Software E.│  │
│  │  2025-05-24 | david@ex.com   | Completed Interview   | Behavioral │  │
│  │  2025-05-23 | emma@ex.com    | Shared Report         | Via email  │  │
│  │  2025-05-23 | john@ex.com    | Started Trial         | Pro plan   │  │
│  │  2025-05-23 | lisa@ex.com    | Completed Interview   | HR         │  │
│  │                                                                   │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │                                                             │  │  │
│  │  │                       View All Activity                     │  │  │
│  │  │                                                             │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## User Management Screen

```
┌─────────────────────────────────────────────────────────────────────────┐
│ ┌─────────┐                                                   ┌─────┐   │
│ │INTERVIEW│  Dashboard  Users  Content  Subscriptions  Analytics  │ JD ▼│   │
│ │PRO AI   │                                                   └─────┘   │
│ └─────────┘                                                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  User Management                                                       │
│  ───────────────                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │                                                             │  │  │
│  │  │  Search users by name or email                              │  │  │
│  │  │                                                             │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  │                                                                   │  │
│  │  Filter by:                                                      │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐             │  │
│  │  │          │ │          │ │          │ │          │             │  │
│  │  │ All      │ │ Free     │ │ Pro      │ │ Enterprise│             │  │
│  │  │          │ │          │ │          │ │          │             │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘             │  │
│  │                                                                   │  │
│  │  ┌─────────────────┐                                             │  │
│  │  │                 │                                             │  │
│  │  │  Add New User   │                                             │  │
│  │  │                 │                                             │  │
│  │  └─────────────────┘                                             │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  Name         | Email            | Plan      | Status   | Actions │  │
│  │  ─────────────────────────────────────────────────────────────────  │  │
│  │  Jessica Davis | jessica@ex.com  | Pro       | Active   | ••• ▼   │  │
│  │  Michael Smith | michael@ex.com  | Pro       | Active   | ••• ▼   │  │
│  │  Sarah Johnson | sarah@ex.com    | Free      | Active   | ••• ▼   │  │
│  │  David Wilson  | david@ex.com    | Enterprise| Active   | ••• ▼   │  │
│  │  Emma Brown    | emma@ex.com     | Pro       | Active   | ••• ▼   │  │
│  │  John Miller   | john@ex.com     | Pro Trial | Active   | ••• ▼   │  │
│  │  Lisa Garcia   | lisa@ex.com     | Free      | Inactive | ••• ▼   │  │
│  │  Robert Lee    | robert@ex.com   | Free      | Active   | ••• ▼   │  │
│  │  Amanda White  | amanda@ex.com   | Pro       | Active   | ••• ▼   │  │
│  │  Thomas Brown  | thomas@ex.com   | Free      | Inactive | ••• ▼   │  │
│  │                                                                   │  │
│  │  Showing 1-10 of 12,458 users                                    │  │
│  │                                                                   │  │
│  │  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────────┐ │  │
│  │  │       │ │       │ │       │ │       │ │       │ │           │ │  │
│  │  │   <<  │ │   <   │ │   1   │ │   2   │ │   3   │ │   ...  >  │ │  │
│  │  │       │ │       │ │       │ │       │ │       │ │           │ │  │
│  │  └───────┘ └───────┘ └───────┘ └───────┘ └───────┘ └───────────┘ │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Content Management Screen

```
┌─────────────────────────────────────────────────────────────────────────┐
│ ┌─────────┐                                                   ┌─────┐   │
│ │INTERVIEW│  Dashboard  Users  Content  Subscriptions  Analytics  │ JD ▼│   │
│ │PRO AI   │                                                   └─────┘   │
│ └─────────┘                                                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Content Management                                                    │
│  ─────────────────                                                     │
│                                                                         │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐│
│  │               │ │               │ │               │ │               ││
│  │ Job Templates │ │Question Bank  │ │Feedback Templates│ │AI Training   ││
│  │               │ │               │ │               │ │               ││
│  └───────────────┘ └───────────────┘ └───────────────┘ └───────────────┘│
│  ▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔                                                       │
│                                                                         │
│  Job Templates                                                         │
│  ─────────────                                                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │                                                             │  │  │
│  │  │  Search templates                                           │  │  │
│  │  │                                                             │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  │                                                                   │  │
│  │  ┌─────────────────┐                                             │  │
│  │  │                 │                                             │  │
│  │  │  Add Template   │                                             │  │
│  │  │                 │                                             │  │
│  │  └─────────────────┘                                             │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  Title           | Category | Level    | Usage    | Actions      │  │
│  │  ─────────────────────────────────────────────────────────────────  │  │
│  │  Software Engineer | Tech     | Mid      | 2,458    | Edit Delete │  │
│  │  Frontend Developer| Tech     | Entry    | 1,872    | Edit Delete │  │
│  │  Backend Developer | Tech     | Mid      | 1,654    | Edit Delete │  │
│  │  Data Scientist    | Tech     | Senior   | 1,245    | Edit Delete │  │
│  │  DevOps Engineer   | Tech     | Mid      | 987      | Edit Delete │  │
│  │  Product Manager   | Tech     | Senior   | 876      | Edit Delete │  │
│  │  UX/UI Designer    | Design   | Mid      | 754      | Edit Delete │  │
│  │  Marketing Manager | Marketing| Senior   | 543      | Edit Delete │  │
│  │  Financial Analyst | Finance  | Mid      | 432      | Edit Delete │  │
│  │  HR Manager        | HR       | Senior   | 321      | Edit Delete │  │
│  │                                                                   │  │
│  │  Showing 1-10 of 124 templates                                   │  │
│  │                                                                   │  │
│  │  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────────┐ │  │
│  │  │       │ │       │ │       │ │       │ │       │ │           │ │  │
│  │  │   <<  │ │   <   │ │   1   │ │   2   │ │   3   │ │   ...  >  │ │  │
│  │  │       │ │       │ │       │ │       │ │       │ │           │ │  │
│  │  └───────┘ └───────┘ └───────┘ └───────┘ └───────┘ └───────────┘ │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Analytics Screen

```
┌─────────────────────────────────────────────────────────────────────────┐
│ ┌─────────┐                                                   ┌─────┐   │
│ │INTERVIEW│  Dashboard  Users  Content  Subscriptions  Analytics  │ JD ▼│   │
│ │PRO AI   │                                                   └─────┘   │
│ └─────────┘                                                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Analytics                                                             │
│  ─────────                                                             │
│                                                                         │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐│
│  │               │ │               │ │               │ │               ││
│  │ Usage         │ │ Retention     │ │ Revenue       │ │ Performance   ││
│  │               │ │               │ │               │ │               ││
│  └───────────────┘ └───────────────┘ └───────────────┘ └───────────────┘│
│  ▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔                                                       │
│                                                                         │
│  Usage Analytics                                                       │
│  ───────────────                                                       │
│                                                                         │
│  Date Range: ┌────────────────────┐                                    │
│              │                    │                                    │
│              │  Last 30 Days ▼    │                                    │
│              │                    │                                    │
│              └────────────────────┘                                    │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  Daily Active Users                                              │  │
│  │                                                                   │  │
│  │  ┌───────────────────────────────────────────────────────────┐   │  │
│  │  │                                                           │   │  │
│  │  │  [LINE CHART: Daily active users over time]               │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  └───────────────────────────────────────────────────────────┘   │  │
│  │                                                                   │  │
│  │  Average: 4,872 users/day                                        │  │
│  │  Peak: 5,234 users (May 20, 2025)                                │  │
│  │  Growth: +8% compared to previous period                         │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────┐  ┌───────────────────────┐                  │
│  │                       │  │                       │                  │
│  │  Interview Completions│  │  Feature Usage        │                  │
│  │                       │  │                       │                  │
│  │  Total: 28,935        │  │  1. Text Interviews   │                  │
│  │  Average: 964/day     │  │     68% of users      │                  │
│  │  Growth: +23%         │  │  2. Voice Interviews  │                  │
│  │                       │  │     42% of users      │                  │
│  │  [PIE CHART:          │  │  3. Resume Upload     │                  │
│  │   Interview types]    │  │     95% of users      │                  │
│  │                       │  │  4. Job Templates     │                  │
│  │  • Technical: 45%     │  │     78% of users      │                  │
│  │  • Behavioral: 32%    │  │  5. Feedback Reports  │                  │
│  │  • HR: 18%            │  │     89% of users      │                  │
│  │  • Case Study: 5%     │  │                       │                  │
│  │                       │  │  [BAR CHART: Feature  │                  │
│  │                       │  │   usage percentages]  │                  │
│  │                       │  │                       │                  │
│  └───────────────────────┘  └───────────────────────┘                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  User Engagement by Segment                                       │  │
│  │                                                                   │  │
│  │  ┌───────────────────────────────────────────────────────────┐   │  │
│  │  │                                                           │   │  │
│  │  │  [STACKED BAR CHART: Engagement metrics by user segment]  │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  │                                                           │   │  │
│  │  └───────────────────────────────────────────────────────────┘   │  │
│  │                                                                   │  │
│  │  Segments:                                                       │  │
│  │  • Job Seekers: 65% of users, 4.8 interviews/month               │  │
│  │  • Students: 22% of users, 3.2 interviews/month                  │  │
│  │  • Employed Professionals: 13% of users, 2.1 interviews/month    │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │                      Export Analytics                           │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Mobile Version (Dashboard)

```
┌───────────────────────┐
│ ┌─────┐  INTERVIEW    │
│ │LOGO │  PRO AI    ☰  │
│ └─────┘               │
├───────────────────────┤
│                       │
│  Admin Dashboard      │
│                       │
│  ┌───────────────────┐│
│  │                   ││
│  │  Total Users      ││
│  │                   ││
│  │  12,458           ││
│  │  ▲ 15% this month ││
│  │                   ││
│  │  [CHART: Growth]  ││
│  │                   ││
│  └───────────────────┘│
│                       │
│  ┌───────────────────┐│
│  │                   ││
│  │  Active Users     ││
│  │                   ││
│  │  4,872            ││
│  │  ▲ 8% this week   ││
│  │                   ││
│  │  [CHART: Active]  ││
│  │                   ││
│  └───────────────────┘│
│                       │
│  ┌───────────────────┐│
│  │                   ││
│  │  Revenue          ││
│  │                   ││
│  │  $48,250          ││
│  │  ▲ 18% this month ││
│  │                   ││
│  │  [CHART: Revenue] ││
│  │                   ││
│  └───────────────────┘│
│                       │
│  Recent Activity      │
│                       │
│  ┌───────────────────┐│
│  │ 05/24 jessica@... ││
│  │ Completed Interview││
│  └───────────────────┘│
│                       │
│  ┌───────────────────┐│
│  │ 05/24 michael@... ││
│  │ Upgraded to Pro   ││
│  └───────────────────┘│
│                       │
│  ┌───────────────────┐│
│  │ View All Activity ││
│  └───────────────────┘│
│                       │
└───────────────────────┘
```

## Design Notes

1. **Dashboard Overview**:
   - Clean grid layout with key metrics prominently displayed
   - Visual charts and graphs for quick data interpretation
   - Color-coded indicators for growth/decline
   - Recent activity feed for real-time monitoring
   - Mobile version prioritizes key metrics in a stacked layout

2. **User Management**:
   - Comprehensive search and filter options
   - Clear tabular data with sortable columns
   - Action menu for each user
   - Pagination for handling large user bases
   - Add user functionality prominently placed

3. **Content Management**:
   - Tab-based navigation between content types
   - Search and filter functionality
   - Clear display of usage statistics
   - Edit and delete actions for each content item
   - Add template button for quick content creation

4. **Analytics**:
   - Segmented by category (usage, retention, revenue, performance)
   - Date range selector for customizable time periods
   - Multiple visualization types (line charts, pie charts, bar charts)
   - Key metrics and insights highlighted below each chart
   - Export functionality for reporting purposes

5. **Mobile Adaptations**:
   - Stacked card layout for all screens
   - Simplified charts optimized for smaller screens
   - Reduced data density with focus on key metrics
   - Touch-friendly buttons and interactive elements
   - Collapsible sections for better navigation

6. **Visual Design Elements**:
   - Consistent card design with subtle shadows
   - Clear visual hierarchy with section headers
   - Data visualizations with appropriate colors for different metrics
   - Ample white space for readability
   - Consistent use of the design system colors and typography

7. **Interactive Elements**:
   - Dropdown menus for filters and actions
   - Sortable table headers
   - Pagination controls
   - Tab navigation
   - Export and action buttons

