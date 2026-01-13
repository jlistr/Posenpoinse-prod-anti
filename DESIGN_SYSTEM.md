# Design System: Pose & Poise

## 1. Brand Philosophy
**"Editorial Minimalism"**
The design language mimics high-end fashion magazines. Large whitespace, stark contrast between bold sans-serif labels and elegant serif headlines, and tactile depth through deep shadows and texture.

## 2. Color Palette
*   **Canvas:** `bg-white` (#ffffff)
*   **Ink:** `text-black` (#000000) or `text-zinc-900` (#171717)
*   **Gold (Accent):** `#c4b9a3` (Used for small uppercase labels like "IDENTITY", "HEIGHT")
*   **Wash:** `bg-zinc-50` (Subtle backgrounds)
*   **Glass:** `bg-white/10` or `bg-black/5` with `backdrop-blur-md`

## 3. Typography
*   **Headlines:** `font-serif` (e.g., Playfair Display or System Serif). Often `italic`.
    *   *Usage:* "Pose & Poise", "Web Portfolio", User Names.
*   **Labels:** `font-sans` (Inter or System Sans).
    *   *Style:* `text-[10px] font-bold uppercase tracking-[0.3em]`.
    *   *Usage:* "HEIGHT", "BUST", "ARCHIVE", Navigation Links.

## 4. UI Components

### The "Card" Style
Deep rounded corners and "lifted" shadows are signature to the brand.

```tsx
<div className="bg-white rounded-[3rem] shadow-[0_50px_120px_rgba(0,0,0,0.4)] border border-white/40">
  {/* Content */}
</div>
```

### The Logo (SVG)
Save as `components/ui/BrandIcon.tsx`.

```tsx
export const BrandIcon = ({ size = 32, className = "", color }) => (
  <svg 
    width={size} 
    height={size} 
    viewBox="0 0 24 24" 
    fill="none" 
    stroke="currentColor" 
    strokeWidth="1" 
    strokeLinecap="round" 
    strokeLinejoin="round" 
    className={className}
    style={color ? { color } : undefined}
  >
    <circle cx="13" cy="3" r="1.2" fill="currentColor" stroke="none" />
    <path d="M13 4.5c-1 0-2.5.5-3.5 2s-1 3-1 3" />
    <path d="M13 4.5c.8 3 0 7-2 9" />
    <path d="M11 13.5c-2 3-5 5-6 9.5h14c-1-5-4-7-6-9.5" />
    <path d="M11 15l1 7" opacity="0.3" strokeWidth="0.8" />
    <path d="M11 7.5l3.5 1.5-1 4" />
  </svg>
);
```

### Animation (Tailwind Config)
Add to `tailwind.config.ts` for the smooth "Ken Burns" effect on images.

```ts
theme: {
  extend: {
    animation: {
      'ken-burns': 'kenBurns 20s ease-in-out infinite',
      'fade-in': 'fadeIn 0.5s ease-out',
    },
    keyframes: {
      kenBurns: {
        '0%': { transform: 'scale(1) translate(0, 0)' },
        '50%': { transform: 'scale(1.1) translate(-1%, -1%)' },
        '100%': { transform: 'scale(1) translate(0, 0)' },
      }
    }
  }
}
```

## 5. Layout Patterns
*   **The Split:** 50/50 split on large screens, Stacked on mobile.
*   **The Grid:** Masonry-style image grids with varying aspect ratios (`aspect-[3/4]`, `aspect-[3/4.5]`).
*   **The Timeline:** A vertical line with dots on the left side, tracking the user's shoots.

## 6. Iconography
Use `lucide-react` with thin stroke widths (`stroke-width="1.5"` or `"1"`) to match the delicate aesthetic.
*   *Common Icons:* `Globe`, `Sparkles`, `Camera`, `ScanFace`.
