# Hero Section Component Integration Guide

## Step 1: Create a New Next.js Project with TypeScript

Run the following command in your terminal:

```bash
npx create-next-app@latest hero-section-app \
  --typescript \
  --tailwind \
  --use-npm \
  --app
```

When prompted, answer:
- ✅ TypeScript: Yes
- ✅ ESLint: Yes
- ✅ Tailwind CSS: Yes
- ✅ src/ directory: No
- ✅ App Router: Yes
- ✅ Import alias: Yes (use @/*)

Navigate to your project:
```bash
cd hero-section-app
```

---

## Step 2: Initialize shadcn/ui

Run the following command:

```bash
npx shadcn-ui@latest init
```

When prompted:
- Style: Default
- Base color: Slate
- CSS variables: Yes (for theming)

This creates:
- `/components/ui/` directory (default path for shadcn components)
- `/lib/utils.ts` with the `cn` utility function

---

## Step 3: Install Required Dependencies

Install all the packages needed for the hero component:

```bash
npm install lucide-react @radix-ui/react-slot class-variance-authority framer-motion
```

---

## Step 4: Create Component Files

### Create the AnimatedGroup component:
**File:** `components/ui/animated-group.tsx`
(See the component code below)

### Create the TextEffect component:
**File:** `components/ui/text-effect.tsx`
(See the component code below)

### Create the Button component (if not already created by shadcn):
**File:** `components/ui/button.tsx`
(See the component code below)

### Create the Hero Section component:
**File:** `components/ui/hero-section-1.tsx`
(See the component code below)

---

## Step 5: Create a Demo Page

**File:** `app/page.tsx`
```tsx
import { HeroSection } from '@/components/ui/hero-section-1'

export default function Home() {
  return <HeroSection />
}
```

---

## Step 6: Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the hero section!

---

## Project Structure

After setup, your project should look like:

```
hero-section-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx          (Updated with HeroSection)
│   └── globals.css
├── components/
│   └── ui/
│       ├── animated-group.tsx
│       ├── button.tsx
│       ├── hero-section-1.tsx
│       └── text-effect.tsx
├── lib/
│   └── utils.ts
├── public/
├── package.json
└── tsconfig.json
```

---

## Important Notes

### Why `/components/ui` folder?
- **Best Practice**: shadcn/ui uses `/components/ui` as the default location for reusable UI components
- **Consistency**: Makes it easy to find and manage all UI components
- **Organization**: Separates UI primitives from business logic components
- **Theming**: Integrates seamlessly with shadcn's CSS variable system

### Image Assets
The component includes images from external URLs (ImageKit). If you want to use local images:
1. Add images to `/public` folder
2. Update image paths in `hero-section-1.tsx`

### Customization
- Modify colors in `globals.css` CSS variables
- Update text content in the component
- Change links from `#link` to actual routes
- Customize animations in the `transitionVariants` object

---

## Troubleshooting

### Issue: Component not rendering
- Ensure all files are in correct locations
- Check that all imports use `@/` alias
- Verify `framer-motion` is installed

### Issue: Styling not applied
- Run `npm run dev` to rebuild
- Check that Tailwind CSS is in `globals.css`
- Verify CSS variables are defined in your theme

### Issue: Images not loading
- Check external image URLs are accessible
- Replace with local images from `/public` if needed
- Update image paths accordingly
