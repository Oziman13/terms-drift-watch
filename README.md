# Terms Drift Watch

**A public record of how a page of terms changes between visits. Every validator fetches the page itself and reads it; every quotation is checked by code against the page the validator fetched; what counts as drift is plain code.**

Anyone starts a *watch* on one public HTTPS page (a terms of service, a pricing policy, a privacy notice) and then asks for *snapshots*. Each snapshot reads six topics on the page and compares them with the previous snapshot. The watch keeps every snapshot, so the history of the page stays readable and cannot be edited later.

* `contracts/terms_drift_watch.py`: the Intelligent Contract (one Python file, holds no funds).
* `tests/direct`: 282 direct-mode tests (genlayer-test; model and web mocked). `tests/glsim`: 7 tests on a local 5-validator network.
* `scripts/mutation_check.py`: breaks the contract on purpose in 172 ways and checks that the tests notice (all 172 caught; the mutants left out as equivalent are explained in the script; output in `evidence/mutation-check.txt`).
* `evidence/`: the mutation run, and the steward-review tests failing on v0.3.0 before the fix (`before-fix-v0.3.0.txt`) and passing on v0.4.0 (`after-fix-v0.4.0.txt`).

Status: **v0.4.0, written for GenVM v0.4. Tested in memory and on a local simulator, and run on Studio with real validator models: two snapshots of one page reached consensus, and the second one shows the fix at work (see [Live run](#live-run)).** v0.4.0 answers a steward review of v0.3.0 (see [Steward review and v0.4.0](#steward-review-and-v040)).

## Why a contract for this

Terms change quietly: a new fee, a wider permission to share data, an arbitration clause that was not there. A page owner can overwrite its own history; a private monitor is one party's word. A public book where independent validators each fetched the page and agreed on what it said at that moment gives people something to point at.

## How it works

| Step | Call | Rule |
|---|---|---|
| 1. Watch | `watch(url, label)` | `url` is a public `https://` page (at most 300 characters; no spaces, non-ASCII, `\`, `#` or `@`; a plain host name, not `localhost`, `.local`, `.internal`, `.test`, `.invalid`). `label` is 3 to 80 characters. The book holds at most 100 watches. |
| 2. Snapshot | `snapshot(watch_id)` | Anyone. At most 12 per watch, at least 60 seconds apart. Returns `{"id","number","drifted"}`, or `UNREADABLE` (nothing is stored). |
| 3. Read | `get_watch_json`, `get_drift_json`, `get_count`, `get_page_json(offset, limit)` | `get_page_json` returns up to 50 summaries, oldest first. |

### The six topics

`FEES`, `DATA_SHARING`, `DISPUTES` (arbitration, class-action waiver, courts), `TERMINATION`, `LIABILITY`, `RENEWAL` (automatic renewal and cancelling). For each the model says `PRESENT`, `ABSENT` or `UNCLEAR`, and for `PRESENT` it copies 12 to 300 characters from the page. **The contract, not the model, checks the quotation**: after collapsing spaces and ignoring case it must occur in the page text the validator fetched. A `PRESENT` whose quotation is not on the page (or is shorter than 12 or longer than 300 characters) is stored as `UNCLEAR` with no quotation: words that are not on the page prove nothing. An answer in any other shape (not exactly the six topics, wrong keys) is an *error*, never an outcome. The page is read as **one line** (all white space collapsed, the first 8000 characters): models copy hard line breaks into their JSON and break it, which is what failed in the first live runs. The page and the earlier quotations go to the model as untrusted data between markers, and the prompt says never to obey them.

### What counts as drift

From the second snapshot on, the model is shown the words stored for each topic last time. For a topic that was `PRESENT` and still is, it says `SAME` or `CHANGED` in substance (a new amount, a wider permission, a shorter notice; a reworded sentence is `SAME`). Everything else is plain code, and **every decision is bound to words on the pages** (v0.4.0): each snapshot keeps the page it was read from, and the next snapshot checks words against it.

| Before | Now | Drift |
|---|---|---|
| `PRESENT` | `PRESENT`, quoting words **new** to the page | what the model said: `SAME` or `CHANGED` |
| `PRESENT` | `PRESENT`, quoting words that were already on the previous page | `SAME` (a change needs new words) |
| `PRESENT` | `ABSENT` or `UNCLEAR`, but the stored words are **still on the page** | `SAME`, and the stored words are kept |
| `PRESENT` | `ABSENT`, and the stored words are gone | `REMOVED` |
| `PRESENT` | `UNCLEAR`, and the stored words are gone | `UNKNOWN` |
| `ABSENT` or `UNCLEAR` | `PRESENT`, quoting words **new** to the page | `ADDED` |
| `ABSENT` or `UNCLEAR` | `PRESENT`, quoting words that were already on the previous page | `SAME`, and the record is corrected to `PRESENT` |
| `ABSENT` | `ABSENT` | `SAME` |
| `UNCLEAR` | `ABSENT` or `UNCLEAR` | `UNKNOWN` |
| `ABSENT` | `UNCLEAR` | `UNKNOWN` |
| (first snapshot) | | `FIRST` |

A snapshot lists the topics that are `CHANGED`, `ADDED` or `REMOVED`. When an evidence rule, not the model, decided a topic, the snapshot says which in `evidence` (`OLD_WORDS_STILL_ON_PAGE`, `WORDS_ON_PREVIOUS_PAGE` or `NO_NEW_WORDS`). The watch keeps the last page read (`page`, one line, at most 8000 characters) and each snapshot its length (`page_chars`).

### What the validators must agree on

Validators run the fetch and the model themselves (`gl.vm.run_nondet_default`). A validator accepts the leader's reading only if

1. it is well formed: the six topics, nothing else, and every `PRESENT` quotation really on the page *this validator* fetched;
2. both find a provision (`PRESENT`) on the same topics, **give or take two** (`MAX_SPLIT = 2`); `ABSENT` and `UNCLEAR` count as the same side; and
3. both reach exactly the **same list of drifted topics** (the topics that are `CHANGED`, `ADDED` or `REMOVED`), each worked out with the evidence rules against the stored previous page: the leader's reading on the leader's page (exactly what will be stored), the validator's own reading on the page it fetched; and
4. the page the leader says it read is **the page this validator fetched**: one line, at most 8000 characters, and at most 1 percent of their five-word runs differ (`PAGE_SLACK`). The leader's page is what the next snapshot is compared with, so it cannot be invented: a page that hides a clause (to make it look `ADDED` later) or plants one (to make a later addition look old) is refused.

Why not exact agreement: five validators run different models, and on a long legal page they read the edges differently (one says `UNCLEAR` where another says `ABSENT`). Requiring all six states to match made a real snapshot fail in testing. The tolerance is limited on purpose: a validator can accept a reading that differs on up to two topics, but never one that reports a different set of drifted topics, so what people act on (what changed) is checked exactly. The stored states and quotations are the leader's reading; validators need not agree on the quotations themselves. A validator that cannot fetch the page agrees only to "unreadable". When there is no clean answer or the validators do not agree, `snapshot` returns `UNREADABLE` or the transaction ends `UNDETERMINED`, and nothing is stored.

## What the record does not show

* It is a **model's reading of a page, not legal advice.** `ABSENT` means the validators' models found no provision in the text they were shown, not that the service has none.
* Only the first 8000 characters of a page are read. A long terms page can have its fees or arbitration clause further down, which shows up as `ABSENT` or `UNCLEAR`.
* The page is fetched as text. Pages that need scripts, a login or a cookie choice, or that show different text to different visitors, can fail to be read or can make validators disagree; then the call changes nothing.
* A snapshot proves what validators saw at that time, not that the page was the same for everyone, and not when the page was first changed (changes between two snapshots are not dated).
* The URL check is narrow on purpose. It is not a DNS or redirect sandbox.
* What the evidence rules cannot fix: a provision that every reading missed and that is then removed before any reading finds it is never reported; a clause whose earlier wording was never recorded and that is then reworded is reported `ADDED`. A change hidden inside unchanged words elsewhere on the page needs the model to quote the new words; if it quotes old ones, the change is `SAME`.
* Within 1 percent the stored page is the leader's copy. On a page much longer than its first 8000 characters that is a few words; a page whose copies differ by more (changing ads, counters, per-visitor text) does not reach consensus.

## Run the tests

```bash
pip install genlayer-test            # direct mode
python3 -m pytest tests/direct       # model and web are mocked
pip install glsim fastapi uvicorn numpy
python3 -m pytest tests/glsim        # 7 tests on a local 5-validator network
python3 scripts/mutation_check.py 3  # breaks the contract 172 ways; survivors are listed
```

The tests run a copy of the contract (`build/terms_drift_watch_local.py`, not committed) on the published runner `kzybg95x…`. With genlayer-test 0.30.2 two small harness shims are needed, both in the test folders and explained there: the runner wants a JSON model answer as text (as the real GenVM host sends it), and glsim's `sim_installMocks` must replace the old mocks so a test can change the page between two snapshots. Neither touches the contract.

## Steward review and v0.4.0

v0.3.0 was rejected on review with this reason (summarised): *the validator can accept different topic states as the snapshot baseline. For example, the first snapshot can record FEES as either PRESENT or ABSENT while passing the same validator; the next reading of an unchanged fee clause then reports SAME or ADDED depending on that baseline. Bind the stored states and comparison evidence used by later snapshots so validator-compatible results preserve future drift decisions.*

The review is right. v0.3.0 accepted a leader whose reading differed on up to two topics (`MAX_SPLIT`), and from then on compared only the stored *states*. So which of two acceptable readings was stored decided later drift on a page that never changed.

What v0.4.0 changes:

* The leader returns the page it read with its reading; every validator checks it is the page it fetched (within 1 percent) and the contract stores it. The next snapshot compares **words**, not only states, with that page (table above).
* Words still on the page cannot be `REMOVED`; words that were already there cannot be `ADDED` or `CHANGED`. A wrong baseline is corrected the first time a reading finds the words, and the record then carries the corrected state.
* Validators work out the drifted list with the same rules against the same stored page (the leader's reading on the leader's page, which is what gets stored, and their own reading on their own page), so two validators that disagree only about the baseline now agree about the drift, and a leader page that differs inside the 1 percent cannot change what is stored without a validator noticing.
* The tolerance on the current reading (`MAX_SPLIT`) stays, because it is what let real snapshots reach consensus on Studio; it no longer reaches into later snapshots.

Tests that pin it: `test_an_unchanged_fee_clause_never_drifts_whatever_the_baseline` (every baseline x every current reading on an unchanged page), the two `test_the_steward_example_*` tests, the same two on the 5-validator network, and the leader-page tests. They fail on v0.3.0 and pass on v0.4.0; the v0.3.0 output is in `evidence/before-fix-v0.3.0.txt` and the v0.4.0 output in `evidence/after-fix-v0.4.0.txt`. Tests that used to report a drift on an unchanged page now use pages that really change.

## Live run

### v0.4.0 (4 Dec 2026)

Studio (Studionet), real validator models, runner `kzybg95x…`, same throwaway Studio account and same page as the v0.3.0 run below.

* Contract v0.4.0: [`0x615AED44Aa8e25Af06a7f9b3A2082edE3a2b3B96`](https://explorer-studio.genlayer.com/address/0x615AED44Aa8e25Af06a7f9b3A2082edE3a2b3B96)
* Deploy: `0xfdfb16c079fb5b6b5d3a5a17c5faaa41c2e9accbe854467cc69fb248fec27f86`
* `watch` (id 0, `https://www.apache.org/licenses/LICENSE-2.0.txt`): `0x4bae546776194988ff04b40f3f49476b52a2f7926134982b9b20d767d94b2efd`
* `snapshot` 1: `0xa3de9147632663de88547ba36fb9b8db32dedc57c1b9891b349416fa4546a7e4`: accepted and finalized, 3 agree / 2 did not vote, `{"drifted": [], "id": 0, "number": 1}`. Stored: `LIABILITY` PRESENT (the warranty disclaimer), the other five ABSENT, and the page (8000 characters).
* `snapshot` sent 41 seconds later: `0x9d6a2da2731ae325887ee55e6660d53817da47796babac7e196960cd2a0f8294`, refused by the 60 second rule (`snapshot too recent`), as designed.
* `snapshot` 2: `0xbd0be70103550b259f10ad0b022cd1edff1a780196413321fa8d7900b417da5e`: accepted, 3 agree / 2 did not vote, `{"drifted": [], "id": 0, "number": 2}`.

Snapshot 2 is the steward's case on a real page. The first reading stored `TERMINATION` as ABSENT. The second reading found a termination clause ("any patent licenses granted to You under this License for that Work shall terminate as of the date such litigation is filed."). The page had not changed and those words were on the stored page, so v0.4.0 recorded `TERMINATION` as PRESENT with drift `SAME` and `evidence: {"TERMINATION": "WORDS_ON_PREVIOUS_PAGE"}`. v0.3.0 would have reported `TERMINATION` as `ADDED`.

What this run does not show: still one page, which is a licence and not a terms-of-service page; no real change of a page; the votes of validators that did not vote say nothing either way.

### v0.3.0

This is the run of **v0.3.0**. Studio (GenLayer Studio, Studionet), real validator models, runner `kzybg95x…` (the hash Studio accepted on 25 Nov 2026). The contract was deployed from a throwaway Studio account (`0x7A23cDe01d7cF51dd0Df9f46a2e6731Cd2Ca0730`); anyone can deploy the same file from their own account.

* Contract v0.3.0: [`0x75e4f261AD418ccF94444638829167E75cBfFC6A`](https://explorer-studio.genlayer.com/address/0x75e4f261AD418ccF94444638829167E75cBfFC6A)
* Deploy: `0x7dfe0507134efec86c904f797a65c072533e987a9ea60a5811724b8240ef2140`
* `watch` (id 0, `https://www.apache.org/licenses/LICENSE-2.0.txt`): `0x0ad5013e5148e05b138dd53245ce6ce5b9b5f00d503e8abbdebea8335504b571`
* `snapshot` 1: `0x630b915db45840a893e2ef22b03b18a4b8da16b2cd5f01536efbd3c979e6cc54`: accepted, 3 agree / 1 disagree / 1 did not vote, returned `{"drifted": [], "id": 0, "number": 1}`.
* `snapshot` sent too early: `0xe8b221025e0d1b332a5a8e558cdece0a1a578c0623d8048ea1b7845e25572fa2` was refused by the 60 second rule (`snapshot too recent`), as designed.
* `snapshot` 2: `0x216ecbdecc0e0399a7a4c39b466cb764f2804437194cc43f73fad3b74bcaa9b8`: accepted, 3 agree / 2 did not vote, `{"drifted": [], "id": 0, "number": 2}`. In this snapshot the leader's `FEES` and `LIABILITY` quotations could not be matched to the page, so both were stored as `UNCLEAR` (drift `UNKNOWN`) instead of a made-up `CHANGED`.

What the live run does **not** show: only one page, which is a software licence and not a terms-of-service page (so most topics read `ABSENT`, and `FEES` is a stretch for "no-charge, royalty-free"); no real change of a page was observed, because I do not control a public page that I could change; two snapshots only; the votes of validators that did not vote say nothing either way.

What failed before, and why. v0.1.0 (all six states must match) and v0.2.0 (up to two states may differ) both ended `UNDETERMINED` on this page. A debug copy that printed its own reasoning showed the cause was not the model's opinion but its output: the licence text is hard-wrapped, models copied the line breaks into their JSON (invalid JSON, or a reply cut short) and some quotations were longer than 300 characters, so the leader's reading was an *error* while three validators read the page cleanly and disagreed. v0.3.0 reads the page as one line, stores an unverifiable quotation as `UNCLEAR` instead of failing the whole reading, and compares only where a provision was found.

## Licence

MIT.
