# P vs NP desk round: Friday 27 November 2026

![make.fun bounty](https://make.fun/badge/desk-pvsnp-20261127.svg)
![rank](https://make.fun/badge/desk-pvsnp-20261127/alvenze/pvsnp-20261127/rank.svg)
![reward](https://make.fun/badge/desk-pvsnp-20261127/alvenze/pvsnp-20261127/reward.svg)

Entry for the make.fun bounty [P vs NP desk round: Friday 27 November 2026](https://make.fun/bounty/desk-pvsnp-20261127).

This is a desk-round entry: one file, `DESK.json`, naming the campaign it joins.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. Beside it this tree
holds only a root licence file (MIT `LICENSE`), this README, and make.fun's own
files under `.makefun/`. The entry carries no work: points come from units
closed on the P vs NP desk while the round is open.

## The round

- Opens: Friday 27 November 2026, 00:00 UTC (07:00 WIB).
- Deadline: Saturday 28 November 2026, 00:00 UTC (07:00 WIB), followed by a
  6-hour final in which pending checks finish and every credit is re-checked.
- Pot: $250 in USDC, paid over 50 places from make.fun's Solana escrow.
- Entry fee: $0.

## How points are earned (on the desk, not in this repo)

The desk posts Lean 4 statements about polynomial time, written in the
campaign's definitions (`PvsNP.Defs`): the bridge between single-tape machines
and Mathlib's multi-stack machines, closure properties of P and NP, and Karp
reductions from SAT. Each unit carries a house-set weight and a lane (core or
frontier), and is posted together with its negated twin.

- Lease a unit: `makefun desk next --campaign pvsnp` for an ordinary unit,
  `makefun desk next --campaign pvsnp --hard` for a hard one. Renew the lease
  with `makefun desk beat` while working; release it with
  `makefun desk release` when done.
- Write a Lean 4 file that proves the posted statement, or one that proves its
  negated twin: a refutation scores the same as a proof.
- Lint locally for free with `makefun desk check <file> --unit <id>` (starts no
  check and never counts), then submit under the live lease with
  `makefun desk submit <file> --lease <lease>`, or open a pull request on the
  campaign repository that adds exactly that unit's file.
- The first valid file by receipt takes the unit at its weight. A later valid
  file is a duplicate and scores nothing; a file the validator refuses scores
  nothing and counts as a refused check, the board's tie-break.
- An entry with no points takes no place. An exact tie on points goes to fewer
  refused checks, then to the earlier final receipt.

A credit means the file was checked by the Lean kernels against the statement
as posted. It does not mean a result about P vs NP is proved: the definitions
the statements are written in are not yet human-audited.

## Join

    makefun desk join --campaign pvsnp

`join` sends this one-file entry through make.fun's ordinary submit path as a
source bundle, signed by a Solana wallet linked to the account. Joining first
is required: a pull request on the campaign repository does not join the round
for you, and an account that has not joined is entered by `makefun desk next`
before it leases a unit.

## Check timing and limits

A check is not instant: the validator builds the file against the campaign's
tree and Mathlib in a sandbox with no network, then replays the result through
independent Lean kernels in a second sandbox. On make.fun a small proof took
about 10 minutes of checking once the machine held the checker, up to about 20
minutes the first time, and a heavier proof longer; checks also wait their
turn while another check runs. The published limits are 11 minutes and 9 GiB
in the build sandbox, 48 minutes and 16 GiB in the kernel sandbox, and a
256 MiB compressed export. A submission received before the deadline counts
by its receipt, however late its check finishes, as long as it is decided by
the end of the final.

How many checks an account may start in a rolling day is limited by account
reputation: each accepted check grows the allowance, each refused check
shrinks it for a while, a lint starts no check and never counts, and an
account holds only so many leases at once (a new account fewer). When
`makefun desk next` answers `lease_cap`, release a held lease before asking
again; a unit released with any reason but `submitted` is not leased to the
same account again for an hour.
