# Accessibility Guide: prefers-reduced-motion

## What is prefers-reduced-motion?
A CSS media query that detects if the user has requested reduced motion
in their OS settings. Helps users who experience discomfort or seizures
from animations.

## The CSS Pattern
EaseMotion CSS combines targeted class-specific overrides with a global reset fallback. This prevents layout-critical animation failures (such as typewriter animations getting stuck hidden at `width: 0`) and leaves benign, non-motion-based color and shadow transitions active.

```css
@media (prefers-reduced-motion: reduce) {
  /* 1. Entrances fall back to simple opacity fades instead of translates/scales */
  .ease-slide-up, .ease-zoom-in, .ease-flip, ... {
    animation-name: ease-kf-fade-in !important;
    transform: none !important;
  }

  /* 2. Exits fall back to opacity fades instead of scales/shakes */
  .ease-shake-card-exit, .ease-bounce-button-exit, ... {
    animation-name: ease-kf-fade-out !important;
    transform: none !important;
  }

  /* 3. Loops, Skeletons, and infinite animations halt completely */
  .ease-bounce, .ease-rotate, .ease-skeleton-shimmer {
    animation: none !important;
  }

  /* 4. Typewriters force width: auto and remove the cursor so text stays visible */
  .ease-typewriter-loop {
    width: auto !important;
    border-right: none !important;
    animation: none !important;
  }

  /* 5. Hover effects strip transforms (scales, lifts) but retain color shifts */
  .ease-hover-grow:hover, .ease-card-lift:hover {
    transform: none !important;
  }

  /* 6. General fallback for all transitions */
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## How to Test
**Windows:** Settings → Ease of Access → Display → Show animations
**Mac:** System Preferences → Accessibility → Display → Reduce Motion
**iOS:** Settings → Accessibility → Motion → Reduce Motion
**Android:** Settings → Accessibility → Remove Animations

## EaseMotion Classes Behavior under Reduced Motion
All EaseMotion classes respect `prefers-reduced-motion` automatically using the targeted blocks at the bottom of `animations.css`:
- **Entrances (`.ease-slide-up`, `.ease-zoom-in`, etc.)**: Fall back to motion-free opacity fade-ins.
- **Exits (`.ease-*-exit`)**: Fall back to motion-free opacity fade-outs.
- **Loops & Skeletons (`.ease-bounce`, `.ease-skeleton-shimmer`, etc.)**: Freeze completely to avoid distraction and nausea.
- **Typewriters (`.ease-typewriter-loop`)**: Force full visibility (`width: auto`, no cursor) so text content is not permanently hidden.
- **Hover Micro-interactions (`.ease-hover-*`, `.ease-btn-hover`)**: Strip transforms (scaling/lifts) but keep safe color/opacity/shadow transitions functional.

## Why This Matters
Users with vestibular disorders, epilepsy, or motion sensitivity rely on this setting. Always ensure your animations degrade gracefully to keep layouts fully visible, readable, and functional.