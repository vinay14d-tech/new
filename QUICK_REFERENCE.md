# Hero Section Component - Quick Reference Checklist

## 🚀 Installation Commands (Copy & Paste)

### Step 1: Create Project
```bash
npx create-next-app@latest hero-section-app \
  --typescript \
  --tailwind \
  --use-npm \
  --app
cd hero-section-app
```

### Step 2: Initialize shadcn/ui
```bash
npx shadcn-ui@latest init
```
Answer: Default settings (just press Enter through prompts)

### Step 3: Install Dependencies
```bash
npm install lucide-react @radix-ui/react-slot class-variance-authority framer-motion
```

### Step 4: Run Dev Server
```bash
npm run dev
```
Visit: http://localhost:3000

---

## 📁 File Locations & Setup

| Component | Path | Action |
|-----------|------|--------|
| AnimatedGroup | `/components/ui/animated-group.tsx` | Copy from `animated-group.tsx` |
| TextEffect | `/components/ui/text-effect.tsx` | Copy from `text-effect.tsx` |
| Button | `/components/ui/button.tsx` | Copy from `button.tsx` |
| HeroSection | `/components/ui/hero-section-1.tsx` | Copy from `hero-section-1.tsx` |
| Home Page | `/app/page.tsx` | Copy from `page.tsx` |

---

## ✅ Validation Checklist

After copying all files, verify:

- [ ] `/components/ui/` folder exists
- [ ] All 4 component files present in `/components/ui/`
- [ ] `/lib/utils.ts` exists with `cn` function
- [ ] `/app/page.tsx` imports `HeroSection`
- [ ] All npm packages installed: `npm list lucide-react framer-motion class-variance-authority @radix-ui/react-slot`
- [ ] Dev server running: `npm run dev`
- [ ] http://localhost:3000 displays the hero section

---

## 🎨 Customization Options

### Change Colors
Edit CSS variables in `/app/globals.css`:
```css
:root {
  --background: 0 0% 100%;
  --foreground: 0 0% 3.6%;
  --primary: 0 0% 9%;
  /* ... more variables ... */
}
```

### Update Text Content
Edit in `/components/ui/hero-section-1.tsx`:
- Line 60: "Introducing Support for AI Models"
- Line 71: "Modern Solutions for Customer Engagement"
- Line 76: Description paragraph

### Change Links
Replace `#link` with actual routes:
```tsx
<Link href="/features">Start Building</Link>
<Link href="/pricing">Request a demo</Link>
```

### Replace Images
Update Unsplash URLs or use local images from `/public`:
```tsx
<img src="/your-image.jpg" alt="description" />
```

---

## 🐛 Common Issues & Solutions

### Issue: "Module not found: Can't resolve '@/components/ui/button'"
**Solution:** Ensure the file path is exactly `/components/ui/button.tsx` (not `/components/button.tsx`)

### Issue: Animations not working
**Solution:** 
1. Verify `framer-motion` is installed: `npm list framer-motion`
2. Check browser console for errors
3. Ensure components are marked with `'use client'` (already done)

### Issue: Styling looks broken
**Solution:**
1. Restart dev server: `npm run dev`
2. Check that Tailwind is in `globals.css`
3. Verify CSS variables are defined in root

### Issue: Images not showing
**Solution:**
1. Check browser Network tab for failed requests
2. Replace Unsplash URLs with local images from `/public`
3. Use placeholder service temporarily: `https://via.placeholder.com/...`

---

## 📚 File Dependencies Map

```
page.tsx
  └── hero-section-1.tsx
      ├── animated-group.tsx
      │   └── framer-motion
      ├── button.tsx
      │   ├── @radix-ui/react-slot
      │   ├── class-variance-authority
      │   └── @/lib/utils
      ├── lucide-react (ArrowRight, ChevronRight, Menu, X)
      └── @/lib/utils (cn function)
```

---

## 🎯 Next Steps

1. **Test responsiveness**: Open DevTools (F12) → Toggle device toolbar
2. **Customize copy**: Update heading and description text
3. **Add real routes**: Replace `#link` with actual page routes
4. **Replace images**: Use your own images from `/public`
5. **Customize colors**: Edit CSS variables in `globals.css`
6. **Deploy**: Use `npm run build` then deploy to Vercel/Netlify

---

## 📖 Resources

- [shadcn/ui Docs](https://ui.shadcn.com/)
- [Tailwind CSS Docs](https://tailwindcss.com/)
- [Framer Motion Docs](https://www.framer.com/motion/)
- [lucide-react Icons](https://lucide.dev/)
- [Next.js Docs](https://nextjs.org/docs)
