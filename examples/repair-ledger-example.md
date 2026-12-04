# Example repair ledger

| Reported issue | Reproduction | Root cause | Fix | Verification |
|---|---|---|---|---|
| Settings button does nothing | Clicked in running build | Click handler was not connected | Added handler and persisted setting | Clicked, changed value, restarted, confirmed persistence |
| Empty input crashes app | Submitted blank form | Missing validation | Added validation and clear error message | Empty, valid, malformed inputs tested |
| User reports identical output | Compared baseline and final hashes | Repair pass made no source changes | Reopened source and implemented actual fix | Diff changed; regression test passed |

Do not mark a defect fixed merely because code was edited. Retest the original failure path.
