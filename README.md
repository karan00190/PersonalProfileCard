# Karan Katte · Personal Profile Card

**[Live demo ↗](https://personalprofilecard.vercel.app/)**

I’m Karan, a software engineer based in Mumbai. I built this single-page profile so you can try out my backend and machine learning projects right on the card. The Mumbai skyline is a little piece of home.

## Try the interactive demos

Start with **API Gateway → Try simulator**. Send a burst of requests, then spread the same traffic across a second. Switch between **Token bucket** and **Sliding window log** to see which requests get through.

| Section | What you can explore |
| --- | --- |
| **API Gateway** | Set the request volume and rate limit, then run the simulation. Open **Recorded test** to replay a race condition I fixed. In a test with 50 requests and a limit of 10, the gateway admitted 28 before the fix and 10 after. |
| **HotelIQ** | Set a room rate and adjust occupancy, days until check-in, and seasonal demand. The **Forecasts** view compares Prophet and XGBoost with a baseline using a snapshot of synthetic hotel bookings. |
| **LeetCode** | Step through a two-pointer search for two numbers that add up to 12. Each step shows which value can be ruled out and why. |
| **Experience** | Browse a timeline of my BARC internship and education, including my MCA, and open my internship certificate. |

## Design and animation

- **Mumbai skyline.** Clouds drift, seagulls glide over the water, and traffic moves across the bridge. Move your pointer over the illustration to shift the skyline slightly. The clock shows the current time in Mumbai.
- **Light and dark modes.** The theme button changes both the card and the sky. At night, stars twinkle and an occasional meteor crosses the scene. The browser remembers your choice using `localStorage` when available.
- **Responsive layout.** On smaller screens, the card adjusts spacing, type sizes, and tab labels. An animated underline marks the selected tab, and buttons lift slightly on hover.
- **Motion and accessibility.** The card respects the device’s reduced-motion setting. You can also pause the skyline from **Quick actions**. Visible focus outlines help you navigate with a keyboard.

## Profile and shortcuts

- **Tech stack** highlights Python, FastAPI, and Redis. Open the panel to explore the rest of my tools by category.
- **Get in touch** lets you copy my email, open your email app, or download my contact as a `.vcf` file. The card also links to my résumé, GitHub, LinkedIn, and portfolio.
- **Share** copies the profile link or opens the device’s share menu where supported. When you open the file locally, it shares my portfolio link instead.
- **Quick actions** opens with `Ctrl + K` on Windows or Linux and `⌘ + K` on macOS. Type to filter actions and press `Enter` to run the first match. Try searching for `print` to get a print layout with all four sections expanded.

## Run locally

Download the repository, extract it, and double-click [`index.html`](./index.html) to open it in a modern browser.

The HTML, CSS, vanilla JavaScript, SVG artwork, icons, and profile photo are all in one file. The card and demos run locally without a build step, package installation, or server. External links such as the résumé and live projects need an internet connection.
