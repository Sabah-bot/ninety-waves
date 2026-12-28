# ninety-waves
ninety-waves
# My Ninety Waves

**90 feelings. 90 seconds. One way through.**

My Ninety Waves is a free website that helps people name what they're feeling and get through it. Visitors explore an interactive 3D map of 90 feelings, read what each one feels like and what they might need, then take a guided 90-second breathing pause.

🌊 Live site: [myninetywaves.com](https://myninetywaves.com)

---

## The idea

The site is built on an idea from neuroscientist Jill Bolte Taylor: the first physical rush of an emotion moves through the body in about 90 seconds. After that, what keeps a feeling going is often the thoughts and stories we attach to it.

My Ninety Waves turns that into a simple, practical tool:

1. **Name it.** Find your feeling on the map or in the list.
2. **Understand it.** Read what it is, and what you might need.
3. **Give it 90 seconds.** Breathe with the timer, then notice how you feel.

It isn't therapy, and it won't fix everything. It's a way to pause, put a name to what's happening, and choose your next step.

## Features

- **Interactive 3D feelings map.** 90 feelings in 9 colour-coded families, gently rotating. Drag to turn it, hover to see connections, tap to open a feeling.
- **Feeling cards.** A plain-language description, what you might need, and related feelings to explore.
- **90-second timer.** A breathing circle, a progress ring, gentle prompts and optional soft sound, then a "How are you now?" check-in.
- **Search.** Find a feeling by name or family.
- **All 90 feelings list.** An easy, accessible way to browse on any device.
- **Poems sign-up.** An expression-of-interest form for poems about each feeling, using Netlify Forms.
- **Help on every screen.** UK support services: Samaritans 116 123, Shout 85258, NHS 111 and 999.
- **Accessible by design.** Keyboard friendly, respects reduced-motion settings, supports light and dark mode, and works on phones.

## The 9 families

Sadness · Grief and loss · Anger · Fear and anxiety · Shame and guilt · Loneliness and longing · Overwhelm and stress · Joy and hope · Love and connection

## Built with

- HTML, CSS and plain JavaScript: one self-contained file, no frameworks or build step
- A custom 3D map drawn in SVG with a small force layout and perspective projection
- The Web Audio API for the optional soft sound
- Google Fonts: Instrument Serif and Inter
- Netlify for hosting and forms

## Project structure

```
ninety-waves/
├── index.html   # the whole site: content, styles and scripts
└── README.md
```

## Run it locally

No installs needed. Download or clone the repo and open `index.html` in your browser.

```
git clone https://github.com/Sabah-bot/ninety-waves.git
cd ninety-waves
open index.html
```

The poems form only sends on the live Netlify site.

## Deployment

The site deploys automatically to Netlify whenever changes are pushed to the `main` branch, and is served at [myninetywaves.com](https://myninetywaves.com).

## Roadmap

- [ ] Quotes, book recommendations and "something to try" for each feeling
- [ ] Poems for each feeling, if there's enough interest
- [ ] A short privacy notice
- [ ] Simple analytics to learn which feelings people visit most
- [ ] A future app: voice messages to your future self for hard moments

## Support

My Ninety Waves is a support tool, not therapy or a crisis service. If you're struggling, please reach out:

- **Samaritans:** 116 123 (free, any time)
- **Shout:** text SHOUT to 85258
- **NHS 111** for urgent advice
- **999** if you or someone else is in danger

## Credits

The 90-second idea comes from neuroscientist Jill Bolte Taylor, author of *My Stroke of Insight*. Read more: [The 90-Second Rule That Builds Self-Control](https://www.psychologytoday.com/us/blog/the-right-mindset/202004/the-90-second-rule-builds-self-control) (Psychology Today).

## Author

Designed, written and built by **Sabah Yusuf** · [sabahyusuf.com](https://sabahyusuf.com)

## Licence

© 2026 Sabah Yusuf. All rights reserved. The code, design and written content in this repository may not be copied, reused or redistributed without permission.
