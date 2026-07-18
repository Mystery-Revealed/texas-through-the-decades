# "Texas Through the Decades" — App Specification
### Unit 7 Interactive App · *Common Build Standards apply (Pattern B — Standalone Widget)*

## 1. At a Glance
| **TEKS** | 7.7C/D/E (reform, civil rights, the century's big events) | **Type** | Clickable decade-timeline widget — single HTML, Pages, Wix |
|---|---|---|---|
| **Interaction** | Ten decade tiles (1920s → 2010s+); click one → a decade panel with 3–4 event cards, one "meet someone" person card, and a **thread tracker** — three colored threads (Economy 💵 · Rights ⚖️ · Technology 🔬) run under the tiles and glow where that decade moved them |

## 2. Content Inventory (decade → cards)
**1920s:** women vote (19th Amendment, 1920 — Minnie Fisher Cunningham's fight won); oil money builds; *meet: Ma Ferguson, first woman governor (1925).* **1930s:** Depression + **Dust Bowl** (link to the game); New Deal camps and dams. **1940s:** WWII transforms Texas (link to The Home Front); *meet: Oveta Culp Hobby.* **1950s:** postwar boom; the long drought of the '50s; *Hernández v. Texas* and *Delgado* — Mexican American rights wins in the courts; *meet: Hector P. García.* **1960s:** JSC opens — Houston is "Space City" (link: Mission Control); civil-rights era: sit-ins, the Civil Rights Act, LBJ of Texas signs it; *meet: James Farmer Jr.* **1970s:** oil boom; Barbara Jordan's voice in Congress ("my faith in the Constitution is whole"); *meet: Barbara Jordan.* **1980s:** the oil **bust** teaches diversification (link: Boom-and-Bust Meter). **1990s:** tech rises — Dell, semiconductors; Ann Richards era; *meet: Michael Dell.* **2000s:** growth, cities boom, the border-and-migration story continues honestly. **2010s+:** Texas today — 30 million people, majority-minority, aerospace to medicine; the newest chapter is the students'.

## 3. Build Notes
Data: `{decades:[{id, tiles, cards:[{title, text, link?}], person:{name, blurb}, threads:{econ, rights, tech}}]}`. The thread tracker is the app's teaching device — the century as three stories braided. Higgsfield: ten small decade-header vignettes + person portrait medallions (dignified, per standards). Fable copy → Sonnet build → Pages → Wix. The unit's spine app — every Unit 7 game hangs off one of its tiles.
