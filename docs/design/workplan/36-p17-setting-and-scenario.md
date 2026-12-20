# 36 — P17 implementation plan: Setting, Scenario and Treatment, the kinds a person can read

**Status: skeleton, written 2026-12-20, and nothing is built.** It was written the
day after the owner proposed the reframe and one day after the owner directed it
(2026-12-19, recorded as [26 B21](../26-open-questions.md)). The owner's words
on 2026-12-20 were that it is *a phase of work meant to be done basically
immediately … not something to allow to be put off*. Format follows
[P1](07-p1-implementation.md); citations follow the corpus convention.

***Filed after P12A and run ahead of it***, which is
[P16](34-p16-world.md)'s situation exactly, and P16's handling applies. Execution
order is filing order, so `PLAN_ORDER` in
[`tools/renumber-docs.mjs`](../../../tools/renumber-docs.mjs) gains this
document at the end, behind [P12A](35-p12a-the-look.md). **The refile happens at
this phase's merge, using the renumber script**, rather than inside a phase whose
document the corpus already cites: this document moves to 35 and P12A's moves
to 36. §0.1 explains why this phase runs first.

**P17 replaces the current Treatment with three things a person can name
without a glossary**, and it rebuilds the ladder from Lorebook to Setup on top of
them:

| Kind | What it is, in one line |
|---|---|
| **Setting** | *The world, as a person would say it.* It holds one short `summary` that both tells the person what the setting is and tells the model how to use the books. Everything else about the world is in the lorebooks it links. |
| **Scenario** | *One situation in that setting*: a premise, openings, a cast billed for this game, goals and hooks. It is held **inside** its Setting, the way first messages are held inside a character card. One Setting has many Scenarios. |
| **Treatment** | *Style and nothing else*: tone, point of view, tense, style notes, writing samples, staging notes and pacing. A Setting names a default. A Scenario can override it, and so can a Setup. |
| **Setup** | *Everything a ready-to-play session needs*: a Setting and one of its Scenarios, the Treatment in force, a mode and its config, a preset, and who you play. |
| **World** | Unchanged from [P16](34-p16-world.md): the set that holds and moves all of the above, and the future continuity across sessions. It now holds Settings where it held Treatments. |

**The demo that defines done:**

> *Open an install from before this phase. Every Treatment it had is now a
> Setting with its style inside it and its framing kept as that Setting's one
> Scenario, and a session started under the old Treatment plays its next turn
> with the same prompt. Write one Setting with two Scenarios. Pull its style out
> into a Treatment called "Hardboiled" and apply that Treatment to a second,
> unrelated Setting. Start a game from each: the start form reads Setting →
> Scenario → Treatment, and nobody has to be told what a Treatment is. Import an
> Aventuras vault with three scenarios and get three Settings; import a fourth
> scenario straight into one of them, and that Setting has two Scenarios.*

**What makes the phase smaller than it looks:** this is mostly a regrouping of
existing fields, not new behaviour. Every field the new kinds carry already
exists on Treatment or Setup ([04 §6](../04-schemas.md),
[04 §7](../04-schemas.md)), and almost every reader of those fields already
exists. The regrouping moves fields between objects and gives the person
different nouns. The only new field is `Setting.summary`, and it has the same
shape as a constant lorebook entry.

**What makes it riskier than it looks:** it does three things that are each
riskier than [P16.0](34-p16-world.md)'s rename was. It **adds a seventh portable
kind**. It **bumps two stable schemas**, `treatment/1` → `/2` and
`setup/1` → `/2`, which are the first version bumps any portable kind has
taken. And it **changes the kind of an object that already exists**: a
`storyengine.treatment/1` on disk is read as a Setting, keeps its id, and sits in
a folder named for a kind it no longer is. P16.0 renamed a kind and kept every
field. This phase moves fields between kinds, so the in-memory upgrade is a real
transformation and not a relabel.

**CI this phase establishes:** a round-trip test for both upgraders. Every
`treatment/1` and `setup/1` fixture in the repository, including the importer
fixtures and the P15 fixtures, is upgraded and then assembled into a prompt. The
assembled prompt must contain the same framing, tone, samples, openings, hooks
and goals as before the upgrade (§1.7). The release check that P16 made a test
is re-pinned with this phase recorded as a named exception (§1.10).

---

## 0. What this document is, and where it sits

[P7 §0](23-p7-implementation.md) gives the shared answer: collect the deferrals,
name the decisions, hold the gate's shape. It is not restated here. Three things
are specific to this phase.

**Its subject came from using the software, not from the plan.** The owner was
using StoryEngine as a player and could not say what a Treatment was without
reading [04 §6](../04-schemas.md). The thread that led here started as a
question about why *Scenario* had been dropped. The answer was in
[04 §6](../04-schemas.md)'s rename note, and that answer turned out to be the
case for this phase. Every reason that note gives against *Setting*, *World* and
*Scenario* is a reason against putting that word **on the wrong level**. This
phase puts each word on the level it naturally names, so the reasons stop
applying.

**It reverses a rename, and the reversal is argued, not defaulted.** The
`Setting` → `Treatment` rename was right about the object it renamed. That object
held world pointers (`lore`, `cast`, `hooks`), a game's premise (`framing`,
`openings`) and a style (`tone`, `writingSamples`, `stagingNotes`). No
material-word fitted it, because it was not material. The object was three
things, and *Treatment* was the honest name for the third. This phase splits
the object instead of renaming it again. After the split, the material half is
material, so *Setting* fits it, and *Treatment* remains the name for the style
half alone. That is the narrower meaning the screenwriting term always had.

**It is Marinara's own reframe, in Marinara's own words.** [01 §1](../01-source-survey.md)
records Marinara's deferred design: *make Setting the first-class entity and
scenarios its children*. [04 §7](../04-schemas.md) says StoryEngine adopted the
parent and built the child as Setup. This phase takes both of Marinara's words
for both of Marinara's levels, and Setup becomes what [04 §7](../04-schemas.md)
always said it was: *how to start playing*.

### 0.1 Why it runs now, ahead of P12A

The owner's word is the reason, and the following four arguments are why that
word is cheap to follow and expensive to put off.

1. **Beta freezes the portable schemas to additive change.** [04 §1](../04-schemas.md)
   puts Treatment and Setup in the stable tier: *define now, change only
   additively, version on breakage*. A version bump is allowed after beta, but
   it is a migration of files that strangers hold. Before beta, the only files
   are on installs this project knows about, plus `.seworld` files that dev
   builds and alphas wrote.
2. **Each release that writes `treatment/1` adds to what the legacy read must
   cover.** [26 B17](../26-open-questions.md) made this argument about Package,
   and it applies here unchanged. The legacy read is permanent either way,
   because backups exist (§1.7). What a delay changes is how much the legacy
   read has to cover, and how many people have learnt the old nouns before
   the new ones arrive.
3. **P12A would build its editor work twice.** [P12A](35-p12a-the-look.md) adds
   section jumps and an identity header to the editors, and the phone rules to
   every library panel. This phase replaces the Treatment editor, adds a Setting
   editor with Scenarios inside it, and rebuilds the start form. Running P12A
   first means building those surfaces to the look and then rebuilding them to
   the new nouns.
4. **R4 reads the corpus, and this phase changes it.**
   [03](../03-data-model.md), [04](../04-schemas.md), [10](../10-ui-surfaces.md)
   and [15](../15-world.md) all change at P17.0. R4 checks completeness against
   the 1.0 corpus, so it now waits on this phase as well as on P12A and P16.

**Against it:** P12A is ready, and this phase delays it. P16's sitting AA is
also still unwalked, and AA's rows mention Treatments. §3.1's AB0 is written to
be done **before** P17.1 lands for that reason, and AA's notes gain a dated
line saying that AA walked after P17 meets Settings where it says Treatments
(§2, P17.6).

### 0.2 What the code is today — audited 2026-12-20, at `0802c9b`

Facts the stages build against, with where each was read:

- **`Treatment` is `storyengine.treatment/1`**
  (`packages/shared/src/schema/treatment.ts`) with `blurb`, `framing`, `tone`,
  `writingSamples`, `lore`, `cast`, `openings`, `hooks`, `hookPacing`,
  `stagingNotes` and `modeHints`. **`Setup` is `storyengine.setup/1`**
  (`packages/shared/src/schema/setup.ts`) with `mode`, `treatment: Ref | null`,
  `preset`, `cast { personaOptions, partyDefault, narrator }`, `lore`,
  `openings`, `hooks`, `goals`, `hookPacing`, `stagingNotes`, `storySoFar` and
  `spentHooks`. A `Ref` carries an `id` and a `name` and **no schema**, so a
  Setup's reference to a Treatment resolves by id alone. §1.7 depends on this.
- **A session links its treatment and reads it live.** `session.treatment` is an
  id that is resolved every turn (`packages/server/src/sessions/types.ts`,
  since P5.6), for the reason given for `cast`: *fixing a typo in the world
  should reach the story*. `session.setup` is a copy.
- **What reads a Treatment each turn:** the preset slot
  `{ of: 'treatment', part: 'framing' | 'tone' }`
  (`packages/shared/src/schema/preset.ts`, collected in
  `packages/server/src/assembly/collect.ts`); the writing-samples carrier
  `from: 'treatment'`; the illustration fragments, which read the tone; and
  hook pacing, where the Setup's value wins over the Treatment's
  (`packages/server/src/sessions/hooks.ts`).
- **What reads a Treatment at creation:** the hook pool, in the order
  treatment, setup, lorebooks, session (`packages/server/src/sessions/hook-pool.ts`),
  and the lore list. **Nothing plays a Treatment's openings**
  ([03 §6](../03-data-model.md)), and **`CastEntry.billing` is written by the
  importers** (`packages/server/src/import/sweep.ts`) **and read by nothing at
  creation**. So two of a Treatment's fields already belong to the game rather
  than the world, and the code has never consumed them there.
- **Freeform's premise sits in `mode.config`**, reached through the
  `{ of: 'setup', field }` slot. It is the nearest thing the engine has to a
  Scenario's premise, and §1.5 says how the two meet.
- **World contribution offers a World's Treatment members**, and chooses one
  when the World holds exactly one (`packages/server/src/library/worlds.ts`,
  `packages/client/src/play/world-start.ts`). A World with exactly one Setup
  starts through it ([26 B17](../26-open-questions.md), the owner's answer of
  2026-10-12).
- **Imports.** A SillyTavern card's `scenario` text becomes a Treatment named
  *Scenario: …*, and cards with the same text share one Treatment
  (`packages/server/src/import/sillytavern/card.ts`). An Aventuras
  `VaultScenario` becomes one Treatment, with its `linkedLorebookId` as
  `treatment.lore` (`packages/server/src/import/aventuras/vault-scenario.ts`).
  The exporter writes a Treatment back out as an Aventuras scenario and as a
  card (`packages/server/src/export/writers.ts`).
- **The release check** (`packages/shared/src/schema/world-release-check.test.ts`)
  pins the treatment and setup artefacts by content, with
  [26 B20](../26-open-questions.md)'s `MediaRecipe` as its second named
  exception. `tools/repo-shape.test.ts` and
  `packages/shared/src/schema/registry.test.ts` both assert **six** portable
  kinds.
- **The app's configuration screen is *Settings***, at `/settings`, with that
  heading. This is the collision [04 §6](../04-schemas.md)'s rename note named.
- **Scale:** 54 non-test server files and about 30 client files mention
  *treatment*. Most of them are imports, links and labels, not logic.

---

## 1. Decisions this plan has to make

### 1.1 The shapes

```ts
interface Setting {
  schema: "storyengine.setting/1"
  id: string
  name: string
  /** One line for a library card. Optional; the card falls back to the summary's
   *  first sentence. Never injected. */
  blurb?: string
  /** What this setting is, and how its books are meant to be used. Shown to the
   *  person on the Setting's page and at the start form; injected every turn
   *  through its own slot, and budgeted like any other block. Roughly one
   *  lorebook entry long — the editor says so, and does not enforce it. */
  summary: string

  lore: LoreLink[]                 // where the world actually lives
  /** The setting's recurring people. Offered at the start form, never seated by
   *  themselves — a Scenario's cast is what seats. */
  cast: CastEntry[]
  /** World-scale turns: the war over the island, the succession. */
  hooks: PlotHook[]
  /** The style this setting is played in unless something below overrides it. */
  treatment: TreatmentChoice | null
  scenarios: Scenario[]
  modeHints: { modeId?: string; config?: unknown }

  tags, tagIds, media, provenance, generated, metadata   // as every kind
}

interface Scenario {
  /** Stable within its Setting, and never reused after a delete. */
  id: string
  name: string
  blurb?: string
  /** The situation: who you are, what is wrong, where it starts. Injected every
   *  turn through its own slot. The old `framing`'s heir. */
  premise: string
  openings: Openings
  /** Billing for this game. `party-option` and `persona-option` are offered;
   *  what happens to `npc` billing at creation is `npcSeating`'s. §1.5. */
  cast: CastEntry[]
  /** Whether the `npc`-billed cast is seated when a session starts: not at all
   *  (the default), seated, or seated with the status `dead`. A Setup may
   *  override it. §1.5. */
  npcSeating?: "none" | "seated" | "seated-dead"
  hooks: PlotHook[]                // additional to the Setting's
  goals: Goal[]
  storySoFar?: string
  spentHooks?: string[]
  treatment?: TreatmentChoice      // absent = the Setting's
  modeHints?: { modeId?: string; config?: unknown }
}

interface Treatment {
  schema: "storyengine.treatment/2"
  id: string
  name: string
  blurb: string
  tone: TreatmentTone              // unchanged from /1
  writingSamples?: WritingSample[]
  stagingNotes?: string
  hookPacing?: HookPacing
  tags, tagIds, media, provenance, generated, metadata
}

/** A Treatment named, or carried. The second is how a one-off style lives
 *  without a library object, and how a treatment/1 upgrades (§1.7). */
type TreatmentChoice =
  | { ref: Ref }
  | { inline: Omit<Treatment, "schema" | "id" | "tags" | "tagIds" | "media"
                              | "provenance" | "generated" | "metadata"> }

interface Setup {
  schema: "storyengine.setup/2"
  id: string
  name: string
  blurb: string

  setting: Ref | null              // null = start bare, a character and nothing else
  /** One of the Setting's scenarios by id, or a scenario of the Setup's own. */
  scenario: { id: string } | { inline: Scenario } | null
  treatment?: TreatmentChoice      // absent = the Scenario's, then the Setting's
  mode: { id: string; config: unknown }
  preset: Ref | null
  cast: {
    personaOptions: Ref[]          // narrowed from the Scenario's offer, or its own
    partyDefault: Ref[]
    narrator: Ref | null
  }
  /** Overrides the Scenario's `npcSeating` when present. §1.5. */
  npcSeating?: "none" | "seated" | "seated-dead"
  /** Beyond what the Setting links. */
  lore: LoreLink[]

  tags, tagIds, media, provenance, generated, metadata
}
```

**What leaves each object, and to where.** Everything below is moved, not
invented:

| Was on | Field | Now on |
|---|---|---|
| Treatment | `lore`, `cast`, `hooks`, `modeHints` | Setting |
| Treatment | `framing` | Scenario `premise` |
| Treatment | `openings` | Scenario |
| Treatment | `tone`, `writingSamples`, `stagingNotes`, `hookPacing` | Treatment (unchanged) |
| Treatment | `blurb` | Treatment, and a Setting's optional `blurb` |
| Setup | `openings`, `hooks`, `goals`, `storySoFar`, `spentHooks` | Scenario |
| Setup | `hookPacing`, `stagingNotes` | the Setup's `treatment` override |
| Setup | `treatment` | `setting`, plus `treatment` as a `TreatmentChoice` |
| — | `summary` | Setting, **new** |

**The invariant, restated.** [03 §4](../03-data-model.md)'s *a Treatment contains
no world facts* becomes three sentences, one per kind, and none needs bold:

> **A Setting describes its world once, in `summary`, and links lore for the
> rest. A Scenario describes a situation, not a place. A Treatment describes no
> world at all.**

The first sentence is a deliberate concession, and the owner asked for it.
`summary` is a world fact held outside a lorebook. It is bounded to about one
entry, it is the only one allowed, and it has a job no book entry does well:
telling the person what the setting is, and telling the model how the linked
books fit together. The risk is drift between the summary and the books. The
concession limits that risk by being singular, and the editor keeps its
existing behaviour that *add a location* creates a lorebook entry
([03 §4](../03-data-model.md)), so the summary does not grow into a world book.

### 1.2 A Scenario lives inside its Setting

**Embedded, not a library kind.** The owner's analogy is the deciding argument:
a card's first messages travel inside the card, and a setting's scenarios travel
inside the setting. Under this model a Scenario without a Setting is
incoherent, because its premise and cast assume a world. Making it a library
object would bring back the reference-resolution and dangling-link cost that
embedding avoids, and would gain nothing.

- **Addressing is `(setting id, scenario id)`.** Scenario ids are stable,
  unique within their Setting, and never reused, so a Setup or a session that
  names one keeps naming it through edits and reorderings.
- **A Setup can carry a Scenario inline** (`scenario: { inline }`). This is how
  *make a setup from here* ([P15](33-p15-setup-from-a-turn.md)) writes its result
  without editing a Setting the person did not ask to edit (§1.6), and how a
  `setup/1` upgrades (§1.7). ***Add to the setting*** promotes an inline Scenario
  into its Setting's list. This is the same loop as an expanded seed promoted to
  a written opening ([03 §6](../03-data-model.md)): the result stays where it was
  made until a person decides it belongs to the source.
- ***Copy to another setting*** covers the rare case of one situation in two
  worlds. It copies, and does not link.
- **The library shows Scenarios under their Setting**, on the Setting's page and
  in the start form. Search finds a Scenario by name and opens its Setting at
  that Scenario. A Scenario has no panel of its own.

### 1.3 A treatment override replaces the whole treatment, at each level

**Precedence: Setup over Scenario over Setting, and the first one present
wins whole.** There is no field-by-field merge. The question this must answer
quickly is *why is this session in present tense?*, and with whole
replacement the answer is a single place. A merge across three levels would
need a provenance view to answer it, and a person would be debugging their own
library.

- **Inline exists so an override does not need a library object.** *This game,
  but in first person* is one field. Requiring a named Treatment for it would
  fill the library with near-duplicates. The editor creates an inline override
  as a copy of the Treatment in force, opened for editing, so whole replacement
  never makes a person retype the fields they did not mean to change.
- ***Save as a Treatment*** turns an inline style into a library Treatment and
  replaces the inline choice with a reference to it. ***Detach*** does the
  reverse.
- **A session records the resolved Treatment it started with.** If the
  resolved choice was a reference, the session keeps a link and reads it live,
  as `session.treatment` does today. If it was inline, the session keeps a
  copy. The live-link rule exists so that editing the world reaches the story,
  and a style edit should reach it for the same reason.

### 1.4 The summary, and the slots that carry what `framing` carried

`framing` was one slot carrying two things. It now becomes two slots, and the
built-in pack gets both:

- **`{ of: 'setting', part: 'summary' }`**: the Setting's summary.
- **`{ of: 'scenario', part: 'premise' }`**: the premise of the Scenario the
  session started from.
- **`{ of: 'treatment', part: 'framing' }` keeps being read**, as the premise,
  because that is the nearer meaning: *how this world is used here*. A preset
  written before this phase keeps working, and its framing slot fills with what
  it filled with before. The built-in pack stops using it. `part: 'tone'` is
  unchanged.

The two new arms widen the preset block source's union. Preset is `/0`
([04 §8.5](../04-schemas.md)), so the widening is allowed. **Opening that
union is already owed before beta** ([work plan §8](01-work-plan.md),
under [26 B16](../26-open-questions.md)'s answer). This phase does it if
nothing has done it first, so the two new arms land in an open union.

**Budget.** The summary is a new block that is always present. It is budgeted
like the framing it partly replaces, and the default pack orders it above the
retrieved lore, because its job is to orient the reading of that lore.

### 1.5 Cast, hooks, goals and the premise: one home each

- **Cast.** A Setting's `cast` is its recurring people, and it is **offered,
  never seated**. They appear in the start form's character picker with their
  billing, and nothing more happens. A Scenario's `cast` is this game's
  billing. ***What its `npc` billing does at creation is the owner's answer of
  2026-12-20***, and it answers [26 B19](../26-open-questions.md)'s missing
  *cast that is not a party*. The Scenario carries a three-way `npcSeating`,
  and a Setup can override it:
  - **`none`, the default.** The NPCs are listed on the Scenario and nothing
    happens at creation, which is how sessions behave today.
  - **`seated`.** Each `npc`-billed actor is seated in the session's cast, not
    made a party member. This is the *who is here* that B19 asked for.
  - **`seated-dead`.** Each is seated with the status `dead`, one of the cast
    statuses sessions already have (`alive`, `dead`, `departed`, in
    `packages/server/src/sessions/cast.ts`). The model knows the person
    existed, and the cast does not treat them as present. The owner's reason
    is the World's future continuity ([15 §4](../15-world.md)): a scenario set
    after someone's death in a shared world can say so without deleting them.
    A dead seat contributes no greeting ([26 B18](../26-open-questions.md)).

  The default is `none` so that an upgraded or imported Scenario starts the way
  it did before this phase. A `setup/1` upgraded to `/2` has no override, and
  its Scenario has `none`.
- **Hooks.** A Setting's hooks are world-scale and a Scenario's are
  situational, and the pool is their union. The pool order becomes Setting,
  Scenario, lorebooks, session, which is the current order with the Setting in
  the treatment's place and the Scenario in the setup's. **Hook identity**
  ([15 §5.1](../15-world.md)) gains two carriers, `{ kind: 'setting', id }` and
  `{ kind: 'scenario', settingId, scenarioId }`. Existing `{ kind: 'treatment' }`
  and `{ kind: 'setup' }` identities in sessions and `spentHooks` are read as
  their upgraded carriers (§1.7), so a hook that fired before the upgrade does
  not fire again after it.
- **Goals, `storySoFar`, `spentHooks`**: on the Scenario. They describe a
  situation, and they were on Setup only because Setup was the only object at
  that level.
- **The premise and Freeform's wizard.** When a Scenario is chosen, Freeform's
  required *premise* field is **prefilled** from `Scenario.premise`. It is
  prefilled, not bound ([00 §3.1](../00-stance.md)), and the person can still
  edit it. The `{ of: 'setup', field: 'premise' }` slot keeps reading the
  wizard's answer. Merging the two premises into one field is §6's question,
  not this phase's.
- **Openings and [26 B18](../26-open-questions.md).** B18's rule is restated
  without changing its decision: *when the Scenario a session starts from
  carries a written opening, that opening is turn 1, and the cast's greetings
  are not used*. Openings were on Setup only because Setup held the
  situation, and B18 ruled on the situation.

### 1.6 What is left on Setup, and the three ways a session starts

Setup/2 holds **choices**: which Setting, which Scenario, which Treatment if not
the default, which mode with what config, which preset, who you play. It holds
no content of its own except an inline Scenario or Treatment when someone made
one. That is the owner's definition: *the full set of things associated with a
ready-to-play session*.

**There are three ways to start, and they converge on one form:**

1. **From a Setting**: pick a Scenario (or none), see the Treatment in force and
   optionally override it, then pick mode, preset and persona. ***Save as a
   setup*** writes those choices.
2. **From a Setup**: the same form, prefilled from the Setup.
3. **From a World** ([P16.2](34-p16-world.md)): the World's single Setup if it
   has exactly one (the owner's 2026-10-12 rule, unchanged); otherwise its
   single Setting if it has exactly one, replacing the current *single
   Treatment* rule word for word; otherwise nothing is prefilled.

**A Setup with `setting: null` stays valid.** It is the SillyTavern case: a
character, a preset and a mode, with no world. Removing that case would turn
the reframe from a clarification into a restriction.

***Make a setup from here*** ([P15](33-p15-setup-from-a-turn.md)) writes a Setup
with an **inline Scenario** condensed from the story so far, named after the
session's Setting. It writes no Treatment unless the session's pacing dial or
staging notes differ from those of the Treatment in force; if they do, it
writes an inline override. It does not change the Setting. *Add to the
setting* is one click away (§1.2), so the person decides.

### 1.7 The upgrade: in memory, by schema id, keeping every id

This follows [P16 §1.1](34-p16-world.md): **read both, write the new form, and
keep the old read as long as anything might hold the old shape**, which given
backups means indefinitely. It differs from P16 in one way: the kind of the
object changes.

**`treatment/1` is read as a `setting/1` with the same id**:

| `treatment/1` | `setting/1` |
|---|---|
| `id`, `name`, `blurb`, `lore`, `cast`, `hooks`, `modeHints`, tags, media, provenance, metadata | the same fields |
| `tone`, `writingSamples`, `stagingNotes`, `hookPacing` | `treatment: { inline: … }` |
| `framing`, `openings` | `scenarios: [{ id: 'framing', name, premise: framing, openings, … }]`, **only when either is non-empty** |
| — | `summary: ''`; the editor shows a prompt to write one, and the start form uses the blurb instead until it exists |

**One object in, one object out.** This is what keeps it an in-memory upgrade
in the sense of [04 §2](../04-schemas.md), and not an import that creates
objects. Extracting the inline style into a library Treatment is the
person's ***Save as a Treatment***, not a migration step. A migration that
wrote Treatments nobody asked for would fill every upgraded library with one
Treatment per Setting, all named after their Settings, which is the opposite of
reuse.

**`setup/1` is read as a `setup/2`**: `treatment` becomes `setting` with the
same id, because after the upgrade that id names a Setting. The Setup's own
`openings`, `hooks`, `goals`, `storySoFar` and `spentHooks` become
`scenario: { inline }`, **unless** all of them are empty and the Setting has a
`framing` scenario, in which case the Setup names `{ id: 'framing' }`. Its
`hookPacing` and `stagingNotes` become an inline treatment override that copies
the Setting's inline style with those two fields replaced, so the resolved
style is what `setup/1` would have produced.

**Sessions are internal** ([04 §1](../04-schemas.md)), so the session record is
free to change. **It is still read in place, not healed**, because a heal would
need the session lock ([`sessions/types.ts`](../../../packages/server/src/sessions/types.ts)'s
reason for optional fields). A session whose `treatment` names an id that is
now a Setting reads it as its `setting`. A session with a setting and no
scenario reads the `framing` scenario's premise if the Setting has one. The
resolved treatment is the Setting's. **The next turn's prompt is the same as
the last turn's before the upgrade**, and the phase's CI test (above) holds
every fixture to that.

**The folder.** A `treatment/1` body lives at
`library/treatments/<slug>/treatment.json`, and from this phase on that folder
also holds `treatment/2` bodies, which are real Treatments. **The kind is
decided by the body's schema id, not by the folder**, in that one folder and
nowhere else. The first write to an upgraded object moves it to
`library/settings/<slug>/setting.json`, with its history, taking a fresh slug
if the old one is taken and keeping its id. That is
[P16 §1.1](34-p16-world.md)'s move rule, reused. The trash keeps
`treatments` as a kind, and a restored `treatment/1` entry lands as a Setting.
The backup reader routes by body schema in the same way. **This is the one
place where the layout reads a body to choose a kind**, and the layout code
gets a dated comment saying so, because it breaks the rule that a folder names
its kind.

**What an older build does with what this phase writes**, the question every
schema change has:

| A P17 build wrote | An older build |
|---|---|
| a data directory | will not open it if identified (the stamp). An unidentified dev build cannot place `library/settings/` and does not see the Settings; it reads a `treatment/2` as an unknown schema and skips it |
| a backup archive | imports everything else and reports each Setting and each `treatment/2` as unknown |
| a `.seworld` | brings in what it knows: actors, lorebooks, presets. It does not bring in Settings, `treatment/2` or `setup/2` |

P16.3g's practice applies: the publish review says which builds can read the
file, and this phase updates that sentence.

### 1.8 The name collision with the Settings screen — *Configuration*

[04 §6](../04-schemas.md)'s second reason against *Setting* still applies: the
configuration screen is *Settings*. ***The owner's answer, 2026-12-20: rename
it Configuration, with `/settings` and `/config` both redirecting.*** The
screen's heading and navigation label become *Configuration*, and its route
becomes `/configuration`. `/settings` redirects so existing bookmarks still
work, and `/config` redirects because it is the short form people type. The
library kind keeps the name *Setting*. *(The plan had recommended
Preferences, and the owner chose Configuration instead.)*

### 1.9 Imports and exports: the source vocabularies now line up

- **SillyTavern card `scenario`**: becomes a Setting with that text as its only
  Scenario's premise, an empty summary, and the card's character in the
  Scenario's cast. This replaces the *Scenario: …* Treatment. The sharing rule
  is unchanged: cards in one sweep with the same text share one Setting. The
  text usually mixes world and premise, and putting it in the premise is the
  correct default for that. An imported Setting has an empty summary, and the
  person is prompted to write one.
- **Aventuras: one `VaultScenario` becomes one Setting by default, and the
  import can put a scenario into an existing Setting instead.** This is the
  owner's answer of 2026-12-20. The plan had proposed grouping by
  `linkedLorebookId`, and the owner chose the predictable default plus an
  explicit choice. By default each `VaultScenario` becomes a Setting holding
  one Scenario: the linked book becomes the Setting's `lore`, the scenario's
  description becomes the Scenario's `premise`, and its `npcs` become the
  Scenario's cast with `npcSeating: none`. In the import preview, each
  scenario row also offers ***Add to a setting…***, which picks a Setting
  already in the library or one created earlier in the same import. The
  scenario then becomes one more Scenario in that Setting. Its linked book is
  added to the Setting's `lore` if the Setting does not already link it, so
  merging loses nothing. Grouping is therefore always the person's decision,
  never an inference from a shared book.
- **Exports.** A Scenario exports as a card's `scenario`, as the Setting's
  summary followed by the Scenario's premise, and as an Aventuras scenario. A
  Setting exports as an Aventuras scenario per Scenario. The exporter's
  existing warnings (hooks dropped, lore not carried) still apply.
- **`.seworld` and the closure walk** ([04 §9.1](../04-schemas.md)): a Setting
  brings its lore, its cast, its Treatment reference, and every Scenario's
  cast. A Setup brings its Setting, its Treatment reference and its preset. A
  World member that names a `treatment/1` id is read as a Setting member.

### 1.10 The release check, and the seventh kind

P16's release check exists to prove that **World** changed no other portable
schema. This phase changes two on purpose, so the test gets a dated third
exception, written in the same form as [26 B20](../26-open-questions.md)'s: the
treatment and setup artefacts are re-pinned at their `/2` form, and the test's
comment names this phase and B21. The test still proves what it was written
to prove: that World, as merged at P16, touched nothing outside `LoreScope`.
**The count of portable kinds becomes seven** in
`tools/repo-shape.test.ts` and `packages/shared/src/schema/registry.test.ts`,
and [04 §1](../04-schemas.md)'s stable tier gains Setting.

### 1.11 What this phase does not decide

- Whether Freeform's premise and `Scenario.premise` become one field (§6).
- Whether a Setting can **inherit** from another Setting, such as a city
  within a continent. This is worth wanting, it is a different feature, and
  the flat shape does not prevent it.
- Accrual and the story bible, which stay where [15 §4](../15-world.md) gated
  them.

---

## 2. Stages

The phase branch is the bare **`p17`** ([CLAUDE.md](../../../CLAUDE.md)), merged
to `main` with `--no-ff`. Each stage is a commit or a short run of commits that
the phase document cites by hash.

### P17.0 — The design, rewritten first

Docs only. **[03 §1, §4, §6, §7](../03-data-model.md)** are rewritten against
§1, with the object table at seven kinds and the ladder restated: *Rain City*
is a Setting over the Rain City lorebook, *The Fixer's Debt* is one of its
Scenarios, *Hardboiled* is a Treatment any Setting can use, and *The Fixer's
Debt, Freeform, playing Marlow, in Hardboiled* is a Setup.
**[04 §6](../04-schemas.md)** becomes Setting, with a new §6 Treatment/2 after
it. Its rename note is kept as history, with a dated note saying what the
reframe changed and why that note's reasoning still held for the object it
named. **[04 §7](../04-schemas.md)** becomes Setup/2. **[15 §2](../15-world.md)**'s
ladder is updated, **[10 §2.1](../10-ui-surfaces.md)**'s library labels are
updated, **[17](../17-authoring.md)**'s authoring flows are updated, and
**[26 B19](../26-open-questions.md)** gains §1.5's recommended answer.
[The API reference](../../api.md) is updated when P17.3 lands, not here.

### P17.1 — The schemas and the upgraders

`setting.ts` is new, and `treatment.ts` and `setup.ts` are bumped to `/2`.
`Scenario` and `TreatmentChoice` are added to `common.ts`. The registry has seven
kinds, and `kindForDirectory` dispatches by body schema in `treatments/` alone.
Emitted artefacts are regenerated, the release check is re-pinned (§1.10), and
factories are added for each kind. **Both upgraders are pure functions in
`shared`**, with tests that upgrade every fixture and compare the upgraded
objects field by field with the tables in §1.7. This is the half of the phase's
new CI test that needs no server.

### P17.2 — Storage, the index, and references

Layout: the `settings/` folder, the move-on-first-write, the trash and backup
routing (§1.7). The derived index gets links from a Setting to its lore, cast
and Treatment, from a Setup to its Setting, and from a session to its Setting.
*Used by* and the delete counts are updated, and a Treatment now lists the
Settings, Scenarios and Setups that reference it. References resolve a
`treatment/1` id to a Setting everywhere a `Ref` is followed.

### P17.3 — Creation and the turn

Session fields: `setting` (a link), `scenario` (a copy, made at creation), and
`treatment` (a link or a copy, per §1.3). The read-in-place rules for old
sessions are in §1.7. The resolution order is in §1.3. Openings and B18 as
restated are in §1.5. The hook pool order and the new carriers are in §1.5.
The preset slots, with the framing slot kept as an alias, and the built-in pack
are in §1.4. World contribution's *single Setting* rule is in §1.6. *Make a
setup from here* writes an inline Scenario (§1.6). Freeform's premise is
prefilled. **The other half of the phase's CI test lands here**: each fixture
session's next-turn prompt, assembled before and after the upgrade, must be
identical.

### P17.4 — Import and export

The card, Aventuras' one-scenario-one-Setting default with *Add to a setting…*
in the preview, exports, the `.seworld` closure and reader, and single-object
export (§1.9). The import preview names Settings where it now names
Treatments. The assistant's docs
lorebook entries that name Treatment are updated.

### P17.5 — The client

- **The library panels** are *Settings*, *Treatments* and *Setups*, in that
  order, and each panel's empty state says what the kind is in one sentence.
- **The Setting editor** has the summary first, then lore, cast, hooks, the
  default Treatment (linked or inline, with *Save as a Treatment*), then
  **Scenarios** as a list. Each Scenario opens in place with its premise,
  openings, cast, goals, hooks and optional treatment override, and has
  *Copy to another setting*.
- **The Treatment editor** shows the style fields only.
- **The Setup editor** and **the start form**, which are the same form:
  Setting → Scenario → Treatment (the one in force shown, overridable) → mode,
  preset and persona. *Save as a setup* and *Add to the setting* are both on
  the form.
- **The configuration screen** is renamed *Configuration*, at
  `/configuration`, with `/settings` and `/config` redirecting (§1.8).
- **The Scenario editor's cast section** has the three-way *NPCs at the start*
  control (none, seated, seated as dead), and the Setup form shows it with the
  Scenario's value and a way to override it (§1.5).
- **Strings**: every locale. The machine French is regenerated, not
  hand-patched, as sitting Q's errand describes.

### P17.6 — The audit

Every design note is checked against the code, which is the P16 final audit's
method. Checked: [the API reference](../../api.md), the user guide, the
changelog entry the next release owes, the release check's recorded answer
(§3.3), sitting AA's dated note about walking it after P17, and the refile
(this document moves to 35, P12A to 36) with `--rewrite` over the corpus.

---

## 3. Verification — the P17 exit gate

### 3.1 The critical list, and why each row is on it

This is derived using [manual testing §0](05-manual-testing.md)'s three-clause
criterion and registered there as **sitting AB**. That is the next pair after
AA, by AA's own rule.

| # | Check | Why it is critical |
|---|---|---|
| 1 | **The upgrade, on an install that had Treatments and Setups.** Every Treatment opens as a Setting with its style and its framing scenario. A Setup starts. A session started under an old Treatment plays its next turn, and the workbench shows the same framing and tone blocks as the turn before the upgrade. A trashed Treatment restores as a Setting. A pre-P17 backup and a pre-P17 `.seworld` import on a second install. | (ii) and (iii). A migration of portable kinds strands authored work if it is wrong, and only an install with real history can show that. The CI test proves it on fixtures, not on a person's library. |
| 2 | **The nouns, read cold.** Someone who has not read the design (or the owner, deliberately reading as a stranger) writes a Setting with two Scenarios, extracts its style into a Treatment, applies that Treatment to a second Setting, and starts a game from each. Does the start form read without explanation? | (i). This is the phase's reason for existing, and only a person can judge it. |
| 3 | **Settings and scenarios, arriving.** An Aventuras vault with three scenarios imports as three Settings, each with one Scenario. Importing it again with *Add to a setting…* chosen for two of the rows puts those two into one existing Setting, and that Setting's `lore` gains their books. A SillyTavern card with a `scenario` imports as a Setting whose one Scenario has that premise. | (ii). Import is how most libraries are populated, and a wrong grouping would set the shape of every imported library. |
| 4 | **Desk work: the release check, recorded.** §1.10's re-pin, with its exception named, is written into §3.3 and [work plan §0.2](01-work-plan.md). | It is the record that the seventh kind and the two bumps were intended. |

### 3.2 The remainder, which extends the standing list

- The Setting editor with a dozen Scenarios: does the list stay usable?
- The start form and the Setting editor on a phone, under
  [P12A](35-p12a-the-look.md)'s rules once those rules exist.
- A Scenario round-trips through a card export and back into another install.
- The machine French for the three nouns, read by someone who reads French.
- *Configuration*: bookmarks to `/settings` and `/config` both land on it.
- A Scenario seated as dead: the cast panel shows each NPC as dead, no greeting
  plays for them, and a turn's prompt mentions them as dead and not as present.

### 3.3 What was answered

*Empty until the sitting is walked. Results are written here and never into
§3.1's rows.*

---

## 4. Not this phase

Accrual and the story bible ([15 §4](../15-world.md)) are not part of this
phase. Neither is Setting inheritance (§1.11).

## 5. Out of scope, deliberately

- **Renaming Treatment again.** The style half keeps the name that suits it.
  This phase removes the reason the name was hard to understand. It does not
  replace the name.
- **A Scenario library panel.** Scenarios are found through their Setting and
  through search (§1.2).
- **Healing session files on read** (§1.7).

## 6. What only the revisit can settle

- **Should Freeform's premise and `Scenario.premise` become one field?** The
  argument for merging is that a person sees two premises. The argument
  against is that a wizard answer is the mode's, and the mode contract says
  the host does not interpret it.
- **Does a Setting's offered cast earn its place**, or does every real library
  bill its people on Scenarios and leave the Setting's cast empty? If the
  latter, the field folds into the Scenarios at the next version.
- **Is "about one lorebook entry" the right size for `summary`?** This can only
  be measured on real Settings, against the budget.
