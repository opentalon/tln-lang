---
title: "Language Reference"
weight: 2
description: "Core blocks, values, operators, selectors, typed attributes, templates, and priorities."
---

Facts are loaded from external systems (see [the mental model](/docs/getting-started/#the-mental-model));
`.tln` files contain **blocks** that reason over them.

## Values

```tln
42            3.14                 // numbers
"outpatient"                       // strings — always double-quoted
true          false                // booleans
7 days   30 days   12 months   1 year   // durations
["health", "cancellation"]   [100, 200]  // lists
```

## Operators

```text
>  <  >=  <=  ==  !=  ~=        // comparison
+  -  *  /  %                   // arithmetic
and  or  not                   // logical
in [ … ]      not in [ … ]      // membership
contains   starts_with   ends_with   older_than   newer_than   // string / temporal
```

## Selectors

A selector picks which records a block runs over:

```tln
for records where type == "product"
  and category == "van"
  and attr "price" > 100
  and status == "active"
  and is "high_value"          // reference a define
```

## Typed attributes

Attributes are untyped by default. Declare one to have the compiler, the test runner, and
`Session.Assert` check every use of it:

```tln
attribute "recovery.pct" number where self >= 0 and self <= 100
attribute "sleep.hours"  number where self >= 0 and self <= 24
attribute "day.type"     one_of ["quality", "steady", "eased", "recovery", "rest"]
attribute "checkin.sick" bool
attribute "next_review"  date
```

The types are `number`, `string`, `bool`, `date`, and `one_of [ … ]`. A `where` clause over `self`
narrows a number, string, or date. A condition that can never hold is a compile error:

```text
in "X": `attr "recovery.pct" > 150` can never be true: attribute "recovery.pct" is declared
  number where self >= 0 and self <= 100, so "recovery.pct" is between 0 and 100
in "Y": `attr "day.type" == "recvery"` can never be true: attribute "day.type" is declared
  one_of ["quality", "steady", "eased", "recovery", "rest"]: string "recvery" is not one of its values
```

The check reads `attr "day.type"` and the bare `day.type` form alike, in every condition: block
selectors, `having`, `calculate … where`, `remediate` `if` / `while`, workflow step `when`
guards, constraints, and state machines. A declaration may also sit in a `module`
(`export attribute …`); attribute names are global, so it types that attribute everywhere. A
refinement that reads the clock (`where self <= today + 30 days`) is only checked when the
program runs, since its answer depends on the day.

The same declaration fails a `.tln.test` whose `given` facts break it, and makes
`Session.Assert` reject a bad fact with a `*tln.FactTypeError` before anything is written. The
error lists each rejected fact with its record, attribute, value, and reason. Facts a host loads
straight into its own store are not checked. Undeclared attributes behave exactly as before.

## Core blocks

### `define` — reusable conditions

```tln
define "high_value" {
  attr "amount_chf" > 10000
}
```

### `rule` — enforce a constraint (`allow` / `block`)

```tln
rule "Reject blacklisted provider" {
  for records where type == "claim"
    and attr "provider_status" == "blacklisted"
  block "approve_claim"
  reason "Provider {attr.provider_id} is on the fraud blacklist"
}
```

Swap `block` for `allow` to auto-approve. Higher `priority` wins conflicts; a `strict` rule is
non-negotiable and an `overrides "Other rule"` rule defeats a named one.

### `detect` — find patterns and flag them

```tln
detect "Over the per-visit cap" {
  for records where type == "claim"
    and attr "amount_chf" > attr "per_visit_cap"
  flag matching items
  label "Claim {item.id}: {attr.amount_chf} CHF over cap"
}
```

### `recommend` — suggest the next step

```tln
recommend "Schedule reviewer" {
  when detect "Over the per-visit cap" matches
  suggest "Route claim {item.id} to a senior adjuster"
}
```

### `combine` — optimal combinations

```tln
combine "Reorder picks" {
  for records where type == "stock_item" and status == "active"
  select 3 from records
  minimize total(attr "reorder_cost")
  subject_to total(attr "reorder_cost") <= 5000
  return id, reorder_cost
}
```

`combine` runs real multi-objective optimization (Pareto / genetic / ant-colony / ILP backends);
add more `minimize` / `maximize` objectives and `subject_to` constraints as needed.

### `untrusted` — the LLM talks, it can't decide

Declare a tool server untrusted and the compiler proves no decision ever rests on its output:

```tln
untrusted "llm"

enrich "Explain" {
  for records where type == "day"
  stale_after 12 hours
  tool "llm" "explain" { day_type attr "day.type" }
  update attr "day.explanation" from result.text
}

rule "Show the explanation" {
  for records where type == "day" and attr "day.type" == "rest"
  do show_note "day" attr "day.explanation"     // ok: display
}

rule "Bad" {
  for records where type == "day" and attr "day.explanation" contains "rest"
  do set_day_type "day" "rest"
}
```

```text
error: rule "Bad" reads day.explanation, written from untrusted server "llm"
  hint: taint: day.explanation ← enrich "Explain" (tool "llm")
```

Every attribute an `enrich` writes from an untrusted server is tainted, and so is anything an
`enrich` derives from tainted input. Reading it in a **condition** — a rule or detect selector, an
`on change` trigger, ML `features` / `trained_on` / `label_attr`, a constraint, also through a
`define` — is a compile error. Reading it for **display** — `reason`, `label`, `suggest`, `do`
arguments — is allowed.

## Templates

`label`, `reason`, and `suggest` strings interpolate `{…}`:

```text
{attr.<name>}          a record's attribute        {item.name}   the matched item
{count}                number of matches            {item.id}     the matched id
{total(attr.<name>)}   sum over matches             {avg(attr.<name>)}
{days_until(<date>)}   days until a date            {days_since(<date>)}
```

## Priorities

```text
CRITICAL   immediate action        HIGH   within days
MEDIUM     within weeks            LOW    informational
```

## Metaprogramming — compile-time macros

Tln has **compile-time macros** built into core — `defmacro` / `quote` / `unquote`, Elixir-style —
that generate rules *before* validation, so boilerplate disappears while the runtime stays pure and
deterministic. See **[Metaprogramming](/beyond-prolog/metaprogramming/)** for the full worked
example and a side-by-side with Prolog's `term_expansion`.

## Priorities and beyond

Beyond these core blocks, Tln adds **ML** (`predict`, `forecast`, `classify`, `cluster`, `find`),
**MCP orchestration** (`workflow`, `on`, `collect`, `enrich`), reactive `on change` blocks, and
integrity `constraint`s — all in **[Beyond Prolog](/beyond-prolog/)**.
