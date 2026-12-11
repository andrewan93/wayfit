# Wayfit: places abroad that fit you, and will let you in

**Live prototype:** https://wayfit.vercel.app
(Mirror on GitHub Pages: https://andrewan93.github.io/wayfit/)

Wayfit helps travelers find places abroad that fit them, and that will actually let them in. It starts with food: local restaurants in Italy, France, Japan and Korea that can safely serve the traveler's allergies and religious or cultural food rules, are open when they want to eat, and are within walking distance. Attractions and stays come next.

It is two-sided. Restaurants get a simple profile and dashboard to signal how ready they are for foreign guests (multi-language menu, English-speaking staff, allergen menu, foreign cards) and to state a clear door policy. The door-policy options follow each country's law: a "no foreign visitors" policy cannot be set in France or Italy, where it is illegal.

Built for **OIDD 6540 Product Management** by Andrew C. An.

## Key screens
1. Welcome / value proposition (plus a restaurant-side entry point)
2. Where: country, your language, party size
3. Travel style: base neighborhood, walking limit, usual dinner time
4. Dietary profile: allergies (with severity) and religious & cultural rules
5. Cravings
6. Matches: door policy, can-they-serve-you badges, walk time, last order, plus "Not available to you" with reasons
7. Restaurant detail with a "Request a table" flow
8. Dietary card in the local language
9. Wayfit for Restaurants: traveler guests, service flags, door policy with country-specific legal guidance

## Notes
- A single static `index.html`: no build step, no backend, no API keys.
- All restaurants are fictional and all results are simulated.
- The dietary-card translations are prototype translations. Have a native speaker check them before relying on them.
- The legal notes are summaries for prototype purposes, not legal advice.
- Designed for phones (390 × 844). On desktop it appears in a phone frame.
