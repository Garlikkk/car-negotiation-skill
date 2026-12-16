# Car Purchase Negotiation Skill (Portugal)

A Claude skill that runs a car purchase in Portugal as a research and email operation instead of a negotiation at the stand.

The dealer's advantage comes from two things: it knows the importer's campaign, the conditional discounts, how long the car has been in stock and the margin hidden in the "despesas de legalização" that the buyer doesn't, and it gets you in a chair at the stand for an afternoon. Move the whole negotiation to email across a dozen concessionários and stands at once and both advantages disappear. You don't have to be good at negotiating. You have to be better informed and visibly willing to buy somewhere else.

Built from an actual purchase, then adapted to the Portuguese market: ISV, IVA and IUC, "preço final chave na mão", retoma, crédito automóvel, the legal guarantee, Fundo Ambiental incentives and importing a used car from the EU.

## What it does

Once loaded, Claude will:

- Separate the brand's campaign and conditional discounts (financing, retoma, abate) from the dealer's real discount
- Explain how the final price is built (base + ISV + IVA on both + legalização) and show the math in euros
- Check current Fundo Ambiental incentives and Banco de Portugal maximum rates instead of quoting stale figures
- Map matching inventory across Portugal (concessionários, stands, Standvirtual, OLX, CustoJusto, Piscapisca), flagging km 0, matrículas táticas, demonstration cars and long-listed units
- Check VINs and, for used or imported cars, the IRN registration certificate, IPO mileage and history reports
- Set a retoma floor from instant-buy services and comparable listings before any dealer sees your car
- Draft and send individual outreach in European Portuguese to 8 to 15 dealers simultaneously
- Run a competitive round-robin on the written propostas until the numbers stop moving
- Track every itemized final price on a running scorecard
- Name dealer tactics as they appear, from "preço com financiamento" to the insurance round at signing
- Re-verify the entire deal, the FINE and the warranty against the emailed proposta before you sign anything

## Core rules it enforces

1. Email only. No phone calls, no WhatsApp, no personal number.
2. Final price chave na mão only, unconditional, never a prestação.
3. Car price, retoma and financing are three separate negotiations, settled in that order.
4. Nothing is real until it's in writing.
5. No emotional attachment to a car before the price is set.
6. No cash, no sinal before a final written proposta, no delivery before the registration is filed.

## Language

The skill's instructions are in English, like the rest of this repository. Claude talks to you in your own language, and everything sent to dealers is written in European Portuguese (templates in `references/email-templates.md`).

## Installation

**Claude.ai / Claude Desktop**

Download `car-negotiation-skill.skill` from the [Releases](../../releases) page and upload it under Settings → Capabilities → Skills.

**Claude Code**

```bash
git clone https://github.com/Garlikkk/car-negotiation-skill.git ~/.claude/skills/car-negotiation-skill
```

Or copy the folder into any project's `.claude/skills/` directory.

## Usage

Just mention that you're buying a car. The skill triggers on dealer quotes, final prices, retoma, ISV, financing and anything adjacent. If you want to be explicit:

```
Quero comprar um Toyota C-HR Hybrid 1.8 Exclusive em Lisboa. Ajuda-me a conseguir o melhor preço.
```

Claude starts with intake questions, then does the research before you contact anyone.

## Contents

```
car-negotiation-skill/
├── SKILL.md                          8-phase workflow and operating rules
├── car-buying-ai-prompt.md           Standalone prompt for any AI assistant
└── references/
    ├── portugal-market.md            Taxes, fees, law, credit, incentives, imports
    ├── email-templates.md            Outreach, round-robin, retoma, financing, closing (PT-PT)
    └── dealer-tactics.md             13 tactics with counters
```

## A note on figures

Taxes change with each Orçamento do Estado, incentives open and close in phases, and the Banco de Portugal sets credit ceilings every quarter. The figures in `references/portugal-market.md` were checked in December 2026 and are dated. The skill tells Claude to flag anything that may have changed and to point you to the official source (Portal das Finanças, Banco de Portugal, Fundo Ambiental, IMT, IRN).

## License

MIT. See [LICENSE](LICENSE).
