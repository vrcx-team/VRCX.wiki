## Customizing the Theme

VRCX uses **shadcn/ui** for its interface. You can easily personalize the look of the application by overriding specific CSS variables.

### 1. Where to Customize

To ensure your changes are preserved when the app updates, please do not modify the core files. Instead, use a custom style sheet:

* **File Name:** `custom.css`
* **Directory:** `%AppData%/VRCX`
* **Reference:** You can use `src/styles/globals.css` in the source code as a guide to see which variables are available, but always put your own overrides in the `custom.css` file located in your AppData folder.

### 2. What You Can Change

The overall look of the app is controlled by a set of CSS variables. Changing these will update the theme globally:

| Variable | Controls |
| :--- | :--- |
| `--background` / `--foreground` | **Main Surfaces**: Primary background and text colors. |
| `--primary` / `--primary-foreground` | **Brand Color**: Colors for buttons, active states, and highlights. |
| `--card`, `--muted`, `--border` | **Secondary Elements**: Card backgrounds, subtle text, and dividers. |
| `--radius` | **Corner Roundness**: The curvature of buttons and panels (e.g., `0.5rem`). |

### 3. About Color Formats (OKLCH)

By default, VRCX uses the **OKLCH** color format (e.g., `0.6 0.2 250`). OKLCH is excellent for maintaining consistent brightness across different hues.

**However, you can use any CSS-compatible format you prefer**, including:
* **OKLCH** (Default): `0.7 0.15 200`
* **Hex**: `#3b82f6`
* **HSL**: `220 90% 56%`
* **RGB**: `59 130 246`

### 4. Example Configuration

Copy and paste this into your `%AppData%/VRCX/custom.css` file to get started. You can define separate styles for **Light Mode (`:root`)** and **Dark Mode (`.dark`)**.

```css
/* %AppData%/VRCX/custom.css */

/* Light Mode Styles */
:root {
  /* Base */
  --background: oklch(0.98 0.01 200) !important;
  --foreground: oklch(0.20 0.02 200) !important;

  /* Primary */
  --primary: oklch(0.62 0.20 255) !important;
  --primary-foreground: oklch(0.98 0.01 255) !important;

  /* Radius */
  --radius: 0.5rem !important;
}

/* Dark Mode Styles */
.dark {
  /* Base */
  --background: oklch(0.15 0.02 250) !important;
  --foreground: oklch(0.95 0.01 250) !important;

  /* Primary */
  --primary: oklch(0.72 0.18 255) !important;
  --primary-foreground: oklch(0.12 0.02 255) !important;
}

```

### 5. Advanced Customization (Optional)
If you want to go deeper—such as customizing spacing, specific utility classes, or adding new design tokens—you can refer to the official documentation:

[shadcn/ui Theming Guide](https://ui.shadcn.com/docs/theming)

[Tailwind CSS Theme Customization](https://tailwindcss.com/docs/theme)

## Custom theme with `custom.css`

To install a theme place `custom.css` into your `%AppData%\VRCX` folder then press `Shift + Alt + R`.
Themes may become broken over time due to VRCX updates.

## Working themes
[Rosé Pine](https://github.com/Ari-43/rose-pine-vrcx) by [Ari-43](https://github.com/Ari-43)
![rose-pine](https://github.com/user-attachments/assets/2b3877a1-2052-4b70-bd4e-ee87bf9c89b5)

## Legacy broken themes
[Dark Vanilla](https://github.com/MintLily/Dark-Vanilla/tree/main/VRCX) by [MintLily](https://github.com/MintLily)
![dark-vanilla](https://user-images.githubusercontent.com/11171153/190136499-13ab2fe3-9fed-4b45-a764-e8665993d994.png)

[Pink Theme](https://github.com/kamiya10/VRCX-theme/tree/main/pink) by [Kamiya](https://github.com/kamiya10)
![pink-theme](https://user-images.githubusercontent.com/11171153/190136121-4d6ba6e5-4a04-43b2-8264-0325c858f2d8.png)

[Material 3](https://github.com/kamiya10/VRCX-theme/tree/main/m3) by [Kamiya](https://github.com/kamiya10)
![material-3](https://user-images.githubusercontent.com/11171153/190136730-65268fac-1dab-4528-813c-b4d5e5e86f7d.png)

[Background Theme](https://github.com/kamiya10/VRCX-theme/tree/main/bg) by [Kamiya](https://github.com/kamiya10)
![background-theme](https://github.com/kamiya10/VRCX-theme/blob/main/bg/feed.png)

[Source VGUI](https://github.com/information-redacted/vrcx-vgui) by [information-redacted](https://github.com/information-redacted)
![vgui](https://i.imgur.com/0oRiJbG.png)
