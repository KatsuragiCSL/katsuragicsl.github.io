---
title: "Chrome Manifest V3's declarativeNetRequest is Turing-complete in 2 JSON rules"
subtitle: "Zero JavaScript, zero service workers, zero servers—just two static regex redirect rules (plus one display rule) running a universal computer in Chromium"
date: 2026-12-07T02:45:00+08:00
categories: ["mathematics"]
tags: ['chrome', 'turing-complete', 'computation']
---

> Read the full LaTeX paper here: [declarativeNetRequest is Turing-complete (PDF)](/papers/dnr-is-turing-complete/), or on [arxiv](https://arxiv.org/abs/2612.11089).
> Code, visual browser demo extension, and Lean 4 proofs: [github.com/KatsuragiCSL/dnr-is-turing-complete](https://github.com/KatsuragiCSL/dnr-is-turing-complete) (or download [dnr_turing.py](/dnr-is-turing-complete/dnr_turing.py) and [run_demos.py](/dnr-is-turing-complete/run_demos.py) directly).

### TL;DR - look how to do a multiplication with declarativeNetRequest rules in action

![](/dnr-is-turing-complete/unary_mul.gif)

Chrome Extensions Manifest V3 replaced the old `webRequest` blocking API with `declarativeNetRequest` (DNR). Instead of running extension JavaScript on every request, you hand the browser a static JSON list of match-and-redirect rules evaluated natively with Google's RE2 regex engine—linear-time, no backreferences, no lookarounds, no explicit loops, no mutable variables.

Under idealized unbounded-redirect semantics, **two static JSON rules** are already enough to build a Universal Turing Machine. In a real browser, adding one catch-all display rule (for **3 rules total**) plus a non-computing, state-carrying HTML `<meta http-equiv="refresh">` trampoline lets you run arbitrary-length computations with zero JavaScript, zero service workers, and zero backend servers. Every extension I built consists strictly of two files: `manifest.json` and `rules.json`.

---

### The Entire Universal Machine

The trick is to implement a **Cyclic Tag System** (Matthew Cook, 2004), a minimal Turing-complete model over binary strings `{0, 1}`. A Cyclic Tag System holds two things:

- A cyclic list of binary strings `p₀, p₁, ..., pₘ₋₁` (the **program**)
- A binary string `w` (the **data**)

At each step:
1. Rotate the program left (`p₀` moves to the back).
2. Delete the first bit of `w`.
3. If that deleted bit was `1`, append `p₀` to the end of `w`. If it was `0`, append nothing.
4. When `w` is empty, halt.

Encode `(program, data)` directly in the URL path as `http://127.0.0.1/cts/<program>/<data>`. Because DNR intercepts the request before any socket opens, `127.0.0.1` needs no server. Here is the exact `rules.json` I tested in Microsoft Edge 158 (Chromium 158):

```json
[
  {
    "id": 1, "priority": 2,
    "action": {
      "type": "redirect",
      "redirect": {
        "regexSubstitution": "data:text/html,<title>RUN:\\3\\1</title><meta http-equiv='refresh' content='0;url=http://127.0.0.1/cts/\\2,\\1/\\3\\1'>"
      }
    },
    "condition": {
      "regexFilter": "^http://127\\.0\\.0\\.1/cts/([01]*),([^/]*)/1([01]*)$",
      "isUrlFilterCaseSensitive": true,
      "resourceTypes": ["main_frame"]
    }
  },
  {
    "id": 2, "priority": 2,
    "action": {
      "type": "redirect",
      "redirect": {
        "regexSubstitution": "data:text/html,<title>RUN:\\3</title><meta http-equiv='refresh' content='0;url=http://127.0.0.1/cts/\\2,\\1/\\3'>"
      }
    },
    "condition": {
      "regexFilter": "^http://127\\.0\\.0\\.1/cts/([01]*),([^/]*)/0([01]*)$",
      "isUrlFilterCaseSensitive": true,
      "resourceTypes": ["main_frame"]
    }
  },
  {
    "id": 3, "priority": 1,
    "action": {
      "type": "redirect",
      "redirect": {
        "regexSubstitution": "data:text/html,<title>HALT:\\2</title><h1>HALT: \\2</h1>"
      }
    },
    "condition": {
      "regexFilter": "^http://127\\.0\\.0\\.1/cts/([^/]*)/(.*)$",
      "isUrlFilterCaseSensitive": true,
      "resourceTypes": ["main_frame"]
    }
  }
]
```

What each rule does:
- **Rule 1** matches when data starts with `1`: `\1` captures `p₀`, `\2` captures the rest of the program, and `\3` captures the remaining data. It rewrites the URL to `\2,\1/\3\1`—rotating `p₀` to the back and appending `p₀` to the data.
- **Rule 2** matches when data starts with `0`: same rotation `\2,\1/\3`, without appending `\1`.
- **Rule 3** (lower priority) is purely a browser display rule: in the abstract model, Rules 1 and 2 alone are universal because empty data matches nothing and terminates. In a browser, Rule 3 renders a clean `HALT` page instead of a connection error.

Because the universal ruleset is fixed at 2–3 rules, Manifest V3's 1,000-rule `regexFilter` cap never gets in the way. You install the extension once and pass any program + input in the URL.

---

### Getting Past Chromium's 20-Redirect Limit (With Zero JS)

Chromium aborts any HTTP redirect chain longer than 20 hops (`kMaxRedirects = 20` in `net/url_request/url_request.h`, `ERR_TOO_MANY_REDIRECTS`). So in an unmodified browser, pure HTTP redirects alone cannot run past 20 steps.

The workaround is the `data:text/html,<meta http-equiv='refresh' content='0;url=...'>` wrapper above. Committing a `data:` document starts a fresh navigation, resetting Chromium's redirect counter back to zero. The `<meta refresh>` tag does no branching or rewriting—it is a non-computing, state-carrying clock tick.

To speed things up, you can also emit a batched ruleset `R^(B)` (our compiler conservatively caps `1 ≤ B ≤ 18` below 20) by prepending a 1-character hop counter `0`..`B-1` to the URL path. That performs `B - 1` fast in-process HTTP redirects followed by 1 HTTP-to-`data:` trampoline redirect (`B` redirects total per navigation), raising throughput from ~14–15 steps/s to ~162–190 steps/s at the cost of multiplying rule count by `B` (e.g., 31 rules for `B = 15` Universal CTS).

One implementation detail worth noting: Chromium's `isUrlFilterCaseSensitive` defaults to `false`. Omitting it silently folded uppercase `X` and lowercase `x` into the same tape symbol until I set it to `true` explicitly.

---

### Live Runs in Microsoft Edge 158 (Chromium 158)

I wrote three compilers in [dnr_turing.py](/dnr-is-turing-complete/dnr_turing.py)—the fixed 3-rule universal Cyclic Tag machine, a direct 2-Tag compiler (`|Σ \ H| + 1` rules), and a direct single-tape Turing machine compiler (`2|δ| + 1` rules)—and verified seven single-run benchmarks on Windows 10 (build 19045) in headless Microsoft Edge 158.0.4370.61 (all timed uniformly from CDP `Page.navigate` to halt, excluding browser startup; branded Google Chrome 137+ disables the `--load-extension` CLI flag):

| Benchmark | Program | DNR Rules | Steps | Verification / Halted Output | Wall Time |
| :--- | :--- | :---: | :---: | :--- | :---: |
| **Demo 0a** | Universal CTS: `DrainDouble(3)` | **3** (exact listing above) | 80 | 80/80 CDP trace exact (peak 6 `bx` → `ε`) | 5.17 s |
| **Demo 0b** | Universal CTS: `DrainAdd(2, 3)` | **same 3** | 110 | 110/110 CDP trace exact (peak 5 `cx` → `ε`) | 8.08 s |
| **Demo 0c** | Universal CTS: `DrainAdd(2, 3)` (B = 15) | 31 (`R_UTM^(15)`) | 110 | 110/110 CDP trace exact (peak 5 `cx` → `ε`) | 0.68 s |
| **Demo 1a** | Direct 2-Tag: Collatz (n = 6) | 4 | 30 | `a` | 2.15 s |
| **Demo 1b** | Direct 2-Tag: Collatz (n = 7, B = 15) | 46 | 128 | `a` | 0.74 s |
| **Demo 2a** | Direct TM: `UnaryMul(3, 4)` (B = 15) | 781 (53 pure) | 338 | `111x1111-111111111111` (12) | 1.78 s |
| **Demo 2b** | Direct TM: `UnaryMul(2, 5)` (B = 15) | 781 (53 pure) | 272 | `11x11111-1111111111` (10) | 1.65 s |

Demos 0a and 0b ran two intentionally draining 2-Tag toy programs on the **exact same 3-rule `rules.json`** shown above, and Demo 0c ran the 31-rule batched universal extension (`B = 15`) in 0.68 s (~162 steps/s). Because checking only the final empty string `ε` would not prove that intermediate steps executed, [run_demos.py](/dnr-is-turing-complete/run_demos.py) attaches a zero-dependency CDP WebSocket listener (`Network.requestWillBeSent`) before navigating and verifies every single intermediate state (80/80 and 110/110 exact matches, including the intermediate peak configurations encoding `2 × 3 = 6` and `2 + 3 = 5`).

---

### Practical Limits and Security Reality

Real Chromium enforces finite bounds:
- **URL length**: `url::kMaxURLChars` is 2 MB (`2,097,152` characters in `url/url_constants.h`). That gives a theoretical tape ceiling of ~2 million symbols under direct redirects, or roughly half that when `<title>RUN:...` duplicates the data string (dropping `<title>` restores the ~2 MB ceiling). My tests only exercised tapes of a few hundred characters.
- **Regex budget**: Chromium enforces an internal per-rule RE2 compiled-memory limit (exposed via `UnsupportedRegexReason.memoryLimitExceeded` in `isRegexSupported()`) and caps static regex rules at 1,000 per extension. Every rule here compiles well within budget, and the universal machine only needs 2–3 rules.
- **Time overhead**: Direct TM simulation is 1:1 in step count, but each step copies the URL in `O(|URL|)` time (up to quadratic bit-cost), and going through Cocke–Minsky 2-Tag → Cyclic Tag adds exponential slowdown.

This is **not** a Chrome sandbox escape or a privacy bug—DNR still cannot read response bodies or page DOM state. One clean theoretical consequence: because 2–3 static rules are Turing-universal, **deciding whether an arbitrary Manifest V3 `rules.json` can enter an infinite redirect loop is undecidable** (by reduction from the Halting Problem).

Full formal proofs (direct single-tape TM bisimulation, 2-rule/3-rule Cyclic Tag simulation, batched trampoline equivalence, and redirect-loop undecidability) are in the [LaTeX paper PDF](/papers/dnr-is-turing-complete/), and the core regex/simulation proofs are mechanized in Lean 4 (core library only) in the [GitHub repository](https://github.com/KatsuragiCSL/dnr-is-turing-complete/tree/main/lean). If you want to watch it compute live in Chrome or Edge, load [`examples/visual-demo-ext/`](https://github.com/KatsuragiCSL/dnr-is-turing-complete/tree/main/examples/visual-demo-ext) as an unpacked extension and visit `http://127.0.0.1/t/aaaaaaa` (Collatz) or `http://127.0.0.1/tm/_q0_111x1111` (`3 × 4`).
