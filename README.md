# Midnight-Coffee & Spirits

A premium, highly interactive split-screen website built for a dual-concept hospitality venue. By day, **Midnight** operates as a bright, modern specialty coffee roastery. By night, it transforms into a moody, high-end speakeasy cocktail bar.

## Key Features

* **Interactive Split-Screen UI:** A unique layout where the screen is split directly down the middle. Hovering over the left or right side dynamically expands that section while dimming the other, offering an immersive browsing experience.
* **Parallax Scrolling Menus:** Scrolling down on either side reveals a comprehensive, beautifully formatted menu with parallax background images that stay fixed in place.
* **Dual Theming:** * **Daytime (Roastery):** Warm coffee accents (`#e6ccab`), bright imagery, and brunch offerings.
  * **Nightfall:** Deep black backgrounds (`#0c0c0e`) with elegant copper/bronze accents (`#cd7f32`) and premium spirits.
* **Dynamic Logo:** The central logo gracefully fades out as the user scrolls down to read the menus, ensuring an unobstructed reading experience.
* **"Inner Circle" Newsletter:** A styled subscription section inviting guests to unlock off-menu secrets and event passwords.
* **Integrated Booking & Social Proof:** A combined footer that merges both sides together, featuring customer reviews, contact details, a Google Map, and a complete reservation form.
* **Dedicated Philosophy Page:** A beautifully styled `about.html` page detailing the brand's history, mission, and atmosphere.

## How to Run Locally

Running this project locally is incredibly simple. Because it is built using native web technologies, it requires no build tools (like npm or Webpack), no server configurations, and no package installations.

### Step-by-Step Guide:

1. **Download the Project:** Download all the provided files to your computer and place them inside a single new folder (e.g., `Midnight-Website`).
2. **Organize the Assets:** Ensure that `index.html`, `about.html`, `style.css`, and **all** the downloaded image files (`.jpg` and `.png`) are sitting together in that exact same root folder. There is no need for sub-folders.
3. **Launch the Site:** Simply double-click the `index.html` file. It will automatically open in your default modern web browser (such as Chrome, Safari, Firefox, or Edge) and work perfectly.
4. **Test the Navigation:** You can freely click the "Ποιοι Είμαστε" link in the header to navigate to the `about.html` page, and use the "Επιστροφή στην Αρχική" button to seamlessly return to the split-screen menu.

## File Structure

```text
/
├── index.html           # Main split-screen landing page and menus
├── about.html           # "Who We Are" / Philosophy page
├── style.css            # Global stylesheet (Flexbox, Grid, Animations)
└── *.jpg / *.png        # Image assets for backgrounds and menu galleries
