# CmpWindowReceipt v1.0

[配布ZIPをダウンロード](./CmpWindowReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline binary comparison policy regression and minimal-repair receipts for GNU cmp 3.10, with an independent byte-window model and actual cmp verification.

## Problem

A binary header grows, a prefix exclusion changes, or a check becomes quiet/limited. An exit status of 0 then may mean only that the selected windows match. A short limit can hide a differing suffix or an EOF difference; silent mode hides diagnostics even when the files differ. A first-difference display also hides later byte differences. CmpWindowReceipt compares finite before/after policies and finds the fewest candidate policy choices that retain expressly required observations.

Example: compare synthetic ABCx vs ABCy. The original unbounded check differs; a candidate with limit 3 reports equality. The included 01 contract requires the old window equality result. The repair removes the limit and proves the restored difference. No inference that whole files match from a quiet or bounded output.

## Run

Requires Python 3.10+ standard library, installed GNU cmp (diffutils **3.10**) and locale with LC_ALL=C / ANSI_X3.4-1968. Verified on Python 3.12.16/Linux. No package installation, API, network, account or real files needed. Run from the extracted project directory (fresh output paths):

    python3 cmp_window.py plan examples/01-window-not-whole.json --out receipt.json --export replay
    python3 cmp_window.py check examples/01-window-not-whole.json receipt.json
    python3 replay/replay.py replay/recipe.json --out-dir native-output

The last command runs real GNU cmp again and emits the trace. Compare native-output/Main.stdout and Main.stderr with the exported files; diagnostic.exit_code is in trace.json. The standalone replay script carries its own verifier and requires no project imports. The packaged walkthrough is a known-good example; to verify it, use fresh output paths:

    python3 cmp_window.py check examples/01-window-not-whole.json walkthrough/receipt.json
    python3 walkthrough/replay/replay.py walkthrough/replay/recipe.json --out-dir new-output

The planner and replay process return 0 for verified successful plans/replays (even if cmp returns 1), 2 for invalid inputs/output paths or receipt mismatch, and 3 for holds. A verified cmp result of 1 means difference, not a tool failure. Any unexpected native exit status (including 2) or byte/diagnostic mismatch holds without an executable selection.

## Contract and semantics

Each JSON contract has version 1, steps (1–48), fixtures (1–6), and views (1–60). Every step has an old policy and 1–5 distinct permitted choices; choices[0] is the proposed new policy. Policies use the exact keys:

- left/right: one of fixed input slots A, B, C, S, O (same slot permitted); synthetic input is copied to temporary regular files named A and B.
- skip_left/skip_right: integers 0–512, mapped to cmp --ignore-initial=L:R.
- limit: null for no bound, or integer 0–512 mapped to --bytes=N. Zero is a real empty window.
- mode: first (default); first-bytes (-b); all (-l); all-bytes (-l -b); quiet (-s).
- locale: C.

Each fixture supplies the five streams as lowercase even-length hexadecimal (each <=256 bytes, sum <=1024 bytes), and up to 16 unique nonempty hexadecimal probes of 1–8 bytes for non-overlapping stdout occurrence counts. Arbitrary byte values including NUL, LF, CR, DEL and high bytes are accepted. No shell source, file paths supplied as inputs, stdin pipes, direct filesystem scan, suffix-number grammar, other flags, changing files, non-C locales or unlike GNU cmp versions are supported.

Each view selects fixture, stage (0 initial or 1..number of steps), metric, target and unique id. Stage 0 is an empty initial observation; later stages independently compare the fixture streams using their respective policies; there is no stream mutation or chained pipeline. Target old preserves the corresponding old observation; candidate preserves the original candidate observation; soft affects the tie-break only. At least one hard view is required. The count metric additionally specifies a probe. See 46 synthetic examples and cmp_window.py's metric list.

Observations distinguish:
- window_equal: equality of the two slices after separate skips and the optional common limit, including lengths; whole_equal: full original byte equality (computed on the bounded fixture independently), not inferred from cmp's exit status.
- coverage_complete: actual source spans cover both entire original byte arrays. left_span/right_span are zero-based half-open source intervals; outside_left_bytes/outside_right_bytes count ignored/truncated bytes.
- paired_count: logical overlap length; mismatches/mismatch_count are paired differing positions; matched_prefix_count counts consecutive equal pairs before the first mismatch. This is **not** a claim about physical reads or how far quiet/first mode ran.
- first_difference: byte event (one-based comparison position; zero-based source offsets, input-relative LF line number before the difference), or EOF event if all paired bytes match but lengths differ. eof identifies shorter temporary file A/B, first unpaired position and absolute boundary offsets (on the short side this can be the end boundary, not an existing byte), and unpaired count. EOF may coexist with earlier byte differences.
- visible_mismatch_count, eof_reported, output_hex, diagnostic (exit_code and stderr), and parts. Selected stdout, stderr, octal spacing and byte representations are modeled exactly; skipped bytes do not contribute to displayed byte/line numbers. all-differences companion cmp -l independently validates every paired mismatch and EOF under the same policy window, even for first/quiet mode; its output and diagnostic are in parts. No row is inferred from an empty quiet output alone.

The solver enumerates changes in ascending number of policy sites. Any same-depth solution must be fully compared before a minimum is awarded; secondary score minimizes changed listed views; final tie-break is lexicographic choice index. Repeated identical policies cache successful verification only within that fixture trace. Receipt is canonical-JSON contract-hash bound, with old/candidate/selected traces and explicit hard targets. The check command recomputes the complete receipt against the installed runtime. It is not a signature, security certificate, or guarantee beyond fixtures and explicit views. The cap counts candidate evaluations, default 10000; holds on cap, infeasibility, native disagreement, missing/unsupported runtime or output limits. Receipt output is limited to 6 MB; output paths must be fresh. No partial successful export on holds.

## Tests

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py

See VALIDATION.md and verification/*.json for reproducible results. The independent oracle walks absolute indices rather than using the production slice/zip model and separately formats output, verifies all-octal rows and enumerates complete vectors. The matrix actually invokes cmp with selected display and -l companion. The release test invokes the public CLI, tampers a receipt, exercises invalid inputs and reruns standalone replay.

GNU cmp is already the authoritative byte comparison command, not a competitor being replaced. Its standard options report differences or status for a single invocation. This tool adds a bounded multi-fixture regression contract, explicit window-vs-whole and coverage observations, a minimal permitted policy edit, and a checked replay receipt. SideDiffReceipt addresses text line alignment/display; DumpRowReceipt and ByteOrderReceipt address binary/numeric display or byte order. No claim of universal portability or market novelty.

Primary documentation: GNU Diffutils manual, [Invoking cmp](https://www.gnu.org/software/diffutils/manual/html_node/Invoking-cmp.html), [cmp Options](https://www.gnu.org/software/diffutils/manual/html_node/cmp-Options.html). The manual describes skip, limit, verbose, silence, prefix EOF and exit codes. Exact C-locale bytes including leading spacing and EOF suffixes were tested with GNU cmp 3.10 rather than assumed from the prose.

MIT; all retained contributor notices in LICENSE. GNU cmp is invoked as an installed external program and is not bundled.
