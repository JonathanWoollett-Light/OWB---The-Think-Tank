# CLAUDE.md

This is a submod for "Old World Blues" which is downloaded locally and can be found at `C:\Program Files (x86)\Steam\steamapps\workshop\content\394360\2265420196\common\national_focus`, this should be used as a reference for future work.

## Dynamic Modifier Tooltips

For dynamic modifiers use `custom_effect_tooltip` and `hidden_effect` to show affects on modification.

E.g. when adding a dynamic modifier with starting values, do:

```
completion_reward = {
   custom_effect_tooltip = { localization_key = adds_dynamic_modifier_tt MODIFIER = ENG_state_of_the_empire }
   set_temp_variable = { ENG_soe_tt = 0.15 tooltip = war_support_factor_tt }
   set_temp_variable = { ENG_soe_tt = -0.30 tooltip = justify_war_goal_time_tt }
   hidden_effect = { add_dynamic_modifier = { modifier = ENG_state_of_the_empire } }
}
```

with:

```
adds_dynamic_modifier_tt: "Adds $MODIFIER|Y$ which grants:\n"
war_support_factor_tt: "$MODIFIER_WAR_SUPPORT_FACTOR$: $RIGHT|+=%1$"
MODIFIER_WAR_SUPPORT_FACTOR: "£war_support_modifiericons_texticon  War Support"
justify_war_goal_time_tt: "$MODIFIER_JUSTIFY_WAR_GOAL_TIME$: $RIGHT|-=%1$"
# etc.
```

## Project

**OWB - The Think Tank** (`tnkd`) — a Hearts of Iron IV mod, sub-mod of *Old World Blues*
(declared as a dependency in `mod_folder/descriptor.mod`).
All content lives under `mod_folder/`.

## Layout

| Path | Contents |
|---|---|
| `mod_folder/descriptor.mod` | Mod metadata (version, deps, supported game version) |
| `mod_folder/common/dynamic_modifiers/tnkd_dynamic_modifiers.txt` | Dynamic modifier definitions |
| `mod_folder/common/scripted_effects/tnkd_scripted_effect.txt` | Scripted effects, incl. the `update_*` variable helpers and `newline` |
| `mod_folder/common/decisions/tnkd_decisions.txt` | Decisions & missions |
| `mod_folder/common/national_focus/Think Tank (TNK) Focus.txt` | The TNK focus tree |
| `mod_folder/common/ideas/tnkd_tnk_ideas.txt` | Ideas |
| `mod_folder/common/on_actions/tnkd_on_actions.txt` | Polled triggers (e.g. fire `nf_tnk.62` when `MOJ` ceases to exist) |
| `mod_folder/events/tnkd.txt` | Events (`nf_tnk.*`) |
| `mod_folder/events/tnkd_news.txt` | News events (`tnkd_news.*`, own namespace) |
| `mod_folder/common/game_rules/tnkd_game_rules.txt` | `TNK_ai_behavior` game rule |
| `mod_folder/common/ai_strategy_plans/TNK.txt` | One AI plan per `TNK_ai_behavior` option |
| `mod_folder/interface/tnkd_ideas.gfx` | `spriteType` definitions for idea / modifier icons |
| `mod_folder/localisation/tnkd_*_l_english.yml` | English localisation |

Files are UTF-8 (no BOM) with LF line endings. The focus tree is tab-indented; some
decision blocks use spaces — **match the surrounding file** rather than reformatting.

## Core pattern: dynamic-modifier-backed variables

Several mechanics (Decohesion, Brain Drain, Broken Mojave, Angels of Death, Ingenuity…)
are modeled as a **dynamic modifier whose magnitudes are script variables**. Tuning the
mechanic means changing a variable; the dynamic modifier reads it live.

### Anatomy

1. **Dynamic modifier** (`tnkd_dynamic_modifiers.txt`) maps game modifiers to variables:
   ```
   tnk_decohesion_dynamic_modifier = {
       icon = GFX_idea_tnkd_fractured_mind
       stability_factor = tnk_decohesion_stability_var
       army_org_factor  = tnk_decohesion_org_var
   }
   ```
   `icon` references a `spriteType` `name` defined in an interface `.gfx` file. To change
   an icon, point it at an existing `GFX_idea_*` sprite, or add a new
   `spriteType { name = "GFX_idea_tnkd_..." texturefile = "gfx/interface/ideas/....dds" }`
   in `tnkd_ideas.gfx`.

2. **Initialization** — set the variables and `add_dynamic_modifier` **once**, usually in
   an event (e.g. Decohesion in `nf_tnk.33`, Broken Mojave in `nf_tnk.62`):
   ```
   set_variable = { tnk_decohesion_stability_var = -0.02 }
   set_variable = { tnk_decohesion_org_var = -0.01 }
   add_dynamic_modifier = { modifier = tnk_decohesion_dynamic_modifier }
   ```

3. **Incremental updates** — never edit the variable inline at the call site. Set a
   `_change` temp var and call the matching `update_*` scripted effect:
   ```
   set_temp_variable = { tnk_decohesion_stability_var_change = -0.02 }
   update_tnk_decohesion_stability_var = yes
   ```

4. **`update_*` scripted effect** (`tnkd_scripted_effect.txt`) — shows a generic tooltip and
   applies the change **unconditionally** (no `has_dynamic_modifier` guard), so the change is
   visible and the variable accumulates even before the modifier is added:
   ```
   update_tnk_decohesion_stability_var = {
       custom_effect_tooltip = tnk_decohesion_stability_var_tt
       add_to_variable = { tnk_decohesion_stability_var = tnk_decohesion_stability_var_change }
   }
   ```

### Why this shape
- Centralizes the math + tooltip in one place; call sites are two lines and self-documenting.
- `add_to_variable` covers first use too: a missing variable reads as `0`, so the first
  `add_to_variable` equals `set_variable`. No `if has_variable / else` branch needed.
- No `has_dynamic_modifier` guard: the change always applies and the tooltip always shows, so
  the player sees the effect even when the modifier isn't active yet, and the variable keeps
  accumulating. The dynamic modifier reads the variable live once it's present.

### Variant: no single init point (Brain Drain)
Brain Drain has no init event — it is established by whichever focus first triggers it.
Its `update_tnk_brain_drain_var` therefore **adds the modifier itself, guarded so it only
adds once**:
```
update_tnk_brain_drain_var = {
    hidden_effect = {
        if = {
            limit = { NOT = { has_dynamic_modifier = { modifier = tnk_brain_drain_dynamic_modifier } } }
            add_dynamic_modifier = { modifier = tnk_brain_drain_dynamic_modifier }
        }
    }
    custom_effect_tooltip = tnk_brain_drain_var_tt
    add_to_variable = { tnk_brain_drain_var = tnk_brain_drain_var_change }
}
```
The `NOT has_dynamic_modifier` guard matters: **`add_dynamic_modifier` stacks** if called
repeatedly, multiplying the effect. The same `update_` call serves both worsening
(`_change = -0.02`) and improving (`_change = 0.5`) focuses — the sign drives the tooltip color.

## Generic, value-interpolating tooltips

Tooltips read the values dynamically instead of hardcoding numbers, and rely on
**automatic loc coloring** (no manual `§R`/`§G`):
```
tnk_decohesion_stability_var_tt:0 "Modifies §HStability§! for §Y$tnk_decohesion_dynamic_modifier$§! by [?tnk_decohesion_stability_var_change|+%] (Current: [?tnk_decohesion_stability_var|+%])"
```
- `$modifier_name$` — substitutes the dynamic modifier's localized name.
- `[?var|format]` — prints the variable. Format codes: `%` = ×100 with `%` sign;
  `+` = force sign and color **positive = green / negative = red** (good-is-up);
  `-` = same but **inverted** (good-is-down). Use `|+%` for "more is better" stats,
  `|-%` for "less is better" (e.g. the Broken Mojave resistance/consumer-goods tooltips).
- `§H` bold, `§Y` yellow, `§!` reset. Prefer letting `|+%` / `|-%` color the number rather
  than wrapping it in `§R…§!`.

`*_var_tt` tooltips live with the other variable tooltips in `tnkd_idea_l_english.yml`.

## Naming conventions

| Thing | Pattern | Example |
|---|---|---|
| Mechanic variable | `tnk_<name>_var` / `tnk_<name>_<stat>_var` | `tnk_decohesion_org_var` |
| Change temp var | `<var>_change` | `tnk_decohesion_org_var_change` |
| Update effect | `update_<var>` | `update_tnk_decohesion_org_var` |
| Tooltip loc key | `<var>_tt` | `tnk_decohesion_org_var_tt` |
| Dynamic modifier | `tnk_<name>_dynamic_modifier` | `tnk_brain_drain_dynamic_modifier` |
| Idea / modifier sprite | `GFX_idea_tnkd_<name>` | `GFX_idea_tnkd_fractured_mind` |
| Events | `nf_tnk.<n>` | `nf_tnk.33` |

## The Great Rebuilding (construction minigame)

A time-limited mechanic started by `tnkd_reindustrialization` and played in
`tnkd_revitalization_category`. All logic is the `tnk_rebuild_*` block in
`tnkd_scripted_effect.txt` (read its header comment first):

- `tnk_rebuild_monthly` (from `on_monthly_TNK`) reads the `total_constructed_*` country
  variables to see what the player built, then advances specialization, workload, fatigue,
  logistics, progress, milestones (`nf_tnk.100`-`.102`), endings (`.112`/`.113`) and random
  events (`tnk_rebuild_random_event`).
- `tnk_rebuild_refresh` recomputes every derived value (modifier magnitudes, GUI `_pct` bars)
  without advancing time; every `update_tnk_rebuild_*` effect calls it.
- Buildings created by script must be wrapped in `tnk_rebuild_snapshot` / `tnk_rebuild_exclude`
  so they do not count as player construction.
- Status GUI: `common/scripted_guis/tnkd_rebuilding_gui.txt` + `interface/tnkd_rebuilding.gui`
  / `.gfx`; status words via `common/scripted_localisation/tnkd_scripted_localisation.txt`.

## AI behaviour game rule and news events

- `TNK_ai_behavior` (DEFAULT / MOBIUS / NCR / LEGION / RANDOM): `on_startup` in `tnkd_on_actions.txt` turns the
  option into a `TNK_ai_behavior_*_global_flag` (RANDOM rolls one); the `TNK_has_ai_behavior_*` scripted triggers
  (also true for a `TNK_ai_behavior_*` country flag, for console testing) gate the plans in
  `ai_strategy_plans/TNK.txt`. Default means "no other flag", so old saves still get a plan. The plans replace focus
  `ai_will_do`; a new focus must be added to every plan's `ai_national_focuses`. The NCR/CES offer events
  (`nf_tnk.50` / `.49`) never refuse an AI TNK set to that side.
- News events (`tnkd_news.1`-`.15`) fire from a `hidden_effect` in the focus/decision named in each event's comment.
  Every country sees them; options are picked by `tag` trigger, with a catch-all last option. Don't name an option
  `.d` (that is the description key): letters go `a b c e ...`.

## Story systems (events nf_tnk.115-165)

- **New Mojave arc** (`tnkd_mojave_category`): decisions gated per arc focus, events `.115`-`.127`,
  flavour pulse `tnk_mojave_arc_random_event`.
- **`tnk_story_monthly`** (on_monthly_TNK): xenotech instability and breaches, Angels of Death
  reputation thresholds, lobotomite awareness (`tnk_lobotomite_awareness_var`), and a random
  character pulse (Decohesion personalities, Brain Drain colleagues, House/securitrons).
- **`tnk_war_countdown_tracker`** (on_daily_TNK): detects when an NCR/CES war mission starts or is
  extended and fires midpoint / final-month events (`.148`-`.151`).
- **Xenotech** (`tnkd_xenotech_category`, after `tnkd_sky_4`): `tnk_xenotech_instability_var`.
- **Endgame callbacks**: router `nf_tnk.157` sits between the retrospective (`.80`-`.82`) and the
  epilogue `.83`; callbacks `.158`-`.165` fire only if their story flag was set. New story flags
  meant to pay off at the end should get a callback here.

## Seeding Chaos clients (focus branch under `tnkd_seeding_chaos`)

- 7 nations (MLT TRL CHC RCK TTM LUM SHA), 3 focuses each: contact (`tnkd_helping_*` -> `nf_tnk.54`),
  cost/stat spirit `tnkd_<tag>_uplift_1` + `tnk_client_gift_equipment_large`, then `_uplift_2` +
  `tnk_client_tech_uplift`. The cost cut deliberately precedes the tech push: higher creature tiers
  cost far more IC per attack, so a bare tech push makes the AI build a smaller army.
- Accepting contact sets `tnk_client` on the client and unlocks `tnkd_client_category` (client-side
  requests -> TNK events `nf_tnk.168`-`.171`, `.175`; replies `.172`/`.173`; loyalty payoff `.174`,
  counted by `tnk_client_favour`).

## Conquest ultimatums

- The tribal conquest focuses under `tnkd_unity` (Sorrows/Dead Horses/Ouroboros on the left,
  White Legs/Tar Walkers -> Sleepers on the right) need TNK or a subject to border the target, and send
  `nf_tnk.176` instead of declaring war: submit (puppet), tribute (`tnk_tributary` flag + spirit + NAP)
  or refuse (war). `tnk_pacified` (scripted trigger) counts subjects and tributaries as resolved.
- Ouroboros and White Legs get two build-up focuses each before their ultimatum: a survey event for TNK
  (`nf_tnk.180` / `.183`) and an event the target answers (`.181` / `.184`, TNK gets `.182` / `.185`). Those give
  `tnkd_doubting_the_goddess` / `tnkd_wht_horns_broken`, which raise the AI's chance to submit or pay tribute in `.176`.

## Linting (hearty)

`C:\Users\DELL\Documents\hearty` (`target/release/hearty.exe`) lints HOI4 mods. Linting `mod_folder` alone
reports everything defined in OWB as undefined, so lint OWB with the mod laid over it and hide OWB's own findings:
1. Copy OWB's text files (`*.txt *.yml *.gfx *.gui *.mod *.asset *.csv`, skipping `gfx/ sound/ music/ map/`)
   to a scratch `owbonly/`, and the same plus `mod_folder`'s text files on top to `merged/`.
2. `hearty --lint --write-baseline owb.json owbonly`, then `hearty --lint --baseline owb.json merged`.
3. Run it outside the repo: hearty creates `.hearty-cache` in the working directory.
Don't use `--format`/`--check` (OWB isn't formatted with it). If you use `--fix`, run it on a copy and only
apply hunks in content the mod owns. Expected leftovers: `supported_version "1.20.*"` (hearty thinks the
latest HOI4 is 1.19.5) and 7 unused keys (`lul_*`, `tnk_0_sky_reavers*`) in OWB loc files the mod overrides,
which only OWB's replaced focus tree used.

## Overriding base OWB files

A file at the same path as an OWB file replaces it entirely, so every override must be
kept in sync with OWB on each update. Keep overrides to a minimum:

- Prefer **new `tnkd_*` files** over overrides: new techs, characters, ideas, events and
  localisation keys can live in their own files. Override base loc keys from
  `localisation/replace/` (e.g. `tnkd_parties_l_english.yml`) rather than copying the base
  loc file. `@Row_*`/`@Col_*` tech-folder variables are file-local, so redefine the ones a
  split-out tech file needs.
- When an override is unavoidable, start from the **current base file byte-for-byte**
  (BOM, CRLF, blank lines) and apply only the TNK changes, so `diff` against OWB shows
  exactly the TNK edits. Factor large TNK additions into scripted effects (e.g.
  `tnkd_create_generals`) so the override holds a one-line hook.

Current unavoidable overrides: `common/characters/TNK.txt` (animated leader portrait),
`common/national_focus/Think Tank (TNK) Focus.txt` (extends OWB's TNK/LUL trees),
`common/technologies/tech_robotics.txt` (scurry sub-techs, humanoid tech position),
`common/units/unit_modifiers/unit_modifiers.txt` (super-heavy robot modifiers),
`events/nf_mojave.txt`, `history/countries/TNK - The Think Tank.txt`, `history/units/LUL.txt`,
`history/units/TNK_2275.txt`, `interface/z_fallout_ui.gfx` (loading screen), plus a few
`.dds` images.

To check the drift against OWB:
`diff --strip-trailing-cr "<OWB>/<path>" "mod_folder/<path>"`.

## HOI4 / tooling gotchas
- A focus's `relative_position_id` must point at a focus defined **earlier in the file**, or the
  game logs "Relative focus must be scripted before this" and mispositions it.
- Don't put `recruit_character` directly in `events/`; the game warns. Call a scripted-effect wrapper
  (`tnkd_create_generals`, `tnk_recruit_zetan_visitor`) instead.
- Mission/decision IDs used with `has_active_mission` / `activate_mission` must be listed in
  `common/synchronized_dynamic_tokens/tnkd_tokens.txt` (otherwise the game warns about MP out-of-sync errors).
- `add_to_variable` / `subtract_from_variable` treat a missing variable as `0`, so
  `subtract_from_variable 0.02` ≡ `add_to_variable -0.02`.
- `add_dynamic_modifier` **stacks**; guard with `NOT = { has_dynamic_modifier { … } }` if it
  can be reached more than once.
- **Event IDs share the `nf_tnk` namespace with OWB's own `events/nf_tnk.txt`** (OWB uses
  `nf_tnk.1`–`.27`, `.51`, `.70`). Duplicate IDs silently clobber each other, so pick new submod
  IDs from unused numbers (currently ≥ `186`) and re-check against OWB after each OWB update.
- **CWtools `CW266` "command … does not exist in data type None"** on localisation lines
  that use `[?variable]` or scope tags (`TNK`, `VEG`, …) are **false positives** — the static
  analyzer cannot resolve script-defined variables / scopes from a context-free loc string.
  The whole mod relies on these; ignore them. A genuinely broken key produces different errors.

## Extending
To add a new dynamic-modifier mechanic, follow the established shape:
1. Define `tnk_<name>_dynamic_modifier` in `tnkd_dynamic_modifiers.txt` with an `icon` and
   variable mappings.
2. Choose an init strategy: a one-time event (preferred when there's a clear trigger) or a
   self-adding guarded `update_` effect like Brain Drain.
3. Add `update_tnk_<name>_var` in `tnkd_scripted_effect.txt` and a `*_var_tt` tooltip in
   `tnkd_idea_l_english.yml`.
4. Drive it from focuses / decisions via `set_temp_variable = { ..._change = X }` +
   `update_tnk_<name>_var = yes`.
