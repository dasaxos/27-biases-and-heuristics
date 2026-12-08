# 27 Biases & Heuristics

**A hand-picked set of 27 principles from marketing psychology, turned into a skill for Claude.**

Used well in an ad, a product page, a pricing table or a checkout, one small detail can turn a viewer into a buyer: where the price sits, which plan is selected by default, which review shows up first. This skill helps Claude find that detail. It works out what's stopping your customer, picks the one to three principles that remove that barrier, and writes the actual line, layout or offer, with guardrails that keep it honest.

## Three of the 27, in motion

**The decoy effect.** A Medium nobody needs makes the Large look like the obvious deal.

<img src="assets/decoy.gif" width="100%" alt="Animation: with Small at $3 and Large at $7, most people pick Small. Add a Medium at $6.50 and Large is only 50 cents more, so most pick Large.">

**Anchoring.** The same $49 feels reasonable or steep, depending on the price people saw first.

<img src="assets/anchoring.gif" width="100%" alt="Animation: two menus with the same $49 steak. After a $129 tasting menu it feels like a deal; after a $19 burger it feels pricey.">

**Choice overload.** More options pull people in, but fewer options sell more.

<img src="assets/choice-overload.gif" width="100%" alt="Animation: of 100 shoppers, 60 stop at a table of 24 jams but only 2 buy; 40 stop at a table of 6 jams and 12 buy.">

## What it does

- **Picks the right principle for the problem.** "The price feels high", "they can't decide", "they drop at checkout": each barrier maps to a short list of candidates.
- **Writes and reviews real work.** Hooks, static and video ads, landing pages, UI, pricing tables, bundles, checkout flows and offers.
- **Explains why something works, or doesn't.** Which principles are already at work on a page, which are misfiring, and the three changes that matter most.
- **Keeps it honest.** No fake was-prices, fake reviews, fake urgency or dark patterns. If the true material isn't there, the principle is off the table.
- **Helps you read test results** without fooling yourself with small samples or survivor stories.

## The 27

| | | |
| --- | --- | --- |
| 1. Anchoring | 10. Compromise effect | 19. Status quo bias |
| 2. Mere exposure | 11. Attraction effect (decoy) | 20. Inequity aversion |
| 3. Illusory truth | 12. Repulsion effect | 21. Disadvantageous inequity aversion |
| 4. Availability | 13. Choice overload | 22. Reference transaction |
| 5. Conjunction fallacy | 14. Survivorship bias | 23. Dual entitlement |
| 6. Base-rate neglect | 15. Hyperbolic discounting | 24. Price discrimination |
| 7. Insensitivity to sample size | 16. Prospect theory | 25. Advantageous inequity aversion |
| 8. Halo effect | 17. Loss aversion | 26. Warm glow |
| 9. Beauty premium | 18. Endowment effect | 27. Reciprocity |

No ranking. Each one fits some situations and does nothing, or harm, in others.

## Example

> *"Our subscription pricing page has five plans, and people drop off at the plan picker."*

- **Barrier:** five plans and unclear value.
- **Principles:**
  - *Choice overload:* cut to three plans.
  - *Compromise:* the plan that suits most people goes in the middle, marked "Most chosen", which is true.
  - *Reference transaction:* show the cost per serving next to what they pay for the alternative today.
- **Not using:** a decoy tier. A weak plan from the same brand can make the good one look worse.
- **Test:** three plans vs five. Call it only when each side has enough conversions.

## Install

**Claude Code**

```bash
git clone https://github.com/dasaxos/27-biases-and-heuristics.git
cp -r 27-biases-and-heuristics/skills/27-biases-and-heuristics ~/.claude/skills/
```

Then ask Claude about an ad, a page or an offer. It picks the skill up on its own, or you can type `/27-biases-and-heuristics`.

**Claude app (web and desktop)**

Download `27-biases-and-heuristics.zip` from the [Releases](https://github.com/dasaxos/27-biases-and-heuristics/releases) page and upload it under Skills in Claude's settings.

## What's inside

```
skills/27-biases-and-heuristics/
├── SKILL.md        how to choose, combine and apply them
└── references/
    └── cards.md    one card per principle
```

Each card covers the idea, when it helps, how to use it in ads and on pages, and when it backfires.

## Credits

Built on classic research in behavioural economics and consumer psychology, from Kahneman and Tversky to Thaler and those who followed. Put together by [dasaxos](https://github.com/dasaxos).

## License

[CC BY 4.0](LICENSE). Use it, share it and change it however you like, as long as you credit dasaxos.
