# Baking rules

Rules paraphrased from baking books, with citations.

## Files

| File | Contents |
|---|---|
| `sources.yaml` | Bibliography. Rules cite sources by key. |
| `recipe_types.yaml` | Recipe type → parent type table. |
| `reference.yaml` | Reference tables from sources, such as syrup stages and flour protein bands, that calculated metrics look up. |
| `metrics.yaml` | Metric dictionary: every metric rules can use. |
| `background.yaml` | Background notes: cited facts that explain mechanisms but give no condition to check. Used for explanations; can become rules later. |
| `<source key>.yaml` | Rules whose first source is that book, e.g. `delwiche2025.yaml`. |
| `unsourced.yaml` | Rules with no source yet. Move a rule to its book's file once you find one. |

Every rules file starts with `schema_version: 1` and a `rules:` list. Keep each file under 500 lines. If a source's file grows past that, split it by topic, e.g. `lamb2024-bread.yaml` and `lamb2024-gluten.yaml`.

## Rule fields

| Field | Meaning |
|---|---|
| `id` | Stable; never reuse. |
| `title` | One line: what the rule says. |
| `recipe_types` | Recipe types the rule applies to. A rule for a parent type also applies to its children (see `recipe_types.yaml`), never the other way round. `[all]` means every recipe type. |
| `status` | `draft` \| `active` \| `contested` \| `retired` |
| `when` | `all: [...]` or `any: [...]` of conditions (see below). |
| `outcome` | What happens, in plain words. |
| `reason` | Why, paraphrased. Never copied from the source. |
| `fix` | How to correct it, or `null`. |
| `confidence` | `high` \| `medium` \| `low`. Evidence strength: how well supported the source's claim is. How well a rule predicts your own bakes is measured separately, from the bake log. |
| `sources` | `[{ key, page, note? }]`. `key` must exist in `sources.yaml`. Every `active` rule needs at least one. |
| `contested_with` | IDs of rules that disagree. Must be listed both ways, and both rules get `status: contested`. |

### Conditions

A condition is `{ metric, op, value }`, or a nested `all:` / `any:` block. Nesting can go to any depth, but more than two levels usually means it should be two rules.

Operators: `<` `<=` `>` `>=` `==` `!=` `between` (`[lo, hi]`) `in` (`[a, b, ...]`)

### Open questions

Comments marked `TBD` or `CHECK` are open questions to settle before a rule moves from `draft` to `active`.

Open questions that affect many rules:

- **Sugar amounts.** Lamb (pp.28-29) describes too little vs. too much sugar for bread, cake, cookies, preserves and ice cream, but gives no amounts, so those thresholds are all `TBD`. The exceptions are Victoria sponge (p.29: half or double a standard recipe's sugar), and a typical jam ratio of 0.5 sugar to fruit. Look for typical sugar ranges in other sources.
- **Lamb's hydration counting.** `bread-hyd-001` and `bread-hyd-002` assume she counts milk and eggs at full weight. Confirm from her baker's-percentage examples.
- **Egg yolks and sugar.** Lamb (p.28) says sugar left on yolks "burns" them into lumps. Waiting on her "All About Eggs" section for details.

## Metrics

Every metric is defined in `metrics.yaml`, with its kind, type, unit or allowed values, and definition. A rule that uses a metric not listed there is an error.

Temperatures are in °F, and temperature metric names end in `_f`.

Each metric has a kind:

- `recipe`: known before you start (ingredients and planned method).
- `observed`: judged during the bake, such as the stretch or press test. Rules using these can diagnose a bake but can't predict from a recipe alone.
- `calculated`: computed from the recipe's ingredients and weights.

### Whole weights vs. components

Books count ingredients in two ways, so some quantities have two metrics. Each rule uses whichever one its source uses:

| Whole weight | Component inside it |
|---|---|
| `liquid_pct`: milk, eggs, water and so on at full weight | `total_hydration_pct`: only the water inside them |
| `butter_pct`: butter at full weight | `fat_pct`: only the fat inside it, from all ingredients |

### Notes for the ingredient table

- `total_hydration_pct` counts all water, including water inside eggs, butter and dairy. It is not a measure of water available to the flour. A "functional hydration" estimate would need a calculation from a source.
- `soda_neutralization_ratio` needs `acid_meq_per_100g` for each acidic ingredient (buttermilk, yogurt, sour cream, brown sugar, lemon juice, natural cocoa, cream of tartar). Store a source and the measurement conditions with each value (for example, which brand of cocoa). These vary by product, so they aren't universal constants.
- Lamb (p.28) says sugar provides acid that reacts with baking soda. Plain white sugar isn't acidic, so this likely means brown sugar, honey or molasses; give those an acid value.
- Liquid sugars (honey, maple syrup, golden syrup) are 20-30% water (Lamb p.31). Store each one's water content so `total_hydration_pct` can count it.
- Flag fructose-rich sweeteners (honey, agave) for `fructose_sweetener`, and note that powdered sugar contains starch.
- Sanity checks for acid values: ½ tsp baking soda per cup of buttermilk; about 2 tsp cream of tartar per tsp of soda.
