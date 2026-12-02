# Baking rules

Rules paraphrased from baking books, with citations.

## Files

| File | Contents |
|---|---|
| `sources.yaml` | Bibliography. Rules cite sources by key. |
| `recipe_types.yaml` | Recipe type → parent type table. |
| `<source key>.yaml` | Rules whose first source is that book, e.g. `delwiche2025.yaml`. |
| `unsourced.yaml` | Rules with no source yet. Move a rule to its book's file once you find one. |

Every rules file starts with `schema_version: 1` and a `rules:` list. Keep each file under 500 lines. If a source's file grows past that, split it by topic, e.g. `lamb2024-bread.yaml`.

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
| `confidence` | `high` \| `medium` \| `low` |
| `sources` | `[{ key, page, note? }]`. `key` must exist in `sources.yaml`. Every `active` rule needs at least one. |
| `contested_with` | IDs of rules that disagree. Must be listed both ways, and both rules get `status: contested`. |

### Conditions

A condition is `{ metric, op, value }`, or a nested `all:` / `any:` block. Nesting can go to any depth, but more than two levels usually means it should be two rules.

Operators: `<` `<=` `>` `>=` `==` `!=` `between` (`[lo, hi]`) `in` (`[a, b, ...]`)

### Open questions

Comments marked `TBD` or `CHECK` are open questions to settle before a rule moves from `draft` to `active`.

## Metrics

### Entered with the recipe (method)

| Metric | Values |
|---|---|
| `sweetener_liquid`, `fat_melted`, `batter_lumpy` | true / false |
| `batter_rest_min`, `relax_min`, `first_fold_min` | number (minutes) |
| `mix_level` | undermixed / just_combined / overmixed |
| `mix_method` | wet_dry / creaming / reverse_creaming / ... |
| `creaming_adequate` | true / false |
| `egg_addition` | gradual / all_at_once |
| `egg_whip_level` | under / correct |
| `yolk_in_whites` | true / false |
| `meringue_peak` | soft / medium / stiff / overwhipped |
| `gluten_stage` | low / medium / high / overmixed (stretch test) |
| `extended_rest`, `bulk_started`, `stretch_folds_done` | true / false |
| `proof_level` | under / correct / over (press test) |
| `dough_rotated_between_turns`, `rested_before_shaping` | true / false |
| `knead_rest_breaks` | true / false |
| `sugar_timing`, `fat_timing`, `salt_timing` | with_flour / delayed |
| `addin_timing` | early / after_development |
| `alcohol_in_liquid`, `tangzhong_used`, `potato_added` | true / false |

### Calculated from the recipe

| Metric | Calculation |
|---|---|
| `flour_protein_pct` | Weighted average protein % of all flours. |
| `wheat_flour_fraction` | Wheat flour weight ÷ total flour weight (0–1). |
| `whole_wheat_fraction` | Whole-wheat flour weight ÷ total flour weight (0–1). |
| `total_hydration_pct` | Total water (including hidden water) ÷ flour. |
| `fat_pct` | Total fat ÷ flour. |
| `soda_neutralization_ratio` | Acid from ingredients (meq) ÷ baking soda (meq). See below. |

`soda_neutralization_ratio` notes:

- Baking powder is excluded, since it carries its own acid.
- Not evaluated when the recipe has no baking soda.
- Needs `acid_meq_per_100g` for each acidic ingredient (buttermilk, yogurt, sour cream, brown sugar, lemon juice, natural cocoa, cream of tartar).
- Sanity checks for acid values: ½ tsp soda per cup of buttermilk; about 2 tsp cream of tartar per tsp of soda.
