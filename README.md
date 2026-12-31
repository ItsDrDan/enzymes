# Enzyme Engine (CHEM 3B Chapter 11: Enzymes and Vitamins)

Study game for CHEM 3B Chapter 11, matched to the Lecture 23–24 enzyme slides. Live at https://itsdrdan.github.io/enzymes/

- `index.html`: the whole game (standalone; no build step). Loads the brand kit (`games/brand/itsdrdan.css`, `icons.js`, `embed.js`), `games/track.js` for anonymous stats, and the Exam Practice module from the textbook repo (`textbook/js/fbx.js`, questions from `textbook/bank/enzymes.json`).
- 6 main options → 20 topics: Enzyme Basics (key terms, label the enzyme, lock & key vs induced fit, activation energy, specificity), Classify Enzymes (six classes, name clues, from the structures: a reactant and product structure from the metabolism pathways, name the enzyme class), Enzyme Activity (read the graph, predict the rate), Inhibitors & Control (spot the inhibitor, regulation), Cofactors & Vitamins (cofactors, B vitamins → coenzymes, deficiencies, water vs fat soluble, classify vitamins), Health & Clinic (dental hygiene chairside, meds & nursing care, lab tests, enzyme & vitamin disorders). Plus Skill Check Prep (10 questions → study plan) and Exam Practice.
- `ASSETS.md`: the art list (mascot Enzo, logo, badges). Stand-ins show until the files exist.
- First-time tour (🧭 Tour button replays it), from the shared `games/brand/tour.v1.js`. It starts on its own only for a new student, never on a deep link.
- Links: `?topic=six,names` opens topics directly; the old `?mode=cls|inh|plot|vit|reg|exam` links still work.
- v6.1 (2026-12-15): Desktop layout (1100 px and wider: laptops and desktops). The topic picker runs down the left and the play card sits beside it, so a question shows on the first screen (the card starts at about 300 px instead of 800 to 1,060). Skill Check Prep, "practice missed" and ?topic= links now scroll through the shared ddView helper, so they also move the page inside Canvas. Phones and tablets are unchanged.
- v6.2.0 (2026-12-30): 🎬 **Watch It Happen** button (shared `games/brand/watch.v1.js`): an enzyme at work, with competitive and noncompetitive inhibitors. The animations live in the textbook repos; edit them there.
- v6.3.0 (2026-12-30): **Watch It Happen** adds a protein unfolding when it is heated (denaturation).

Game design and chemistry by ItsDrDan. Code written with AI assistance (Claude) and checked by the author. © ItsDrDan, all rights reserved; free to play, reuse by permission only (see LICENSE).
