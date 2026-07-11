# Spiral Time Picker (Music Player Theme)

A sleek, intuitive time selection dial inspired by hardware jog-dials, vinyl records, and modern music player scrubbing rings. It utilizes concentric circular tracks for hours and minutes, mapping user drag interactions to CSS rotation degrees.

## Features

- **Concentric Dial Architecture**: Uses absolute positioning and fixed sizes (`240px` and `180px`) to perfectly center an outer "Hours" ring and an inner "Minutes" ring around a central pivot.
- **Hardware-Accelerated Rotation**: The dials rotate using `transform: rotate(var(--rotation))`, keeping the visual updates on the GPU for silky smooth, 60FPS dragging.
- **Neon Aesthetic**: Styled with deep slate backgrounds (`#1e293b`), subtle translucent borders, and bright neon glowing knobs (Cyan for hours, Indigo for minutes).
- **Tactile Feedback**: The knobs scale up (`transform: scale(1.2)`) on hover and compress (`scale(0.9)`) when clicked/dragged, applying the signature EaseMotion spring physics (`cubic-bezier`).

## Installation

1. Copy the CSS from `style.css` into your project.
2. Copy the HTML structure from `demo.html`.
3. Include the small JavaScript script provided in `demo.html` to handle the Mouse/Touch trigonometry (`Math.atan2`) that calculates the angle of the drag and updates the CSS `--rotation` variable.

## Usage Example

```html
<div class="ease-spiral-picker" id="spiral-picker">
  
  <!-- Outer Track: Hours -->
  <div class="ease-spiral-track ease-track-hours" style="--rotation: 210deg;">
    <div class="ease-spiral-knob"></div>
    <svg class="ease-spiral-svg" viewBox="0 0 240 240">
      <circle cx="120" cy="120" r="110"></circle>
    </svg>
  </div>

  <!-- Inner Track: Minutes -->
  <div class="ease-spiral-track ease-track-minutes" style="--rotation: 180deg;">
    <div class="ease-spiral-knob"></div>
    <!-- ... SVG Circle ... -->
  </div>
  
  <!-- Center pivot -->
  <div class="ease-spiral-center"></div>
  
</div>
```

## Why it fits EaseMotion CSS

- **State-Driven CSS Animations**: While a JavaScript snippet is required to capture the trigonometry of a circular drag, the actual rendering is entirely handled by CSS. JS merely updates `--rotation`, and CSS `transform` does the heavy lifting.
- **Physical Feel**: The use of scale transitions on the knobs during interaction provides the satisfying, physical feedback that defines the EaseMotion library.
- **Modern UI Pattern**: Replaces boring dropdown selects or text inputs with a highly engaging, visual component that elevates the user experience.
