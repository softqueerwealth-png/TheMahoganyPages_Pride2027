# Off the Couch, Into Community
## DC Black Pride Weekend 2027

A public website for **Soft Queer Wealth's** independent community initiative around DC Black Pride Weekend (Memorial Day Weekend 2027). It shows the community and potential sponsors what we're building: The Mahogany Pages, Get Cute for Pride, curated party bundles, perks, care kits and sponsorship tiers.

> An independent community initiative. Not affiliated with official DC Black Pride programming.

## What's on the site

The site is one HTML file with five pages, switched by the URL hash.: https://softqueerwealth-png.github.io/TheMahoganyPages_Pride2027/

| Page | Hash | What it shows |
| --- | --- | --- |
| Home | `#home` | Hero, the weekend by the numbers, four ways to move through Pride, why we built The Mahogany Pages |
| The weekend | `#weekend` | Interactive bundle vibes with a sketch map of DC's three nightlife zones, the Wednesday-to-Monday flow (day and night slots), care kits |
| Get Cute for Pride | `#get-cute` | The pre-Pride beauty and wellness discounts pass |
| Sponsor | `#sponsor` | Three sponsorship tiers with starting prices, a reach chart, add-ons, a partnership inquiry builder and partnership value |
| Join us | `#join` | Partner types: promoters, beauty and wellness, restaurants, hospitality and tourism, sexual health and wellness, rising promoters |

### Interactive features

- **Bundle vibes:** picking Grown & Sexy, Turn Up, Diaspora Nights or Day Party Era shows a sample itinerary and draws its route on the map.
- **Sponsorship tiers:** tap a tier to select it, tap again to unselect. The reach chart compares the selected tier with the full Collective.
- **Inquiry builder:** sponsors pick a tier and add-ons, add their company and goal, and copy a ready-to-send email to softqueerwealth@gmail.com.
- **Remembered choices:** a visitor's tier, add-ons and form entries are saved in their own browser (localStorage), so they're still there if they come back.

## Files

```
index.html   The whole site: markup, styles and script
```

The downloadable `index.html` has the logo and illustrations built in as data URIs, so it works on its own. Fonts (Lora and Inter) load from Google Fonts, so they need an internet connection. No build step, framework or dependencies.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy with GitHub Pages

1. Push `index.html` (and this README) to the root of the repository's default branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and the `/ (root)` folder, and save.
4. The site is live at `https://<username>.github.io/<repository>/` within a few minutes.

To use a custom domain, add it under **Settings → Pages → Custom domain** and point a CNAME record at `<username>.github.io`.

## Editing common things

Everything lives in `index.html`. Search for these to change them.

| To change | Search for |
| --- | --- |
| Contact email | `const CONFIG = { contactEmail:` |
| Tier starting prices | `const PRICES =` |
| Tier names and what's included | `const TIERS =` |
| Sponsor add-ons | `const ADDONS =` |
| Bundle vibes and sample itineraries | `const VIBES =` |
| Map zones | `const ZONES =` |
| Colors | `:root{` at the top of the `<style>` block (`--acc` is the terracotta accent) |
| Weekend numbers (60K+, ~$15M, 62, 1,000+) | `The weekend, by the numbers` |

## Where the numbers come from

- **60K+ expected attendance:** organizer projection reported by the Washington Blade (May 2024).
- **~$15M estimated spending:** our estimate. 60,000 attendees at roughly $259 per attendee, the rate WorldPride DC 2025 generated ($310.7M across 1.2 million attendees, per its impact report).
- **62 and 1,000+ events:** listings on The Mahogany Pages since May 2026, across DC, New York, Baltimore, Atlanta and Paris.
- **33K followers and 3K+ planners:** Soft Queer Wealth social audience and The Mahogany Pages visitors, as reported by our team.

Update these before each Pride season.

## Before sharing widely

- No promoter or partner is named on the site. Sample itineraries describe vibes, not lineups, until partners sign on.
- Bundles aren't for sale yet. There's no checkout on this site.
- Sponsorship prices are starting points. Final quotes follow a call.

## Credits

Built by Soft Queer Wealth for The Mahogany Pages. Illustrations from the Soft Queer Wealth brand kit.

© 2026 Soft Queer Wealth. All rights reserved.
