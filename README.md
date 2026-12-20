# RJW_Unleashed_Additions

Addon pack for the Unleashed family. Currently includes two main gameplay systems: **gonad sizing serums** (using [Gonadz Reloaded](https://github.com/…)'s public size API) and the **estrogen production & hormonal transformation chain** (integrating `RJW_Unleashed_Traits` and `RJW Genes`), alongside Archer's assorted patches.

## What it adds

| Item | defName | Crafted from | Research gate | Workbench |
|---|---|---|---|---|
| testicle withering serum | `RJWADD_Serum_TesticleWithering` | 1 toxic wastepack (Biotech) + 1 aphrodisiac fertilizer (Framework) | `LewdChemistry` | DrugLab |
| testicle growth serum | `RJWADD_Serum_TesticleGrowth` | 1 aphrodisiac fertilizer (Framework) | `LewdChemistry` | DrugLab |
| ovary withering serum | `RJWADD_Serum_OvaryWithering` | 1 toxic wastepack + 1 aphrodisiac fertilizer | `LewdChemistry` | DrugLab |
| ovary growth serum | `RJWADD_Serum_OvaryGrowth` | 1 aphrodisiac fertilizer | `LewdChemistry` | DrugLab |

All four are `ParentName="MakeableDrugPillBase"` (so they sit in the Drugs category, carry `CompProperties_Forbiddable`,
and are taken like a pill: "Take {0}"). The research gate is the Framework's own lewd-chemistry node — the same node
that gates the aphrodisiac fertilizer these serums consume, so no colony can hold a serum it could never have
supplied an ingredient for.

They also each carry `CompProperties_Drug`, and that is load-bearing rather than decorative: declaring a `drugCategory`
makes them `ThingDef.IsDrug`, which enlists them in `DrugPolicy.InitializeIfNeeded` — and that method sorts its entries
by `drug.GetCompProperties<CompProperties_Drug>().listOrder`. With the comp missing the selector dereferences null and
the game dies during boot (`InvalidOperationException: Failed to compare two elements in the array`). The comps are
deliberately minimal, following Core's penoxycyline and Anomaly's own serums: `listOrder` only (130/140 for the growth
pair, 150/160 for the withering pair, right after the aphrodisiac fertilizer's 100), no `addictiveness`, no `chemical`,
no `overdoseSeverityOffset`. So they are listed in the drug policy as ordinary permitted drugs and nothing more —
`CompDrug.PrePostIngested`/`PostIngested` both bail out on non-addictive drugs, so no addiction hediff, no need offset,
no overdose is ever possible from a serum.

## The mechanic (`Source/RJWADD_GonadSerums.cs`)

Gonadz Reloaded makes every testicle and ovary **its own hediff whose severity is its size**, and its API
(`Gonadz.GonadzApi`) is the documented way to change it. So a serum does not create parts, mark them, or patch anything:

* `GetGonads(pawn)` filtered by `IsTesticles` / `IsOvaries` — that is "all of them": both halves of a pair, every
  extra set, internal testicles/ovaries and prosthetic ones included.
* one dose = `ChangeSize(organ, ±step)`, then `NotifyChanged(pawn)` once. Hormones, neuter state, cum/egg factors,
  ballsack volume, cards and stats all recompute themselves inside Gonadz.
* **step size** (`SizeStepFor`): the average gap between the def's *ordinary* size tiers — its hediff stages whose
  `minSeverity` is below Gonadz' hyper cutoff (severity 2) — floored at **0.15**. For the shipped gonad defs that
  works out to ~0.2, i.e. one tier per dose (testicles/ovaries `0.01 .2 .4 .6 .8 1.01` → 0.2; internal testicles
  `0.01 .25 .5 .75 .9` → 0.2225). Hyper/ultra tiers are deliberately excluded from the average: their gaps (up to 9)
  would make a single dose jump several orders of size. A def with cramped or missing tiers still gets a usable step
  because of the floor.
* Gonadz clamps both ends (`0.01` micro … `2`/`12`/`50` depending on its hyper/ultra options), so repeated doses
  walk up and down the ladder and a serum can never delete an organ.

Secondary effects stay light on purpose — exactly one hediff per serum, echoing its strongest ingredient: the wastepack
pair leaves `ToxicBuildup` 0.15 (plus `CompProperties_GasOnDamage`, so a cracked vial behaves like the waste it was
brewed from), and the fertilizer pair leaves `AphrodisiacFertilizerHigh` 0.20, which opens as that hediff's pumped-up
stage and decays out within a day. No sex-need offsets, no tolerance doers: taking a serum should sting, not rewire
the user's needs.

Note on the obvious alternative: Biotech's `ToxGasExposure` is its only tox-flavored hediff, but it carries
`HediffCompProperties_SeverityFromGasDensityDirect`, and that comp's `CompShouldRemove` deletes the hediff whenever the
pawn is not standing in tox gas — an ingestion dose would vanish on the tick it is added, so Core's `ToxicBuildup` is used.

Entry points other addons can use without the item: `RJWADD_GonadSizing.Apply(pawn, testicles, shrink, doses)` /
`Resize(...)` (returns how many organs actually moved; 0 means no such gonads, or already pinned at the ladder's end).

## Gating / compatibility

* Every def is `MayRequire`-gated: all four on `RJW.GonadzReloaded` + `rjw.unleashed.framework`, the withering pair
  additionally on `Ludeon.RimWorld.Biotech` (its `Wastepack` ingredient). Without Gonadz the assembly stays inert —
  no class in it is reachable from any def.
* `About.xml` lists RimJobWorld, Gonadz Reloaded and the Framework as dependencies, and loads after Biotech too.
* No Harmony, no patches: everything happens through Gonadz' public API and plain def data.

## Textures (`1.7/Textures/Things/Item/Serum/RJWADD_GonadSerums/`)

`TesticleWithering.png`, `TesticleGrowth.png`, `OvaryWithering.png`, `OvaryGrowth.png` — 256×256 RGBA, upscaled from
the 64×64 `SerumBase.png` stencil (a test-tube vial: black outline, fluid body, bubbles).

The art is a **straight recolour** of that stencil: only the light pixels inside the glass (the fluid body, its vertical
shading, the bubble interiors) are re-hued through a three-stop ramp - shadow/mid/highlight mapped by source luminance -
while the outline, the meniscus line, the bubble rings and the empty glass stay exactly as drawn. Per pixel the blend
weight is a smoothstep of luminance (100 → 170), so anti-aliased edges onto the black walls keep their gradient instead
of scarring. Pipeline script: `E:\Agentic_tools\workcache\rjwa_serums.py` (scratch PNGs in that folder; keep them out of
shipped Graphics trees).

Hue carries everything: testicles cool (toxic **dark green** / fertilizer **blue**), ovaries warm (**black** /
**purple-pink**) - which still separates at 16 px map-icon scale, checked by downscaling each icon to 32 and 16.

## Layout & build

```
About\About.xml            loadFolders.xml (v1.7)            README.md
1.7\Assemblies\            Defs\ThingDefs_Items\Items_GonadSerums.xml
                     Textures\Things\Item\Serum\RJWADD_GonadSerums\*.png
Source\RJW_Unleashed_Additions.csproj   Source\RJWADD_GonadSerums.cs
```

```powershell
dotnet build "E:\RJW\RJW_Unleashed_Additions\Source\RJW_Unleashed_Additions.csproj" -c Debug
```

The csproj references `Gonadz.dll` read-only from its installed 1.7 build (never edited), plus the game's
`Assembly-CSharp`/`UnityStubs` and RJW, exactly like `RJW_Unleashed_Anomaly` does.

## Estrogen production & hormonal transformation

### Production chain (two routes)

| Stage / Item | defName | Source / Recipe | Research gate | Workbench / WorkType |
|---|---|---|---|---|
| mare urine | `RJWADD_HorseUrine` | Extracted from tame adult female horses (`5` every `2` days; `1` day / 2× when pregnant). Rots in 10 days. | — | `Handling` (`RJWADD_CollectEquineUrine`) |
| estrogen concentrate (biological) | `RJWADD_EstrogenConcentrate` | `10 × RJWADD_HorseUrine` (or `40 → 4` bulk) | `DrugProduction` | `DrugLab` (`Intellectual 4`) |
| estrogen concentrate (synthetic) | `RJWADD_EstrogenConcentrate` | `2 × Neutroamine + 2 × MedicineHerbal` (or `8 + 8 → 4` bulk) | `LewdChemistry` (Framework) | `DrugLab` (`Intellectual 6`) |
| estrogen syringe | `RJWADD_EstrogenSyringe` | `1 × RJWADD_EstrogenConcentrate + 1 × Steel` (has x4 bulk via `MakeableDrugBase`) | `DrugProduction` | `DrugLab` |

* **Mare urine extraction (`Source/RJWADD_EquineUrine.cs`, `Patches/Horse_EquineUrine.xml`)**: Uses a dedicated `CompHasGatherableBodyResource` (`CompEquineUrine`), `WorkGiver_CollectEquineUrine`, and `JobDriver_CollectEquineUrine` rather than `CompMilkable`, preventing conflicts with mods that make horses milkable. Detects both vanilla (`HediffDefOf.Pregnant`, `Hediff_Pregnant`) and RJW (`Hediff_BasePregnancy`) pregnancies to double collection rate.
* **Non-addictive syringe UX**: Uses `CompProperties_Drug` (`listOrder` 170 only, no chemical/overdose) with `Ingest_Inject` UX, medical drug policies, and automatic Health → Operations administration.

### Gender-based effects (`Source/RJWADD_Estrogen.cs`, `Hediffs_Estrogen.xml`, `Genes_Estrogen.xml`)

Every dose applies `RJWADD_EstrogenSurge` (`-1.0/day`, visible immediately) and drives gender-specific progression (`+0.32` per dose, rolling `RJW_Genes.Patch_Aftersex_ApplyProgressingGeneticTransformations.ApplyTransformation`):

* **Males (`Gender.Male`)**: Advances `RJW_Unleashed_Femboification` (from `RJW_Unleashed_Traits`) and applies traits/genes from `RJW_Unleashed_Femboifier` (`rjw_genes_femboy`, `rjw_genes_small_male_genitalia`, `rjw_genes_small_breasts`, `rjw_genes_fertile_anus`, `Delicate`, `Beard_NoBeardOnly`, `Hair_LongOnly`, etc.).
* **Females (`Gender.Female`)**: Advances `RJWADD_Hyperfeminization` (inherits `RJW_Unleashed_TransformationBase`) and applies traits/genes from `RJWADD_Hyperfeminizer` (`rjw_genes_big_breasts`, `Fertile`, `Beauty_Pretty`, `rjw_genes_basic_rut`, `rjw_genes_much_fluid`, `Delicate`, `MeleeDamage_Weak`, `Libido_High`, `Hair_LongOnly`, `Beard_NoBeardOnly`, `rjw_genes_aphrodisiac_pheromones`, `RJW_Traits_Pliable_Gene`).

### Estrogen textures (placeholders)

* `1.7/Textures/Things/Item/Resource/RJWADD_Estrogen/HorseUrine.png` (256×256)
* `1.7/Textures/Things/Item/Resource/RJWADD_Estrogen/EstrogenConcentrate.png` (256×256)
* `1.7/Textures/Things/Item/Drug/RJWADD_Estrogen/EstrogenSyringe.png` (256×256)
* `1.7/Textures/UI/Icons/Genes/RJWADD_Hyperfeminizer.png` (128×128)

## Ideas for later additions to this pack

* A "gonad upkeep" surgery that reports each organ's tier title (`GonadzApi.GetSizeTitle`) instead of a serum.
* Ovipositor organs (`IsOvipositorOrganFemale`) have no size ladder in Gonadz today — skip them rather than fake one.
