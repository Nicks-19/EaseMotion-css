# Marketing Staggered Entrance Tooltip

A pure CSS animated **Tooltip** utilizing a smooth **Staggered Entrance** interaction transition, styled to complement **Marketing Landing Page** interface aesthetics with bouncy spring easing and vibrant gradients.

## Features
- **Zero JavaScript**: Pure CSS implementation using `:hover`, `:focus-within`, and staggered `transition-delay`.
- **Marketing Aesthetics**: Eye-catching gradient backgrounds, bouncy spring animations (`cubic-bezier`), and pronounced stagger effects to draw attention.
- **Keyboard Accessible**: Tabbing into the container triggers the staggered entrance animation naturally.
- **Customizable**: Exposes CSS custom parameters to tweak timing, easing, and gradients.

## Custom Properties
Override these in your stylesheet to customize the animation:
- `--tooltip-transition-speed`: Base transition speed (default `0.5s`).
- `--tooltip-stagger-delay`: Delay increment between each item (default `0.1s`).
- `--tooltip-ease`: Easing function for the animations (default bouncy `cubic-bezier`).
- `--tooltip-bg-gradient`: The background gradient used for the tooltip frame.
