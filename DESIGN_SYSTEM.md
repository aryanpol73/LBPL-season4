# LBPL Season 4 Design System

Season 4 keeps the design language of the Season 3 app and changes only its colours, to the **Aurora Mix** palette.

- **Reference:** `../LBPLCricket-reference` (read-only). Paths written as `ref:src/...` are inside it.
- **Status of each rule:** anything not marked comes from the reference. **[S4]** marks a Season 4 decision: the new colours, plus a few fixes to reference problems.
- Class names are Tailwind 3 with shadcn/ui conventions, as in the reference.

## 1. Character

Dark, glossy, sports-broadcast feel. Keep these traits:

- Deep dark page with slightly lighter gradient cards, thin tinted borders and coloured glows.
- Bold headings paired with a lucide icon, often inside a tinted tile.
- Rounded everything: pills, circular logos, large-radius feature panels.
- Cards that lift on hover and buttons that grow on hover and shrink on press.
- Mobile behaves like an installed app: bottom nav, swipeable sheet, haptic taps.
- Short, warm copy with occasional emoji (📍 city, 💡 fun fact, 🔴 live, 🏆 welcome).

## 2. Colour [S4]

### 2.1 Palette

| Name | Hex | HSL channels | Contrast on base | Text to put on it |
|---|---|---|---|---|
| base | `#0D0B2A` | `243.9 58.5% 10.4%` | n/a | white |
| card | `#131038` | `244.5 55.6% 14.1%` | 1.06 | white |
| blue | `#2D55FF` | `228.6 100% 58.8%` | 3.51 | white (5.45) |
| violet | `#8A3FE0` | `268 72.2% 56.3%` | 3.52 | white (5.43) |
| ruby | `#E0234E` | `346.3 75.3% 50.8%` | 4.11 | white (4.65) |
| sky | `#7FB2FF` | `216.1 100% 74.9%` | 8.84 | base |
| lilac | `#DCCFFF` | `256.3 100% 90.6%` | 13.12 | base |
| blush | `#FF9AAE` | `348.1 100% 80.2%` | 9.55 | base |
| gold | `#F5C542` | `43.9 89.9% 61%` | 11.79 | base |
| wicket | `#FF5A3C` | `9.2 100% 61.8%` | 6.17 | base (white is only 3.10) |
| mint | `#3DDC97` | `154 69.4% 55.1%` | 10.82 | base |
| coral | `#FF7A6B` | `6.1 100% 71%` | 7.51 | base |

Mint and coral are result colours added to Aurora Mix so wins and losses don't read as normal text or tags.

Derived neutrals, all lilac mixed into card:

| Name | Hex | Use |
|---|---|---|
| elevated | `#231F48` | inset tiles, tab lists, sheets, tooltips (lilac 8%) |
| line | `#2B2750` | decorative borders and dividers (lilac 12%) |
| field | `#6D6692` | input borders, which must reach 3:1 (lilac 45%) |
| muted text | `#A096C3` | secondary text (lilac 70%): 6.96 on base, 6.60 on card, 5.62 on elevated |

### 2.2 Hard rules

1. **Gold means winning.** Use it only for the trophy, the champion, the Grand Final and 1st place. Not for nav, buttons, headings, stat values, star ratings, sponsor tiers or decoration.
2. **`#FF5A3C` means a wicket.** Use it only for wickets: wicket counts, wicket events, fall of wicket, the bowling figures' W column. Not for errors, losses or alerts.
   **Mint means a win and coral means a loss.** Use them only for results. Coral is close to the wicket colour, so always label it ("L", "Lost") and don't place an unlabelled loss beside a wicket figure.
3. **Blue, violet and ruby are fills, not small text.** On base they are 3.5 to 4.1:1. Use them as text only at 24px and up, or 18.66px and up bold. Small text uses sky, lilac or blush.
4. **Text on blue, violet or ruby is full white.** The reference's `text-white/80` falls to 3.4 to 4.1:1 on these fills.
5. **Text on sky, lilac, blush, gold, wicket, mint or coral is base**, never white.
6. **Colour is never the only signal.** Pair it with a label, icon or number ("LIVE", "W", a rank).
7. **No raw hex or Tailwind palette colours** (`gray-400`, `green-400`) in components. Use tokens.

### 2.3 Roles

| Role | Colour |
|---|---|
| Page / card background | base / card |
| Primary button, active fill, points pill | blue + white |
| Headings, links, icons, active nav, focus ring | sky |
| Secondary button, section labels, stat values, ticker | lilac |
| LIVE | ruby fill + white, with a blinking dot |
| Destructive button | ruby + white |
| Error text | blush |
| Win / tie / loss | mint / lilac / coral |
| Rank 1 / 2 / 3 | gold / lilac / blush |
| Captain / vice-captain | lilac / sky |

**Match phases.** Use this one mapping on fixture cards, the timeline and results:

| Phase | Fill | Text | Row or badge tint |
|---|---|---|---|
| League Stage | blue | white | blue 15% |
| Round 2 | violet | white | violet 15% |
| Semi Final | 135° violet → ruby | white | ruby 15% |
| Grand Final | gold | base | gold 15% |

**Sponsor tiers.** Amounts and tier names stay as content. No tier is coloured gold.

| Tier | Face gradient (180°) | Border | Text |
|---|---|---|---|
| Titanium | blue → violet | blue | white |
| Platinum | violet → ruby | violet | white |
| Gold | ruby (flat) | blush | white |
| Silver Plus | lilac → sky | lilac | base |
| Silver | lilac (flat) | lilac | base |
| Advertiser | elevated → card | sky | white |

### 2.4 Tokens

Copy into the global stylesheet in the build phase. Names follow the reference's shadcn variables.

```css
:root {
  --base: 243.9 58.5% 10.4%;
  --blue: 228.6 100% 58.8%;
  --violet: 268 72.2% 56.3%;
  --ruby: 346.3 75.3% 50.8%;
  --sky: 216.1 100% 74.9%;
  --lilac: 256.3 100% 90.6%;
  --blush: 348.1 100% 80.2%;
  --gold: 43.9 89.9% 61%;
  --wicket: 9.2 100% 61.8%;
  --win: 154 69.4% 55.1%;
  --loss: 6.1 100% 71%;
  --elevated: 245.9 39.8% 20.2%;

  --background: var(--base);
  --foreground: 0 0% 100%;
  --card: 244.5 55.6% 14.1%;
  --card-foreground: 0 0% 100%;
  --popover: var(--elevated);
  --popover-foreground: 0 0% 100%;
  --primary: var(--blue);
  --primary-foreground: 0 0% 100%;
  --primary-glow: var(--sky);
  --secondary: var(--lilac);
  --secondary-foreground: var(--base);
  --accent: var(--lilac);
  --accent-foreground: var(--base);
  --muted: var(--elevated);
  --muted-foreground: 253.3 27.3% 67.6%;
  --success: var(--win);
  --success-foreground: var(--base);
  --live: var(--ruby);
  --live-foreground: 0 0% 100%;
  --destructive: var(--ruby);
  --destructive-foreground: 0 0% 100%;
  --border: 245.9 34.5% 23.3%;
  --input: 249.5 17.7% 48.6%;
  --ring: var(--sky);
  --radius: 0.75rem;

  --gradient-hero: linear-gradient(135deg, hsl(var(--blue)), hsl(var(--violet)) 50%, hsl(var(--ruby)));
  --gradient-nav: linear-gradient(135deg, hsl(var(--card)), hsl(var(--base)));
  --gradient-card: linear-gradient(to bottom right, hsl(var(--card)), hsl(var(--base)));
  --gradient-team-card: linear-gradient(135deg, hsl(var(--card)), hsl(var(--elevated)));
  --gradient-semi: linear-gradient(135deg, hsl(var(--violet)), hsl(var(--ruby)));
  --gradient-title: linear-gradient(135deg, hsl(var(--sky)), hsl(var(--lilac)) 50%, hsl(var(--blush)));

  --shadow-card: 0 4px 15px hsl(240 60% 4% / 0.4);
  --shadow-glow: 0 0 40px hsl(var(--blue) / 0.3);
  --shadow-lilac: 0 4px 20px hsl(var(--lilac) / 0.2);
  --shadow-gold: 0 4px 20px hsl(var(--gold) / 0.3);
  --shadow-premium: 0 20px 60px -15px rgb(0 0 0 / 0.3), 0 0 40px -10px hsl(var(--violet) / 0.25);
}
```

In Tailwind, expose the shadcn colours as the reference does (`hsl(var(--x))`) and add `sky`, `lilac`, `blush`, `gold`, `wicket`, `win`, `loss`, `violet`, `ruby` and `elevated`. These replace Tailwind's built-in `sky` and `violet` scales.

- `text-primary` is blue, so it is **not** the heading colour. Where the reference writes `text-primary`, write `text-sky`.
- White stays at 4.65:1 or better at every point of `--gradient-hero`.
- `--shadow-gold` follows hard rule 1.

### 2.5 Old to new map

| Reference | Where | Season 4 |
|---|---|---|
| `#0A1325`, `#081428`, `#050D18` | page, deep gradients | base |
| `#0F1B35`, `#0B1C3D` | cards, settings, sheets | card |
| `#1A2744`, `#2A3654`, `#2A3F5F` | inset tiles, tabs | elevated; active dialog tab is blue |
| `--primary`, `#2E73FF` as fill | buttons, pills | blue |
| `--primary`, `#2E73FF` as text | headings, names | sky |
| `#F0B429`, `#F9C846`, `--secondary`, `hsl(45 90% 50-55%)` | general gold accents | sky for icons and active nav; lilac for labels, values, borders, buttons |
| the same golds | trophy, champion, final, 1st | gold |
| `#3D3520` → `#2A2515` | captain rows | lilac 10% tint |
| teal `#00C8C8`/`#00A5A5`, `teal-*`, `#1E3A5F`/`#2A5298` | league phase | blue |
| `#7C3AED`/`#A855F7`, `purple-*`, timeline navy | round 2 | violet |
| `#EA580C`/`#F97316`, `#E67E22`/`#D35400`, `orange-*` | semi final | violet → ruby |
| `#EAB308`/`#FACC15`, `#F1C40F`/`#D4A837` | grand final | gold |
| `yellow-400` → `amber-600` | rank 1 | gold |
| `gray-300` → `gray-500` | rank 2 | lilac |
| `orange-400` → `orange-700` | rank 3 | blush |
| `green-400` / `yellow-400` / `red-400` | W / Tie / L | mint / lilac / coral |
| `--success` green | season stat tile, ticks | blush for the tile, sky for ticks |
| `--live` red, `red-500` | live, badges | ruby |
| `gray-300`, `gray-400`, `gray-500` | secondary text | muted text |
| `white/5`, `white/10` | settings rows, borders | card, line |

## 3. Theme [S4]

Dark only. Aurora Mix has no light colours, so the reference's light mode, nav toggle and Appearance settings page are dropped. Set `theme-color`, the manifest colours and the inline critical background to `#0D0B2A`. Set `color-scheme: dark`.

## 4. Typography

The reference loads no web font. It uses Tailwind's default system sans stack; keep that.

| Role | Classes |
|---|---|
| Hero title | `text-3xl sm:text-4xl md:text-7xl font-bold` |
| Hero subtitle | `text-xl md:text-2xl` |
| Feature title (results, sponsors) | `text-4xl md:text-5xl font-bold`, gradient text |
| Page / section title | `text-4xl font-bold` (`text-2xl md:text-4xl` on Stats) |
| Minor section title | `text-3xl font-bold` |
| Dialog title | `text-2xl font-bold` |
| Card title | `text-xl font-bold`, or `text-lg font-bold` in compact cards |
| Stat value | `text-3xl` tile, `text-2xl` row, all `font-bold` |
| Body | `text-sm` in UI, `text-lg` for intro copy |
| Label / meta | `text-xs` |
| Micro (nav labels, stat captions) | `text-[10px]` |
| Group label | `text-sm font-semibold uppercase tracking-wider` |

- Weights: 700 for headings, names and numbers; 600 for emphasis and buttons; 500 for labels.
- **[S4]** Use `tabular-nums` for scores, tables and countdowns.
- **[S4]** One `h1` per page. Never put essential information in 10px text only.

## 5. Layout

- **Container:** `container mx-auto px-4`, centred, capped at 1400px.
- **Sections:** `py-8`; `py-12` for hero, community, sponsors and gallery.
- **Header to content:** `mb-8`. Grid gaps: `gap-4` tiles, `gap-6` cards, `gap-3` leaderboards.
- **Breakpoints:** Tailwind defaults. The app/website switch is at 768px.
- **Grids:** stat tiles 1 → 3; points groups 1 → 2; teams 1 → 2 (`md`) → 3 (`lg`); sponsors 1 → 2 (`sm`) → 3 (`lg`) → 4 (`xl`).
- **Narrow lists:** fixtures `max-w-4xl mx-auto space-y-4`; tab lists and search `max-w-md` / `max-w-2xl`.
- **Fixed bars:** top nav is 64px, so pages use `pt-16` and anchors `scroll-margin-top: 80px`. With the bottom nav, body padding is `calc(92px + env(safe-area-inset-bottom, 0px))`.
- **Overflow:** the page never scrolls sideways. Wide tables and the timeline scroll inside their own container.
- **Layers:** footer 40; nav and dialogs 50; More sheet 60.

## 6. Shape and depth

| Radius | Use |
|---|---|
| `rounded-full` | logos, avatars, pills, badges, icon buttons, points |
| `rounded-sm` / `rounded-md` (8 / 10px) | tab triggers / buttons, inputs, tab lists |
| `rounded-lg` (12px) | cards, tiles, inset panels, embeds |
| `rounded-xl` | fixture cards, settings groups, More grid items |
| `rounded-2xl` | results table, modals, sheet top, widget, player avatar |
| `rounded-3xl` | premium results panel, sponsor cards |

- Borders: 1px line by default; 2px for team cards, timeline cards, fixture cards and the premium panel; 6px for sponsor cards on the Sponsors page.
- Tint recipe: background at 10%, border at 30% of the same colour. Used for icon tiles, banners and callouts.
- Shadows: `card` at rest, `glow` or `lilac` on hover, `premium` on the results panel, `gold` only on winning elements.
- Glass: `backdrop-blur` over a 92 to 96% opaque surface, for nav, footer and sticky bars.

## 7. Motion

| Pattern | Spec |
|---|---|
| Standard transition | 300ms `cubic-bezier(0.4, 0, 0.2, 1)` |
| Card hover | `hover:-translate-y-2 hover:shadow-glow`; team cards add `hover:scale-[1.02]` |
| Fixture / timeline hover | `hover:scale-[1.02]` / `hover:scale-105` |
| Button | `hover:scale-105 active:scale-95`; hero CTA `hover:scale-110` |
| Bottom nav press | `active:scale-90`, 200ms |
| Team logo hover | `scale-110 rotate-6` |
| Hero entrance | title fade-in-down 0.6s; subtitle fade-in-up at 0.2s; CTA scale-in at 0.4s |
| List stagger | fade-in-up 0.6s; 0.1s per team, 0.05s per player |
| Count-up | 500ms on stat tiles |
| Ticker | 20s linear loop of three copies, moving -33.333% |
| Sponsor marquee | 30s linear loop of two copies, pauses on hover |
| Live dot | blink 1.5s |
| Background orbs | float 10s and 12s, desktop only |
| Sheet open | 0.4s `cubic-bezier(0.34, 1.56, 0.64, 1)`, with overshoot |
| Settings page enter | slide from right 20px, 0.3s |
| Dialog | fade + zoom 95%, 200ms |
| Haptic | 10ms vibration on nav taps |

**Scroll reveals** use CSS `animation-timeline: view()`, range `entry 0% cover 35%`, inside `@supports` so other browsers show content normally. Home uses a different one per section: stats scale, points from right, results blur, player stats rotate, matches scale, teams from left.

**[S4] Reduced motion.** The reference app ignores it. Under `prefers-reduced-motion: reduce`, stop the marquee, ticker, orbs, reveals, count-up and blink, and show the final state. Looping text also needs a static, readable form.

## 8. Components

Colours below are already Season 4. Structure and sizes are from the reference file named.

### Shell

**Background** (`AnimatedBackground`): fixed, behind content, no pointer events. Diagonal blue 5% → transparent → violet 5% wash; two 384px blurred orbs (blue 10%, ruby 10%) from `md` up.

**Top nav** (`Navigation`): fixed, `h-16`, `--gradient-nav`, bottom line border, shadow. Left: round ghost menu button, **[S4]** 40px-high Season 4 logo, uncropped (`object-contain`, no circle or ring), "LBPL" (`text-lg md:text-xl` bold white) over the season line (`text-xs` lilac). The right side held the theme toggle and is now free. The drawer opens from the left, `w-72`, same gradient, `px-4 py-3 rounded-lg` links, developer credit at the bottom. Links scroll to Home sections, or go Home with a hash from other pages.

**Bottom nav** (`PwaBottomNav`): shown under 768px or when installed. Glass bar with a top line border; four equal items: Home, Matches, Community, More. Each has a 22px icon, 10px label and 52px minimum height. Active: sky icon and label, 48×36px sky 15% pill, 4px dot. Notification: 8px ruby dot with ring, only for real alerts. Credit bar underneath. Swiping up opens More.

**More sheet** (`MoreSheet`): `rounded-t-2xl`, card → base gradient, 40×4px handle, 3-column grid of `p-4 rounded-xl` items (24px icon, `text-xs` label). Points Table, Results, Teams, Stats, Gallery, plus Settings when installed. Closes by swiping down 80px, tapping the backdrop or Escape.

**Footer**: centred credit line with version. **[S4]** On mobile show the credit once; the reference overlaps its fixed footer with the bottom nav.

### Home

**Ticker** (`LiveTicker`): full-width lilac strip, base text, `py-2 text-sm font-semibold`. Shows the live match and venue, otherwise a welcome line. Refreshes every 30s. While a match is live the strip is ruby with white text.

**Hero** (`Index`): `--gradient-hero`, `py-12`, centred. White title, white subtitle, large ruby "Watch Live" button with a pulsing dot. **[S4]** The hero gradient ends in ruby, so give this button a base fill with white text and a ruby dot so it stays visible.

**Stat tile**: card, `p-6`, icon in a `p-3 rounded-lg` 10% tint tile (28px icon), `text-3xl` value, `text-sm` muted label. Teams in sky, Matches in lilac, Season in blush.

**Section header**: 32px icon + `text-4xl` sky title, `gap-3 mb-8`. Variant: icon in a `p-2 rounded-lg` tinted and bordered tile. Feature variant: centred, 40px icon each side, `--gradient-title` text. Trophy icons stay gold; use a different icon where the section is not about winning.

**Community card**: `p-8 md:p-12` gradient card, centred heading and copy, three icon + label features in lilac, large lilac button.

### Matches

**Timeline card** (`MatchTimeline`): horizontal snap scroller, cards `w-[280px] md:w-[300px] p-4` with 2px border in the phase fill. Top row: status chip (base 40% behind white text) and phase. Then match number and group or time, team A, a "VS" divider, team B. **[S4]** LIVE chips are ruby with a blinking dot.

**Fixture card** (`MatchesSection`): `rounded-xl p-5`, phase fill, 2px border. Left: both teams `text-lg` bold, phase and group below. Right: "Match N" and time. Opens the match dialog. Under Day tabs.

**Match dialog** (`MatchDetailDialog`): `max-w-4xl max-h-[90vh]`, scrolls inside. Title "Match N - A vs B", then date, time and place. Three tabs: Score, Squad, Highlights. Score shows the scorecard, else the CricHeroes embed at `60vh`, else an empty panel. Squad is two columns, captain and vice-captain first. Highlights is a 16:9 YouTube embed.

**Scorecard** (`ScorecardView`):
- Result banner: centred, lilac tint, lilac `font-semibold` text, toss below. Grand Final result uses gold.
- One collapsible row per innings: name left, `runs/wickets` at `text-2xl` right with overs in muted `text-sm`, chevron. Winner has a mint border and "WINNER" chip.
- Batting (R, B, 4s, 6s, SR): lilac label, dismissal under the name. Bowling (O, M, R, W, Eco): sky label.
- The W column and the wicket part of a score use the wicket colour. Names open the player dialog.

**Results table** (`MatchResultsTable`): inside a `rounded-3xl p-8` premium panel with a 2px violet 30% border and faint inner glow. Table min width 980px. Columns: Round, Match, Teams, Score, Winner, Player of the Match, Phase. Rows take the phase tint. The full page adds a sticky bar of phase buttons at `top-16`. Match winner is a mint badge; only the Grand Final winner is gold.

**Live widget** (`LiveScoreWidget`): `max-w-xs rounded-2xl p-5` card with sky 30% border and soft glow. "LBPL • LIVE", two team/score rows, "Tap for full score →". Refreshes every 8s.

### Points table

(`PointsTable`) Gradient card with blue 50% border. Header bar: blue, white `text-lg` bold "Group A". Column header `text-xs` muted. Rows `px-4 py-3 text-sm`, divided by lines, blue 10% hover.

- Columns: Rank, Team (double width, truncated), P, W, L, Tie, NRR, Pts. The Home preview shows three teams per group and drops Tie.
- W mint, L coral, Tie lilac. Pts is a 28px blue circle with white text.
- Rank 1 is gold. Sort by wins, then net run rate.
- **[S4]** Use a real `<table>`; the reference uses `div` grids.

### Teams and players

**Team card** (`Teams`): `--gradient-team-card`, `p-6`, 2px blue 20% border. 64px circular logo, sky `text-xl` name, 📍 city, fun fact in a lilac 10% box (italic, 💡), footer "Click to view complete squad". Page has a 48px-high search box covering teams and players.

**Team dialog**: `max-w-3xl max-h-[80vh]`; 80px logo, fun fact, then Captain (lilac tint + star), Vice-Captain (sky tint + star), Squad Members (elevated) in two columns.

**Player dialog** (`PlayerProfileDialog`): `max-w-2xl`; 96px `rounded-2xl` avatar with blue → violet tint, `text-3xl` name, team, role badge. Batting tiles (Matches, Runs, Average, Strike Rate) 2 → 4 columns; bowling tiles (Wickets, Average, Economy) 2 → 3. Values are sky `text-2xl`; Wickets uses the wicket colour.

**Leaderboard** (`Stats`): four tabs, Batting / Bowling / Fielding / MVP, with short labels on phones (BAT, BOWL, FIELD, MVP).
- Podium: 3 columns ordered 2-1-3. First place is larger (`p-4`, 56px trophy circle) with a gold 2px ring and glow. Second and third have 48px numbered circles in lilac and blush.
- Row: 40px rank circle, name and team, `text-2xl` primary value right, then three inset tiles. Values are lilac, or wicket colour on the bowling tab. First place is gold.
- MVP score: runs × 1 + wickets × 25 + catches × 10 + stumpings × 10.

### Fan features

**Community post** (`Community`): gradient card, `p-4 md:p-6`. 40px initial avatar, name, date, type badge, menu. Text, image grid (1, 2 or 3 columns), reaction pills, comments and share. Pinned posts have a 2px lilac border and badge. Reactions: like sky, love ruby, laugh lilac, wow violet, sad muted (icons at 3:1 or better). Composer: text area, type select, up to 5 images of 5MB each, Post button.

**Win probability** (`WinProbabilityBar`): 24px-high pill bar, team A blue with white text, team B lilac with base text, labels below, marked "AI Estimated".

**Countdown, prediction poll, player-of-match vote, live match card, YouTube panel**: built in the reference but **not used anywhere**. Treat as optional. Countdown is four hero-gradient tiles (Days, Hours, Mins, Secs). The poll is two bars that fill to the vote share.

**Sponsor card** (`Sponsors`): `rounded-3xl`, embossed look from layered inner and outer shadows. Darkened header strip with a pill tier badge, then name, firm, 📍 city, divider and amount. 6px border on the page, 200px-wide cards in the Home marquee. Use the tier colours in 2.3, and lighten the header strip on tiers with base text.

### Settings

Installed app only; browsers are redirected Home. Base background, sticky blurred header with back button. Lilac group labels over `rounded-xl` bordered groups. Rows `px-4 py-4`: 40px sky 10% icon circle, label, muted description, chevron. Version line at the bottom.

### Primitives

- **Button:** `rounded-md text-sm font-medium`, 300ms. Heights 40 (default), 36 (sm), 44 (lg), 40 square (icon). Variants: default blue, destructive ruby, secondary lilac, outline, ghost, link (sky). **[S4]** Tap targets are at least 44px on touch screens.
- **Badge:** `rounded-full px-2.5 py-0.5 text-xs font-semibold`.
- **Tabs:** 40px list on elevated, `p-1 rounded-md`; active trigger is blue with white text. Two-tab lists `max-w-md grid-cols-2`.
- **Input:** 40px, `rounded-md`, field border, sky focus ring 2px with 2px offset. Search has a 20px icon and `pl-10`.
- **Dialog:** black 80% overlay, `p-6`, close button top right.
- **Icons:** lucide, 16 / 20 / 24 / 32 / 40px, stroke 2, or 2.5 when active.

### States

- **Loading:** spinner (48px ring, sky top) or pulsing skeletons. **[S4]** Prefer skeletons shaped like the content; most reference pages show plain text.
- **Empty:** 40 to 48px muted icon and one friendly line, such as "Results will be available once matches are completed". Unknown teams read "TBD", missing values "-".
- **Error:** toast for actions; full-page "Something went wrong" with retry. **[S4]** Data errors get a visible message; the reference often only logs them.
- **Focus:** 2px sky ring with offset on every control. Cards that open dialogs must be real buttons or links **[S4]**.

## 9. Pages

| Route | Content |
|---|---|
| `/` | Ticker, Hero, League stats, Match timeline, Points preview, Results (3), Player stats, Fixtures (3 per day), Teams (3), Community, Sponsors, Gallery |
| `/matches` | Fixtures by day |
| `/results` | Results grouped by phase |
| `/points-table` | Round 1 and 2 groups, or CricHeroes embed + info |
| `/teams` | Search, team grid |
| `/stats` | Leaderboards |
| `/community` | Feed and composer |
| `/sponsors` | Sponsors by tier |
| `/gallery` | Photo grid and lightbox ("Coming Soon" in the reference) |
| `/auth`, `/auth/callback` | Email OTP sign-in: centred `max-w-md` card on the hero gradient |
| `/admin` | Protected admin |
| `/settings` + `about`, `rules`, `developer`, `appearance`, `notifications`, `help`, `favorite-team` | Installed app only; `appearance` is dropped [S4] |
| `/widget/live` | Live score widget |
| `*` | Not found |

## 10. Do not copy from the reference

1. Hundreds of raw hex values in components, with two different golds for one role.
2. Two theme systems (`next-themes` and `ref:src/hooks/useTheme.tsx`) that can disagree.
3. "Season 3", dates, 18 teams and 33 matches hardcoded across many files.
4. Two conflicting match-time tables: `ref:src/lib/matchUtils.ts` and `ref:src/components/CountdownTimer.tsx`.
5. Phase names and colours that differ between fixtures, timeline and results.
6. Points Table, Teams, Stats and Gallery without the top nav.
7. `ref:src/pages/Rules.tsx` exists but has no route.
8. Community alert dot always on.
9. Duplicate `id="community"` on Home.
10. Sponsor list duplicated in two files, already disagreeing on one city.
11. Clickable `div`s that keyboards cannot reach.
12. Two dialogs for one match, one of them unused.
13. TV-mode styles in `ref:src/index.css` with no TV routes in the app.

## 11. Assets

- **Season 4 logo:** `assets/lbpl-season4-logo.png`, 3144×2390, transparent. It reads "Season 4, LBPL, Malkapur, 2027" in orange, black and white.
  - Its orange and yellow belong to the artwork only. Do not pick UI colours from it; the palette in section 2 still applies.
  - The file is 5MB. Export small WebP/PNG sizes for the site, and make app icons and a share image from it.
  - The right bat handle is cut off at the image edge. Ask for a corrected file before making final icons.
  - Its small text is unreadable at nav size, so keep "LBPL" and the season line as real text beside it.
- Do not use the Season 3 logo (`ref:src/assets/lbpl-logo-new.jpg`).
- 18 team logos are in `ref:public/team-logos/`. Reuse depends on the Season 4 teams.
- Six photos are in `ref:public/gallery/`.
