# Design Guidelines: HTML5 Gaming Platform

## Design Approach

**Reference-Based Strategy**: Drawing inspiration from modern gaming platforms (Steam, Epic Games Store, Riot Games) combined with premium lootbox experiences (CS:GO, Valorant) and community platforms (Discord, Twitch).

**Core Principles**:
- **Excitement & Energy**: Visual design should evoke gaming excitement through bold contrasts, vibrant accents, and dynamic layouts
- **Premium Feel**: Lootbox and case opening experiences must feel high-value and rewarding
- **Clear Hierarchy**: With many games and features, information architecture must be crystal clear
- **Community-Focused**: Leaderboards, profiles, and social elements should feel prominent and engaging

## Typography

**Font Stack**:
- **Primary**: Inter (via Google Fonts) - Clean, modern, excellent readability
- **Accent/Headers**: Rajdhani (via Google Fonts) - Gaming-inspired, bold, energetic for titles and CTAs

**Hierarchy**:
- **Hero/Page Titles**: text-5xl md:text-7xl font-bold (Rajdhani)
- **Section Headers**: text-3xl md:text-4xl font-bold (Rajdhani)
- **Card Titles/Game Names**: text-xl font-semibold (Inter)
- **Body Text**: text-base leading-relaxed (Inter)
- **UI Labels/Stats**: text-sm font-medium uppercase tracking-wide (Inter)

## Layout System

**Spacing Units**: Tailwind units of **2, 4, 6, 8, 12, 16** for consistent rhythm
- Component padding: p-4 to p-8
- Section spacing: py-12 md:py-16
- Card gaps: gap-4 to gap-6
- Micro-spacing: space-y-2 to space-y-4

**Container Strategy**:
- Full-width sections with inner max-w-7xl for content
- Tight content areas: max-w-4xl for forms, profiles
- Game grids: Grid-based with responsive columns

## Component Library & Page Structure

### Landing/Authentication Page
- **Hero Section** (80vh): Full-screen welcome with large hero image showing vibrant gaming montage, overlaid with blurred-background CTA buttons ("Boshlash" / "Kirish"). Hero should feature animated gradient overlays and particle effects
- **Featured Games Preview**: 3-column grid showcasing popular games with hover lift effects
- **Features Section**: 2-column layout highlighting platform benefits (100+ games, achievements, lootboxes, leaderboards)
- **CTA Footer**: Strong conversion-focused section with registration prompt

### Main Dashboard (Post-Login)
**Top Navigation Bar**:
- Horizontal layout with logo left, search center, user profile/balance right
- Quick stats display: virtual balance with coin icon, level badge, notification bell
- Sticky position with backdrop blur

**Sidebar Navigation** (Desktop):
- Fixed left sidebar (w-64) with icon + label menu items
- Categories: Home, Browse Games, My Profile, Leaderboards, Case Opening, Settings
- Active state with accent border-left indicator

**Hero Banner**:
- Large promotional carousel showcasing featured games or special cases
- Full-width with rounded corners, 16:9 aspect ratio images
- Overlay text with blurred-background buttons for quick actions

**Game Library Grid**:
- Responsive grid: grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5
- Each game card: Thumbnail image, game title, play count, rating stars, quick-play button
- Hover state: Slight scale transform, shadow elevation, "Play Now" overlay appears

**Category Filters**:
- Horizontal pill navigation above grid
- Active filter with solid background, others outlined
- Categories: All, Popular, New, Action, Puzzle, Arcade, Strategy

### User Profile Page
**Profile Header**:
- Large banner with avatar, username, level badge, join date
- Stats row: Total Games Played, Hours Played, Achievements Unlocked, Rank
- Edit Profile button (for own profile)

**Tabbed Content**:
- Tabs: Recent Games, Achievements, Statistics, Inventory (from cases)
- Tab panels with appropriate data visualizations

**Achievement Showcase**:
- Grid layout of achievement badges
- Locked achievements shown in grayscale with lock icon
- Tooltip on hover showing achievement description

### Case Opening Page
**Case Gallery**:
- Featured cases in hero section with 3D-style presentation
- Grid of available cases below with rarity indicators
- Each case card: Image, name, price (virtual/real), "Open" button, contents preview

**Opening Animation Area**:
- Full-screen modal overlay when opening
- Animated reel/slot machine style reveal
- Confetti/particle effects on valuable item drops
- Item reveal card with rarity glow effect

**Inventory Display**:
- Recent items carousel at top
- Full inventory grid with filters by type/rarity

### Leaderboards Page
**Leaderboard Tabs**:
- Global, Weekly, Friends, By Game
- Top 3 podium display with large medals/trophies
- Table layout for ranks 4+ with: Rank, Avatar, Username, Score, Trend arrow

**Personal Stats Panel**:
- Sticky side panel showing user's current rank and nearby players
- "Your Progress" section with rank change indicators

### Admin Panel
**Dashboard Overview**:
- Grid of stat cards: Total Users, Active Games, Cases Opened Today, Revenue
- Charts: Line graph for daily active users, bar chart for popular games

**Management Tables**:
- Data tables with: Search, filters, sort, pagination
- Action buttons: Edit (pencil icon), Delete (trash icon), View (eye icon)
- Inline editing where appropriate

**Game Upload Form**:
- Drag-and-drop zone for game files
- Fields: Name, description, category, thumbnail upload, iframe URL
- Preview pane showing how game will appear

## Core UI Components

**Buttons**:
- Primary: Solid fill, bold text, rounded-lg, shadow-md, uppercase text-sm
- Secondary: Outlined, hover fills
- Ghost: No background, hover subtle fill
- Icon buttons: Square/rounded-full for actions

**Cards**:
- Consistent rounded-xl borders
- Shadow-lg on hover for interactive cards
- Padding: p-4 to p-6
- Image thumbnails with aspect-ratio-video or aspect-ratio-square

**Modals/Overlays**:
- Backdrop blur with semi-transparent overlay
- Centered content with max-w-2xl
- Close button (X) in top-right
- Smooth fade-in animation

**Forms**:
- Input fields: rounded-md border with focus ring
- Labels: text-sm font-medium mb-2
- Consistent spacing: space-y-4 between fields
- Error states: red border + error message below

**Progress Indicators**:
- Level progress bars with gradient fill
- Loading spinners for async operations
- Skeleton loaders for game cards while loading

## Images

**Hero Section**: Large banner image (1920x800px) showing diverse HTML5 games in action - colorful, energetic montage of various game genres (racing, puzzle, action) with slight overlay gradient for text readability

**Game Thumbnails**: Square or 16:9 aspect ratio screenshots of actual gameplay (400x400px or 640x360px). Each game needs compelling action shot

**Case Opening**: 3D-rendered lootbox images with glossy finishes, rarity color coding (512x512px). Premium cases should have particle effects or glow

**Profile Banners**: Wide format background images (1200x300px) for user customization, abstract gaming themes or achievement showcases

**Achievement Badges**: Circular or shield-shaped icons (128x128px) with distinct designs for each achievement type

**Admin Panel**: No decorative images, focus on data visualization and charts

## Animations

Use sparingly and purposefully:
- Lootbox opening: Dramatic reel animation with sound effects reference
- Card hover: Subtle transform scale(1.05) with transition-all duration-200
- Page transitions: Fade content, no heavy animations
- Success states: Confetti burst for achievements/rare drops
- Loading states: Smooth skeleton pulse for content loading

---

This gaming platform should feel **modern, exciting, and premium** while maintaining excellent usability across all features. The design creates clear distinction between casual browsing, intense gaming moments, and high-stakes case opening experiences.