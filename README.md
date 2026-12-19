# Karan Katte · Personal Profile Card

An interactive profile for a software engineer in Mumbai. The card pairs an animated view of the Bandra–Worli Sea Link with three browser demos drawn from my backend, forecasting and algorithm work.

**[Portfolio](https://myportfolio-omega-coral.vercel.app/) · [GitHub](https://github.com/karan00190) · [LinkedIn](https://www.linkedin.com/in/karan-katte-4a19261b9/) · [LeetCode](https://leetcode.com/u/0aZRME8MZi/)**

## Run locally

Open [`index.html`](./index.html) in a browser after downloading or cloning the repository. The HTML, CSS, JavaScript, portrait and SVG artwork all live in that file. The card and demos work offline. External links need an internet connection.

For a local HTTP preview with Python 3, run the following commands and open [localhost:8000](http://localhost:8000/).

```sh
git clone https://github.com/karan00190/PersonalProfileCard.git
cd PersonalProfileCard
python -m http.server 8000 --bind 127.0.0.1
```

## Explore the demos

| Section | What to try | What it shows |
| --- | --- | --- |
| **API Gateway** | Keep 50 requests and a limit of 10. Switch from one burst to evenly spaced traffic. | A token bucket can refill between requests. A sliding window still counts every accepted request in the previous second. |
| **HotelIQ** | Move predicted occupancy from 69% to 70% and then to 90%. | A small change in demand can cross a pricing threshold. The calculator explains each adjustment to the nightly rate. |
| **LeetCode** | Step through a sorted list to find two numbers that add up to 12. | Each comparison rules out one value, so the two pointers only need one pass. |
| **Experience** | Open the timeline. | My internship at Bhabha Atomic Research Centre and my education in computer science and applications. |

The gateway simulator runs locally. **Recorded test** separately replays a [documented concurrency test](https://github.com/karan00190/rate-limiter-gateway) where a limit of 10 admitted 28 requests before an atomic Redis update fixed the race condition.

HotelIQ uses a JavaScript port of the [Python pricing rules](https://github.com/karan00190/HotelIQ_Revenue_Management_Platform/blob/main/backend/app/services/pricing_engine.py). The forecast comparison uses a snapshot from one demo hotel with synthetic bookings. The [live HotelIQ comparison](https://hotel-iq-revenue-management-platfor.vercel.app/backtest) shows the full analysis.

## Interface and accessibility

- Toggle between sunset and night. The page saves the preference in local storage when available.
- Open **Tech stack** to see how I use Python, FastAPI, Redis and other tools in specific projects.
- Press **Ctrl + K** or **⌘ + K** to search quick actions, or use the three-dot menu. **Escape** closes a dialog.
- Pause the skyline animation from quick actions. The page also respects the system's reduced-motion preference.
- Use **Get in touch** to copy my email or download a vCard. On a public HTTPS deployment, **Share** uses the card's URL. A local preview shares my portfolio instead.

## Verification

I used OpenAI Codex to develop the card, test interactions and troubleshoot layout and keyboard issues. Browser checks covered widths from 320 to 1920 pixels. I also checked 20,000 rate-limiter input combinations and 1,152 pricing cases around the rule boundaries.

To reproduce key checks with the default settings, try the following.

| Check | Expected result |
| --- | --- |
| Toggle the theme and reload on localhost | The selected theme persists when storage is enabled. |
| Choose evenly spaced traffic, then switch from token bucket to sliding window | Accepted requests change from 19 to 10. Reset restores the burst and updates the result. |
| Set HotelIQ demand to 90% and select Friday or Saturday | The ₹5,000 base rate reaches the ₹7,500 cap. Reset restores ₹5,750. |
| Complete the two-pointer exercise | The walkthrough finds 4 + 8 and offers a restart. |
| Search quick actions for `traffic`, press Enter, then Escape | The simulator opens, stays open and closes on Escape. |

## Deploy on Vercel

Import this repository from [Vercel New Project](https://vercel.com/new). Choose **Other** as the framework preset, keep the repository root as the project directory and leave the build command empty. The default output directory serves `index.html` from the root. No dependencies, API keys or environment variables are required.

See [Vercel's static build settings](https://vercel.com/docs/builds/configure-a-build#skipping-the-build-step) for details.
