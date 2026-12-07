# ML Pro Caption - Specification Document

## Project Overview
- **Project Name**: ML Pro Caption
- **Type**: Web Application (SaaS)
- **Core Functionality**: Intelligent product listing generator for Mercado Libre
- **Target Users**: Sellers on Mercado Libre who want optimized, professional product listings

## Technology Stack
- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS
- Supabase (Auth + Database + Storage)
- shadcn/ui
- lucide-react

## UI/UX Specification

### Color Palette
- **Background Primary**: #0a0a0f (Deep dark)
- **Background Secondary**: #12121a (Card background)
- **Background Tertiary**: #1a1a24 (Hover states)
- **Accent Primary**: #6366f1 (Indigo - main brand)
- **Accent Secondary**: #8b5cf6 (Violet)
- **Accent Gradient**: linear-gradient(135deg, #6366f1, #8b5cf6)
- **Text Primary**: #fafafa (White)
- **Text Secondary**: #a1a1aa (Gray)
- **Text Muted**: #71717a (Muted gray)
- **Success**: #22c55e (Green)
- **Warning**: #f59e0b (Amber)
- **Error**: #ef4444 (Red)
- **Border**: #27272a (Subtle borders)

### Typography
- **Font Family**: "Inter", system-ui, sans-serif
- **Headings**: Bold, tracking-tight
  - H1: 48px / 3rem
  - H2: 36px / 2.25rem
  - H3: 24px / 1.5rem
- **Body**: Regular, 16px
- **Small**: 14px
- **Caption**: 12px

### Layout
- **Max Width**: 1280px
- **Spacing**: 4px base (0.25rem)
- **Border Radius**: 8px (cards), 12px (buttons), 9999px (pills)
- **Mobile First**: Yes, 100% responsive

### Components
- Buttons: Primary (gradient), Secondary (outline), Ghost
- Inputs: Dark background, subtle border, focus ring
- Cards: Background secondary, border subtle, shadow-lg
- Modals: Centered, backdrop blur
- Tooltips: Dark background, arrow

## Functionality Specification

### 1. Landing Page
- Hero section with animated gradient background
- Value propositions (4-6 benefits)
- CTA button "Probar Gratis" → Redirect to auth
- Social proof / testimonials placeholder
- Footer with links

### 2. Authentication
- Email/Password login
- Email/Password registration
- Google OAuth login
- Protected routes (middleware)
- User session management
- User profile table in Supabase

### 3. Dashboard
- Large textarea for product input (title, features, price, etc.)
- Quick category buttons:
  - Electrónica
  - Ropa y Accesorios
  - Hogar y Muebles
  - Autos y Partes
  - Belleza y Cuidado Personal
  - Deportes
  - Juguetes
  - Libros
- "Generar Publicación Completa" button
- Usage counter display

### 4. Generated Output
- Optimized title (max 60 chars)
- Long description (max 5000 chars)
- Bullets list (8-10 items)
- Suggested price + recommended margin
- Hashtags and keywords
- Photo suggestions
- All in one beautiful screen

### 5. Freemium System
- Free users: 8 generations/month limit
- Pro users: Unlimited + saved history
- Usage tracking in Supabase
- Counter display in UI

### 6. History
- List of all generated listings
- Saved in Supabase
- View / Delete options
- Re-generate option

### 7. Utility Buttons
- Copy title
- Copy full description
- Copy bullets
- Export as TXT
- Export as PDF

## Database Schema (Supabase)

### Table: users (extends auth.users)
```sql
id: uuid (FK to auth.users)
email: text
full_name: text
is_pro: boolean (default false)
generations_used: integer (default 0)
generations_limit: integer (default 8)
created_at: timestamp
updated_at: timestamp
```

### Table: listings
```sql
id: uuid (primary key)
user_id: uuid (FK to users)
product_input: text
generated_title: text
generated_description: text
generated_bullets: text (JSON array)
suggested_price: text
hashtags: text
photo_suggestions: text
category: text
created_at: timestamp
```

## File Structure
```
/app
  /layout.tsx
  /page.tsx (landing)
  /globals.css
  /auth
    /login/page.tsx
    /register/page.tsx
  /dashboard
    /page.tsx
  /api
    /generate/route.ts
    /auth/[...nextauth]/route.ts
/components
  /ui (shadcn components)
  /landing (landing components)
  /dashboard (dashboard components)
  /auth (auth components)
/lib
  /supabase.ts
  /utils.ts
/hooks
  /use-auth.ts
  /use-generations.ts
```

## Acceptance Criteria
1. Landing page loads with hero and CTA
2. User can register and login
3. User can login with Google
4. Dashboard shows textarea and category buttons
5. Generation produces all required outputs
6. Free users limited to 8 uses/month
7. History saves all generated listings
8. Copy buttons work correctly
9. Export to TXT works
10. Export to PDF works
11. 100% mobile responsive
12. Dark theme consistent throughout
