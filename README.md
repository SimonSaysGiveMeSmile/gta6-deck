# GTA6 Deck (GTA:SF pitch deck)

GTA6 Deck is an animated, full-screen web slide deck built with Next.js and Framer Motion that pitches **GTA:SF** (Grand Theft Auto: San Francisco, a "Bay Area Founder Simulator"), a browser-based open-world game built with vibe coding and Claude, for anyone presenting or learning about the game.

The game the deck presents is live at https://gtasf.lol, and its demo slide embeds it.

## Features

- **9 animated slides**: title ("hey Claude, build me GTA 6"), meme, plot twist, intro ("GTA:SF, Bay Area Founder Simulator"), gameplay (missions, vehicles), tech, live demo, open source, and call to action.
- **Live game embed**: the demo slide loads https://gtasf.lol in an iframe ("Click to play"; press Escape to return to slide navigation).
- **Keyboard, wheel and touch navigation**: arrow keys or Space to move between slides, mouse wheel and swipe gestures, plus clickable navigation dots.
- **Slide transitions** with Framer Motion (`AnimatePresence`), direction-aware.
- **SEO and PWA basics**: Open Graph and Twitter card metadata, `manifest.json`, `robots.txt` and an RFC 9116 `security.txt`.

## How it works / Tech stack

- **Next.js 16** (App Router) + **React 19** + **TypeScript**
- **Framer Motion** for slide animations
- **Tailwind CSS 4** for styling
- `src/components/Deck.tsx` holds the ordered list of slides; `src/hooks/useSlideNavigation.ts` handles keyboard, wheel and touch input.

Note: `src/app/page.tsx` still renders the default create-next-app starter page. To show the deck, render the `Deck` component from the page:

```tsx
import { Deck } from "@/components/Deck";
export default function Home() { return <Deck />; }
```

## Getting started

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # production build
npm run start   # serve the production build
npm run lint
```

`yarn dev`, `pnpm dev` or `bun dev` work too.

## Project structure

```
src/
  app/
    layout.tsx               # metadata (SEO, Open Graph, Twitter), fonts
    page.tsx                 # home page
  components/
    Deck.tsx                 # slide order + navigation dots
    Slide.tsx                # shared animated slide wrapper
    NavigationDots.tsx
    slides/                  # Title, Meme, PlotTwist, Intro, Gameplay, Tech, Demo, OpenSource, CTA
  hooks/
    useSlideNavigation.ts    # keyboard / wheel / touch navigation
public/                      # manifest.json, robots.txt, .well-known/security.txt
```

## Deploy

The easiest way to deploy a Next.js app is the [Vercel Platform](https://vercel.com/new). See the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying).

## Learn more

- [Next.js Documentation](https://nextjs.org/docs)
- [Learn Next.js](https://nextjs.org/learn)
- [Framer Motion](https://motion.dev)

## License

MIT, see [LICENSE](LICENSE).
