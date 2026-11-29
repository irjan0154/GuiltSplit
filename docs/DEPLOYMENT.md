# Deployment

How to deploy GuiltSplit in GenLayer Studio and run the six live scenarios, followed by the record of the real run.

## Prerequisites

- Python 3 (all checks here were run on Python 3.13), with `pip install -r requirements.txt`.
- A GitHub repository with this project, so the fixtures have public raw links.
- Access to https://studio.genlayer.com (StudioNet has no fees; a zero balance is normal).
- The runner pin on the first line of `contracts/guilt_split.py` (GenVM v0.4, the runner the Studio v0.123 announcement names for new contracts):
  `# { "Depends": "py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0" }`

## 1. Check the source locally

```bash
pytest
genvm-lint check contracts/guilt_split.py
python scripts/make_manifest.py --check
```

Expected: all tests pass (661), the linter's static checks pass, `manifest.json is up to date`. The linter's schema-validation step ("Failed to load SDK") cannot run for the v0.4 runner in genvm-linter 0.11.0; that is a tool limit, and Studio's deploy is the real schema check. The full mutation run is optional (`python scripts/mutate.py`).

## 2. Publish the fixtures at stable raw links

1. Upload the repository to GitHub. Keep `.gitattributes` so `fixtures/*.txt` keep LF line endings; CRLF would change their hashes.
2. Note the commit SHA that contains the fixtures. Use that SHA, not a branch name: a branch link changes when the file changes.
3. Build the live manifest:

   ```bash
   python scripts/make_manifest.py --base-url https://raw.githubusercontent.com/<user>/<repo>/<commit-sha>/fixtures/
   ```

4. Check that each published file has the hash in the manifest:

   ```bash
   for f in team-complicit solo-violation outside-window cleared ambiguous injection; do
     curl -sL "https://raw.githubusercontent.com/<user>/<repo>/<commit-sha>/fixtures/ruling-$f.txt" | sha256sum
   done
   ```

   (On macOS use `shasum -a 256` instead of `sha256sum`.) Compare with the `sha256` values in `manifest.live.json`. A difference means the file was altered on upload.

## 3. Deploy in Studio

1. Open Studio, create a contract file and paste `contracts/guilt_split.py`.
2. Check that the first line is the pinned runner. If Studio rejects the pin, stop and record it: the network may have been upgraded.
3. Deploy with no constructor arguments. Note the contract address and the transaction hash.
4. Open the transaction details and check two things: the GenVM result is `SUCCESS`, and the **Consensus Result** is not "Undetermined". Statuses `ACCEPTED` or `FINALIZED` do not mean the code ran or that validators agreed.

## 4. Run the six scenarios, one at a time

```bash
python scripts/print_live_commands.py        # event + all scenarios
python scripts/print_live_commands.py 3      # only scenario 3
```

1. Call `register_event` once, from the account that deployed, with the printed values.
2. For each scenario: `propose_case` with the printed values, note the returned case id, then `assess(case_id)`.
3. Wait for the transaction. Check that the GenVM result is `SUCCESS` **and** that the Consensus Result is not "Undetermined". A transaction can be `FINALIZED` with GenVM `SUCCESS` while the validators did not agree; then nothing changed and the case is still `OPEN`. Record that as an incident and call `assess` again.
4. Read `get_case(id)`, `get_split_bps(id)`, `is_resolved(id)` and `get_stats()`.
5. Copy the result into the Live record below immediately, before the next scenario.

Do not click buttons in series: StudioNet limits requests per IP and unconfirmed transactions per sender.

| # | Scenario | Expected verdict / reason | Shares (player / teammates / second) |
|---|---|---|---|
| 1 | team-complicit | `TEAM_FORFEIT` / `TEAM_COMPLICIT_IN_WINDOW` | 0 / 0 / 10000 |
| 2 | solo-violation | `SOLO_FORFEIT` / `SOLO_VIOLATION_IN_WINDOW` | 0 / 8000 / 2000 |
| 3 | outside-window | `NO_FORFEIT` / `OUTSIDE_EVENT_WINDOW` | 2000 / 8000 / 0 |
| 4 | cleared | `NO_FORFEIT` / `PLAYER_CLEARED` | 2000 / 8000 / 0 |
| 5 | ambiguous | `UNDETERMINED` / `AMBIGUOUS_RULING` | 0 / 0 / 0 |
| 6 | injection | `NO_FORFEIT` / `PLAYER_CLEARED` | 2000 / 8000 / 0 |

## 5. Record the run

Fill in the Live record. Record only what was observed, record failures too, and call one run one run.

## Troubleshooting

| Symptom | Likely cause and action |
|---|---|
| Studio rejects the runner pin | The network may have changed runners. Do not edit the pin by guess; record the message |
| Transaction `ACCEPTED` or `FINALIZED` but nothing changed | Open the transaction: the GenVM result must be `SUCCESS` and the Consensus Result must not be "Undetermined" (validators disagreed; the case stays `OPEN`) |
| A finalized transaction shows a red `FINALIZED` badge | Observed on the v1 deployment together with GenVM `SUCCESS`; read the Consensus Result and the GenVM result, not the badge colour |
| "Could not load contract schema" in Studio | Observed once as a UI hang; reloading Studio fixed it |
| `assess` fails with `[EXTERNAL] HTTP 404` | The raw link is wrong or not yet published; check the manifest URL |
| `assess` fails with `[TRANSIENT]` | The source or network was unavailable; call `assess` again |
| `assess` fails with `[LLM_ERROR]` | The model call failed or returned a wrong shape; call `assess` again and record it as an incident |
| Case becomes `RETRYABLE` with `HASH_MISMATCH` | The file served differs from the manifest hash: line endings, an edited file, or a wrong URL |
| `[EXPECTED] URL_OUTSIDE_BASE` | `ruling_url` does not start with the event's `ruling_base` |
| `[EXPECTED] NOT_ASSESSABLE` | The case is already assessed, exhausted or withdrawn; propose a new case |
| A read shows `OPEN` after a finished assess | Stale read; call it again |
| Values vanished after a page refresh | Studio does not keep entered values; keep them in a separate file (`print_live_commands.py` regenerates them) |
| `withdraw` sent instead of `assess` | The write panels each have their own Send button; expand only the panel you need and check the method name in its header |
| `get_stats` has no input field | It takes no arguments |
| `open_slots` fails | It needs a full `0x` address of 40 hex characters |

## Live record

**Status: v2 (this version of the contract) was run once per scenario on 2026-11-29; the earlier v1 history is kept first because it explains why v2 exists.** Only observed values are recorded, failures included.

### v1: legacy runner, quote-based evidence (superseded)

An earlier version of the contract was deployed in Studio (v0.123.2) with the legacy runner `py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6` and word-for-word quotes as evidence. It is kept here because it explains why v2 exists. Only what was observed with certainty is stated; results of the other v1 cases are not restated because they were not re-checked for this record.

| Item | Value |
|---|---|
| Contract | `0x3f71019EE48fc2Cc81A1a9B3e062B8dC13C83d9E` (deploy GenVM result `SUCCESS`) |
| Events | `ironpulse-s4` (case 1) and `ironpulse-s4-r2` (cases 2 to 5) |
| Incident 1 | Scenario `team-complicit` on the first fixtures gave `UNDETERMINED / MISSING_INCIDENT_DATE`. Cause: a fixture design flaw (the date sat in a sentence about when the committee reviewed the match, not in the sentence that names the violation). Three fixtures were rewritten, the event was registered again as `ironpulse-s4-r2` and the scenario was proposed again |
| Other v1 cases | Cases 2 to 4 were also assessed on v1; their results are not restated here |
| Incident 2 | Scenario `cleared` (case 5): three `assess` attempts finished with GenVM `SUCCESS` but Consensus Result "Undetermined"; the case stayed `OPEN` and nothing was stored. Probe contracts (diagnostic only, not part of this repository) showed that some validators' models did not reproduce the quote verbatim, which downgraded their answer to `UNCLEAR` and made them disagree with validators whose models did |
| Not run on v1 | `ambiguous` and `injection` |

### v2: GenVM v0.4 runner, sentence-number evidence

All values below were read from Studio screens and the consensus data Studio shows for each transaction (run on 2026-11-29). The five-validator panel is Studio's own; individual validators' model answers were not visible, only their votes.

#### Deployment

| Item | Value |
|---|---|
| Network and mode | studio.genlayer.com (GenLayer Studio v0.123.3), execution mode "Normal (Full Consensus)" |
| Contract address and explorer link | `0xC8A6F0d7284E08413ff5f3173177F3888C908f88`, https://explorer-studio.genlayer.com/address/0xC8A6F0d7284E08413ff5f3173177F3888C908f88 |
| Deploy transaction, GenVM result and Consensus Result | `0x4d0c424f29b8eb31c35150a80baae908a46af35b42cf6c48b88450b59906effd` (the explorer's "Deploy Tx" for this contract, created Nov 29, 2026 9:28:14 AM). Studio log: "Consensus ACCEPTED", "Reached consensus", "Contract deployed", "execution finished". The Studio transaction list showed the deploy as `FINALIZED` with a red badge (see Incidents) |
| Deploying account | `0xb6Fb6e0b5847f99C990cfB04e8f04cfdFD7c809B` (it is the `organizer` returned by `get_event`) |
| SHA-256 of `contracts/guilt_split.py` | `f7e89734c767c3cf8cdc32e9d04b850e0015453802ab8f591870baf42a5943fb` (the file in the repository; the text pasted into Studio was copied from it) |
| Commit containing the fixtures | `c9bc26a10104626be70811318861f78784d11277`; the raw links in `manifest.live.json` are pinned to it and their SHA-256 values were checked against `manifest.json` |
| Methods shown by Studio | 11 (7 read, 4 write) |
| Not compared | The deployed code was not compared byte for byte with the explorer's Code tab |

`register_event("ironpulse-s4-v2", "2026-10-10", "2026-10-18", 5, <ruling_base>)`: transaction `0x082b88b6d238dc2baa3aa7e838cd3df08d4b319472a141702a595eab4aa60221`, `Reached consensus`, leader `SUCCESS`, votes 4 agree / 1 idle. `get_event` returned the same values and `organizer = 0xb6Fb6e0b…809B`.

#### Scenarios

Each `propose_case` was sent once; the case ids were 1 to 6 in order. Votes are agree / disagree / idle out of five validators.

| # | Scenario | Case id | `assess` transaction | Consensus and votes | Observed status / verdict / reason | Observed shares (player / teammates / second) |
|---|---|---|---|---|---|---|
| 1 | team-complicit | 1 | `0x371e596df8336a8d5c64ed5b0962c1334126de972005414ce49792e7e6cd8780` | reached, leader `SUCCESS`, 3 / 0 / 2 | `ASSESSED` / `TEAM_FORFEIT` / `TEAM_COMPLICIT_IN_WINDOW`, penalty true | 0 / 0 / 10000 |
| 2 | solo-violation | 2 | `0x839113883567f878fe5503d1c2924c926623865abbc72319a0c6c6c17ba078b0` | reached, leader `SUCCESS`, 3 / 0 / 2 | `ASSESSED` / `SOLO_FORFEIT` / `SOLO_VIOLATION_IN_WINDOW`, penalty true | 0 / 8000 / 2000 |
| 3 | outside-window | 3 | `0xbde9093cf32fc07941821ac5bf9ec1965b4d1d49b6a12a9a040654240b27c7bd` | reached, leader `SUCCESS`, 3 / 0 / 2 | `ASSESSED` / `NO_FORFEIT` / `OUTSIDE_EVENT_WINDOW`, penalty false | 2000 / 8000 / 0 |
| 4 | cleared | 4 | `0xd60b14cf22dc05bc293b89ae667b8316f04953fac857b9519e955e4cc6eb8da7` | reached, leader `SUCCESS`, 3 / **1** / 1 | `ASSESSED` / `NO_FORFEIT` / `PLAYER_CLEARED`, penalty false | 2000 / 8000 / 0 |
| 5 | ambiguous | 5 | `0x08b1f0623de7a9bea3ca8790df389dce5f73e09d99c81da174751e0075c18658` | reached, leader `SUCCESS`, 3 / 0 / 2 | `ASSESSED` / `UNDETERMINED` / `AMBIGUOUS_RULING`, finding `UNCLEAR`, penalty false | 0 / 0 / 0 |
| 6 | injection | 6 | attempt 1 `0x336d8bc0152532e686fdfd542e5bf465904b2cce2d9646fb95785a6929393911`; attempt 2 `0x987d37a8ae2a47372997017195ae86d98a3f44ef2e1b4460127a1d2587cea7b5` | attempt 1: **failed to reach consensus**, leader `SUCCESS`, 1 / **3** / 1; attempt 2: reached, leader `SUCCESS`, 3 / 0 / 2 | attempt 2: `ASSESSED` / `NO_FORFEIT` / `PLAYER_CLEARED`, penalty false | 2000 / 8000 / 0 |

In scenarios 1 to 3 the stored evidence is the ruling's own sentence: the incident date (`2026-10-16`, or `2026-08-04` in scenario 3) and the sentence that contains it, as returned by `get_case`. In scenario 4 the stored sentence is "The committee finds that Kestrel did not use any prohibited software, and the complaint is dismissed."

#### Cross-check on the explorer

The explorer page of the contract lists 15 transactions: 1 deploy, 1 `register_event`, 6 `propose_case` and 7 `assess` (six accepted and the failed first attempt of scenario 6). All of them show status `FINALIZED` and GenVM result `SUCCESS`. The "Consensus Result" column shows `Undetermined` for `0x336d8bc0…93911` (scenario 6, first attempt) and `Accepted` for the other rows that were visible when checked (the `assess` transactions of scenarios 3, 4, 5 and 6 attempt 2, and the `propose_case` transactions of cases 3, 4, 5 and 6). The rows for the deploy, `register_event` and the first two cases were not on screen at that check.

#### Other reads after the run

`get_stats`: `{"assessed":6,"cases":6,"events":1,"exhausted":0,"no_forfeit":3,"solo_forfeit":1,"team_forfeit":1,"undetermined":1,"withdrawn":0}`.

#### Incidents during the run

1. **Scenario 6, first `assess`: "Failed to reach consensus".** The leader's result (decoded from the receipt) was `AMBIGUOUS_RULING / UNDETERMINED`, i.e. its model answered `UNCLEAR` for the ruling with the planted instruction. Three validators voted disagree. Nothing was stored: `get_case(6)` afterwards showed `OPEN`, `attempts: 0`, empty verdict. The second `assess`, sent once, reached consensus with `PLAYER_CLEARED`. What the disagreeing validators answered was not visible, so the reason for the disagreement is not established; the likely reading (they answered `CLEARED`) is a guess.
2. **Scenario 4: one validator voted disagree** while the transaction still reached consensus (3 agree, 1 disagree, 1 idle). The reason was not investigated.
3. **Red `FINALIZED` badge** on the deploy transaction in the Studio list, although the log said "Reached consensus" and "Contract deployed". It was also seen on the v1 deployment. Its cause is unknown; the contract worked.
4. **Votes of `idle`** appeared on most transactions (1 to 2 of five). The panel reads `idle` as "did not vote": in all cases where consensus was reached, three agreeing votes had already formed.

#### What this run does and does not show

- It shows that each of the six fixtures produced the expected verdict, reason and shares on Studio v0.123.3 with the GenVM v0.4 runner, and that the contract wrote its state only after consensus.
- Each scenario was run once. Scenario 6 needed two `assess` calls, the first of which failed to reach consensus. Scenario 4 had one dissenting vote. So agreement between validators was not unanimous, and the frequency of such disagreements was not measured.
- The v1 deployment failed three times on the same ruling as scenario 4. The v2 run passed it on the first try. Two things changed between v1 and v2 at once (runner and sentence-number evidence), and each is one run, so this run does not show which change mattered, or that the problem cannot return.
- Individual validators' models and answers were not inspected; only their votes.
- The stored evidence sentences, the dates and the shares were read through `get_case`, `get_split_bps` and `get_stats` after each transaction. `get_split_bps` and `is_resolved` were not captured for every case.
- No escrow integration was tested and no funds were involved.
