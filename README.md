# Jayant Patil · Developer profile card

A responsive, two-sided profile card built for the AveFold Software Engineer practical assignment. The front introduces Jayant, highlights React, Node.js, TypeScript and MySQL, and offers a downloadable PNG. The reverse presents three deployed projects with their technical stacks and live links.

[Portfolio](https://www.jayantpatil.online/) · [GitHub](https://github.com/jayantpatil01) · [LinkedIn](https://www.linkedin.com/in/jayantpatil01/)

<p>
  <img src="docs/profile.png" width="46%" alt="Light profile card with a sunset banner, portrait, skills and contact actions">
  <img src="docs/projects.png" width="46%" alt="Dark projects view with FeedFlow, WCCL Auction Hub and Green City Inn">
</p>

## Run locally

Open **index.html** in Chrome. Keep **profile.webp** and **Resume.pdf** beside it, including the capital R. The application runs without a build step, framework, package installation or API key.

For the hosted behavior and Lighthouse tests, run this command from the project directory with Python 3 installed.

```shell
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). Stop the server with Ctrl+C.

The profile, landscape and PNG export work offline. External websites require a connection. The local version opens the resume in a new tab when a built-in PDF viewer is available. Over HTTP, the page checks for the file and offers a download.

## Explore the card

| Action | Expected behavior |
| --- | --- |
| Sun or moon | Switches the theme and redraws the landscape. Each visit or reload starts in light mode. |
| Globe, GitHub and LinkedIn | Open the corresponding profiles in new tabs. |
| View projects | Flips the card and moves focus to the project heading. Back to profile or Escape restores focus to the original button. |
| Save contact | Downloads the current front as **Jayant-Patil-Contact.png** at twice the displayed dimensions, excluding the action buttons and theme toggle. |
| Email and copy icon | Opens a mail draft or copies the address. If clipboard access fails, the address is selected for manual copying. |

### Selected projects

| Project | What it does | Selected technologies |
| --- | --- | --- |
| [FeedFlow](https://feedflow.sbs/) | Tracks warehouse inventory, invoices and delivery settlements. | React, TanStack Query, Express, MySQL |
| [WCCL Auction Hub](https://wcclauctionhub.online/) | Supports real-time cricket auctions, bidding and broadcast updates. The public URL showed tournament registration during testing. | Socket.IO, Upstash Redis, Node.js, Razorpay |
| [Green City Inn](https://jayantpatil.online/greencityinn/auth/login) | Presents hotel rooms and takes booking inquiries. The link opens the login page. | React, Tailwind CSS, Express, GitHub Actions |

## Implementation

All HTML, CSS and JavaScript are in [index.html](index.html). The four skills on the profile describe the developer. The card itself uses native browser APIs.

- **Layout.** CSS Grid centers the card. Flexbox wraps controls and technology lists. Compact spacing helps on short displays, and longer content scrolls with the document. [See the 320 px mobile layout](docs/mobile.png).
- **Theme and illustration.** CSS custom properties define both palettes. A seeded Canvas drawing keeps the same terrain in daylight and moonlight. The theme choice lasts for the current page only.
- **Navigation.** The Web Animations API rotates the card in two stages. Content switches while the card is edge-on so text stays readable. Reduced motion skips the rotation. Only the active face is exposed to keyboard navigation.
- **Image export.** The export function clones the front, removes controls, embeds the canvas pixels and applies the current responsive styles. An SVG foreignObject carries the layout into a second canvas for PNG encoding. The image contains no interactive links.
- **Portrait.** The card and hosted PNG export use [profile.webp](profile.webp). For direct file opening, the PNG exporter uses an embedded copy because browsers restrict local image access. When replacing the portrait, refresh the embedded WebP in contactImage as well.
- **Local time.** Intl.DateTimeFormat uses Asia/Kolkata regardless of the visitor's time zone. The display updates at the next minute boundary.

## Testing and review

Tested on 19 December 2026 with Chrome 159.0.8154.110 on Windows, Playwright Core 1.66.1, Lighthouse 12.8.2 and axe-core 4.14.1. Browser automation ran against a loopback HTTP server and the local file. Development and troubleshooting used OpenAI Codex.

### Lighthouse

Final navigation runs on the initial profile over localhost, using mobile and desktop presets. Scores are out of 100.

| Preset | Performance | Accessibility | Best practices | SEO | First contentful paint | Largest contentful paint | Blocking time | Layout shift |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Mobile | 100 | 100 | 100 | 100 | 0.8 s | 1.0 s | 0 ms | 0 |
| Desktop | 100 | 100 | 100 | 100 | 0.2 s | 0.3 s | 0 ms | 0 |

To repeat, open the local HTTP page in Chrome DevTools, select Lighthouse and Navigation, enable the four categories above, and run once per device preset. Results vary with hardware, load, browser version and hosting. The local server served uncompressed HTML. Lighthouse still suggested text compression and a smaller image for low-density screens. Enable HTTP compression when deploying.

### Accessibility and functional checks

| Check | Result |
| --- | --- |
| axe-core | Eight scans covering both faces, both themes and two viewports (320 × 568 and 1440 × 900). Zero violations and zero incomplete checks in the final scans. |
| Layout | 44 checks across 11 viewport sizes, two faces and 100% / 200% root text size. No horizontal overflow detected. |
| Keyboard | Tab reached the theme and portfolio controls. Space changed the theme. Enter opened projects. Escape returned focus to View projects. |
| Touch and motion | Taps opened and closed projects. The animated flip and instant reduced-motion path both completed. |
| Default theme | With the device set to dark mode, the card opened in light mode, switched to dark on request and returned to light on reload. |
| PNG and PDF | Valid PNG downloads from HTTP and local file. Hosted PDF download matched the original bytes. Local PDF opened in a new tab. |
| Clipboard | Verified successful copying and simulated unavailable clipboard access to check the selection fallback. |
| External destinations | The portfolio and all three live project URLs returned HTTP 200. This checks availability only. |
| Browser errors | No console errors or uncaught page exceptions during the final regression run. |

Viewport sizes in CSS pixels were 320 × 568, 360 × 640, 375 × 667, 390 × 844, 430 × 932, 768 × 1024, 844 × 390, 1024 × 768, 1366 × 768, 1440 × 900 and 1920 × 1080.

To repeat the accessibility checks, run axe on the front, open projects and run it again. Repeat after changing the theme and viewport. Check the Tab order, focus outline, Escape behavior and reduced-motion setting separately.

### Issues caught during iteration

| Finding | Change and verification |
| --- | --- |
| Hiding the profile removed the only visible top-level heading. | Gave the project face its own H1 and each project an H2. Reran axe on both faces. |
| The heading contrast check required review because the portrait extended beyond its circular mask. | Gave the name an explicit background and spacing. Checked both themes visually and reran axe. |
| Local browsers restrict exporting images loaded from disk. | The page uses the WebP portrait and keeps an embedded copy for offline PNG downloads. |
| A separately drawn contact image drifted from the page layout. | Reused the profile DOM, removed action controls only in the clone and recalculated the export height. |
| The flip and small-screen layout needed refinement. | Moved the transition to the entire card and adjusted short-screen spacing. Retested navigation, zoomed text and landscape widths. |

**Scope.** These are Chrome lab results with emulated viewports. Physical devices, other browser engines and screen readers were not tested. Automated checks alone cannot establish full accessibility conformance.
