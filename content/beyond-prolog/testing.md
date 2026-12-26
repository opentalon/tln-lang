---
title: "Testing"
weight: 3
description: "The .tln.test framework — verify rules with given / when / expect, and search for conflicts with tln verify."
---

A ruleset that decides claims, or blocks a deployment, or reorders stock, needs to be *tested* —
not eyeballed. ISO Prolog has no standard test framework (SWI ships the non-standard `plunit`);
Tln has one built in, and it needs no database.

## `given` / `when` / `expect`

A `.tln.test` file seeds facts in a `given` block, runs a named block with `when`, and asserts on
the result:

```tln
test "greets the world" {
  given {
    record 1 type "greeting"
    attr 1 "name" "World"
  }
  when detect "Hello, World"
  expect {
    flagged 1
    label contains "Hello, World!"
    count == 1
  }
}
```

The `given` block *is* the fact schema you'd otherwise load from an external system — `record` and
`attr` triples — so tests are hermetic and fast (the runner materializes them in memory; no
`FactStore` required).

## Assertions

```text
flagged <id>            not flagged <id>
label contains "<text>"
priority == LOW|MEDIUM|HIGH|CRITICAL
count == <n>
```

A realistic test pins down exactly which records should and shouldn't fire — here, an
overdue-service detection separating active-overdue vehicles from up-to-date ones, inactive ones,
and non-vehicles:

```tln
test "Overdue service flags only overdue vehicles" {
  given {
    record 501 type "item" category "Vehicles" status "active"
    attr 501 "km" 45000
    attr 501 "last_service_km" 20000
    attr 501 "name" "Truck A"

    record 502 type "item" category "Vehicles" status "active"
    attr 502 "km" 25000
    attr 502 "last_service_km" 25000
    attr 502 "name" "Van B"

    record 503 type "item" category "Vehicles" status "inactive"
    attr 503 "km" 80000
    attr 503 "last_service_km" 10000
    attr 503 "name" "Retired Truck"

    record 504 type "stock_item" status "active"
    attr 504 "km" 99999
    attr 504 "last_service_km" 0
    attr 504 "name" "Brake Pads"
  }
  when detect "Service overdue"
  expect {
    flagged 501
    not flagged 502
    not flagged 503
    not flagged 504
    label contains "Truck A"
  }
}
```

## Running

```bash
tln test rules.tln rules.tln.test
# ==> rules.tln.test: 1 test(s)
#
# 1 passed, 0 failed

tln test rules.tln rules.tln.test -run "Overdue" -v   # filter + verbose
tln test rules.tln rules.tln.test --junit out.xml     # CI-friendly report
```

Because the engine is deterministic, a passing test *stays* passing for the same facts — the
property that makes an expert system safe to put in front of real decisions.

## `tln verify` — find the cases you didn't write

Tests check the cases you thought of. `tln verify` searches for the ones you didn't. It finds two
rules that `block` and `allow` the same target on the same record, with neither defeating the other,
and rules that never fire:

```bash
tln verify examples/talooner_review.tln
# CONFLICT  "Auto-approve safe changes" allows merge
#           "Never approve a PR with unresolved conflicts" blocks merge
#           counterexample (shrunk):
#             record 1 type "pr"
#             attr 1 "pr.mergeable" false
#             attr 1 "pr.lines_changed" 49
#             attr 1 "pr.files_changed" 4
#             attr 1 "pr.draft" false
#             attr 1 "pr.has_description" true
#             attr 1 "pr.tests_passing" true
# 1 issue
```

Verify builds candidate records from the literals in your conditions: boundary values, each
listed string plus one that matches none, and every attribute left unset. It runs each candidate
through the real engine, defeasible resolution included, so `overrides` counts. Once it finds a
conflict, it shrinks it to the smallest record that still conflicts. The counterexample is valid
`given { … }` syntax, so you can paste it straight into a `.tln.test` and decide which rule should
win.

It is a bounded search (4096 candidates by default, `--budget N` to change it). "Dead" means no
firing was found, not proven impossible. Rules it can't model yet, such as `when` rules, ML
conditions that need history, and multi-record patterns, are listed as skipped rather than
reported. It exits 0 when clean and 1 on issues, so it drops into CI next to `tln test`. Go hosts
can call the same check as `tln.Verify`.
