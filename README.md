# LifeSync - Comprehensive Life Management PWA

A beautiful, feature-rich Progressive Web App for managing every aspect of your life in one place. Track tasks, fitness, nutrition, habits, goals, and journaling with an elegant Apple + Notion-inspired interface.

## Features

### Core Modules
- **Checklist**: Manage daily tasks with priority levels, due dates, and descriptions
- **Gym**: Log workouts, track exercises, monitor calories burned, and view fitness statistics
- **Diet**: Track meals and nutrition with detailed macro breakdowns (protein, carbs, fat)
- **Habits**: Build daily habits with color-coded tracking and progress visualization
- **Goals**: Set and track personal goals with progress indicators and category organization
- **Journal**: Write daily journal entries with mood tracking and tagging

### Advanced Features
- **Habit Heatmap**: Visualize your habit streaks with a GitHub-style heatmap
- **Search**: Universal search across all your data (tasks, habits, meals, goals, entries)
- **Achievements & Badges**: Earn badges for milestones and consistent habits
- **Analytics**: View statistics and trends for fitness, nutrition, and habits
- **Offline Support**: PWA with offline capability and automatic sync
- **Dark/Light Mode**: Full theme support with system preferences
- **Cross-Device Sync**: Real-time sync across devices with Supabase Realtime

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS with glassmorphism effects
- **Components**: shadcn/ui with Radix UI
- **Animation**: Framer Motion
- **Charts**: Recharts for data visualization
- **Database**: Supabase PostgreSQL with Row Level Security
- **Auth**: Supabase Email/Password authentication
- **Icons**: Lucide React

## Getting Started

### Prerequisites
- Node.js 18+ and pnpm
- Supabase project with authentication enabled

### Installation

1. Clone and install dependencies:
```bash
git clone <repository>
cd lifesync
pnpm install
```

2. Set up environment variables in `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
NEXT_PUBLIC_DEV_SUPABASE_REDIRECT_URL=http://localhost:3000/auth/callback
```

3. Run the development server:
```bash
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

### Sign Up
Create an account with email and password. A profile is automatically created via database trigger.

## Database Schema

### Tables
- **profiles**: User metadata (name, avatar, theme preference)
- **tasks**: Daily checklist items with status and priority
- **habits**: Daily habit definitions
- **habit_streaks**: Daily habit completion tracking
- **workouts**: Workout sessions with duration and calories
- **workout_exercises**: Individual exercises within workouts
- **meals**: Meal logging with nutrition info
- **foods**: Food database with nutrition reference
- **goals**: Personal goals with progress tracking
- **journal_entries**: Daily journal entries with mood
- **achievements**: User badges and achievements

All tables have Row Level Security (RLS) policies ensuring users can only access their own data.

## Project Structure

```
app/
  dashboard/
    page.tsx              # Main dashboard
    checklist/page.tsx    # Tasks module
    gym/page.tsx          # Workouts module
    diet/page.tsx         # Nutrition module
    habits/page.tsx       # Habits module
    goals/page.tsx        # Goals module
    journal/page.tsx      # Journal module
  auth/
    login/page.tsx        # Login page
    sign-up/page.tsx      # Registration
    callback/route.ts     # OAuth callback
  layout.tsx              # Root layout
  globals.css             # Global styles

components/
  layout/                 # Layout components (nav, header, footer)
  modules/
    checklist/            # Task components
    gym/                  # Workout components
    diet/                 # Nutrition components
    habits/               # Habit components
    goals/                # Goal components
    journal/              # Journal components
    search/               # Search overlay
    achievements/         # Badges display
  providers/              # Context and providers (PWA)
  ui/                     # shadcn UI components

lib/
  supabase/
    client.ts             # Browser client
    server.ts             # Server client
    proxy.ts              # Middleware proxy
  achievements.ts         # Badge system logic

public/
  manifest.json           # PWA manifest
  sw.js                   # Service worker
```

## Features & Usage

### Dashboard
The main hub showing quick stats (tasks completed, workouts this week, daily nutrition, active habits) and recent activity across all modules.

### Checklist
Create, update, and track tasks with:
- Priority levels (low, medium, high)
- Due dates for deadline tracking
- Description for task details
- Status tracking (pending, in-progress, completed)

### Gym
Log and track fitness with:
- Workout name and duration
- Calorie tracking
- Exercise logging with sets, reps, and weight
- Weekly statistics

### Diet
Track nutrition comprehensively:
- Add meals by type (breakfast, lunch, dinner, snacks)
- Auto-calculate daily macros (protein, carbs, fat)
- Food database for quick meal entry
- Daily calorie and macro summary

### Habits
Build consistent habits:
- Define daily habits with target times
- Color-coded tracking for visual feedback
- Habit streaks with heatmap visualization
- Progress indicators

### Goals
Set and achieve personal goals:
- Create goals with target values and deadlines
- Track progress with automatic percentage calculation
- Categorize goals (health, fitness, learning, personal)
- Status tracking (active, completed, archived)

### Journal
Reflect and track mood:
- Write daily entries with optional titles
- Mood tracking (happy, neutral, sad, etc.)
- Tag entries for easy searching
- View past entries with date filtering

### Search
Universal search across all modules with:
- Real-time search results
- Quick filtering by data type
- Keyboard shortcut (Cmd/Ctrl + K)

### Achievements
Earn badges for:
- First task completed
- 7-day habit streak
- 30-day habit streak
- 5 workouts in a week
- 10 journal entries
- Goal completion

## Customization

### Theme
Change theme in dashboard settings or toggle dark/light mode. Preferences saved to profile.

### Habits & Goals
All modules are fully customizable:
- Create habits matching your routine
- Set personal goals with meaningful categories
- Organize tasks by priority

## PWA Features

LifeSync works as a Progressive Web App:
- **Install**: Add to home screen on mobile and desktop
- **Offline**: Core features work offline with service worker
- **Sync**: Automatic sync when connection restored
- **Fast**: Optimized performance with React Compiler and Turbopack

## Performance

Optimizations include:
- React Compiler (automatic optimization)
- Turbopack for faster builds
- Code splitting by route
- Image optimization
- CSS minification
- Strategic component revalidation

## Accessibility

- WCAG 2.1 Level AA compliance
- Semantic HTML
- ARIA labels and roles
- Keyboard navigation support
- Color contrast ratios

## Security

- End-to-end encryption with Supabase Auth
- Row Level Security on all tables
- Input validation and sanitization
- HTTPS enforcement
- No sensitive data stored locally
- Security headers configured

## Deployment

### Vercel (Recommended)
1. Connect GitHub repository to Vercel
2. Add environment variables in project settings
3. Deploy with one click

### Docker
```bash
docker build -t lifesync .
docker run -p 3000:3000 lifesync
```

### Self-hosted
```bash
pnpm build
pnpm start
```

## Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For issues, feature requests, or questions:
- Open an issue on GitHub
- Check documentation
- Contact support

## Roadmap

- Social sharing of achievements
- Integration with fitness trackers (Strava, Apple Health)
- AI-powered insights and recommendations
- Team/family sharing features
- Advanced analytics dashboard
- Mobile app (React Native)
- Browser extensions

---

Built with ❤️ by the LifeSync team
