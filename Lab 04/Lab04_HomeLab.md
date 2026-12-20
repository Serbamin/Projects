# Lab 4 — The Packet Loop (Branching & Looping)

**Released:** Monday, Week 5 · **Due:** Sunday end of Week 6, 11:59 PM
**Reading:** Detmer Ch. 5 · **File:** `Lab04_PacketLoop.asm`

## Mission brief

Eight packets came down last night; two were mangled. You write the ground station's validation loop: check every packet, reject the bad ones, keep statistics on the good ones. This loop is the heart of the final project.

The loop skeleton is written for you — ESI points at the current packet, EBX counts, and the reject/advance paths are given. You fill in six short gaps.

## The one idea

**Signed and unsigned data use different jumps.** Temperature (signed) → `JL / JLE / JG / JGE`. Battery (unsigned) → `JB / JBE / JA / JAE`. Compare −73 with 382 using `JA` and the CPU swears −73 is bigger, because FFFFFFB7h is a large unsigned number.

## The TODOs

| TODO | Lines | What | Check affected |
|---|---|---|---|
| 1 | 2 | sync check → reject | `validCount` |
| 2 | 2 | checksum loop body | `validCount` |
| 3 | 3 | new minimum temp (signed, JGE) | `minTemp` → −73 |
| 4 | 3 | new maximum temp (signed, JLE) | `maxTemp` → 382 |
| 5 | 3 | new maximum battery (unsigned, JBE) | `maxBatt` → 4100 |
| 6 | 3 | TEST the low-battery bit | `lowBattCount` → 2 |

`validCount` must land on 6 (packets 5 and 6 rejected).

## Required experiment (README)

In TODO 5, use `JLE` instead of `JBE`. It still passes on tonight's data. Explain why the bug is dormant, and give one battery value (in hex) that would expose it.
* **Why the bug is dormant:** `JLE` performs a signed comparison, whereas `JBE` performs an unsigned comparison. On tonight's telemetry dataset, all battery values are within a standard positive range where signed and unsigned interpretations match, meaning `JLE` happens to produce the correct outcome by coincidence.
* **Exposing Battery Value (Hex):** A value like `80000000h` (or any unsigned value greater than `7FFFFFFFh`) would immediately expose the bug. Under signed interpretation (`JLE`), the CPU treats high-bit set values as negative numbers, causing it to incorrectly evaluate a massive unsigned battery reading as smaller than standard positive readings.
## README questions

### 1. Why does `minTemp` start at `7FFFFFFFh` instead of `0`? What goes wrong with `0` on tonight's data?
* **Sentinel Initialization:** `minTemp` is initialized to `7FFFFFFFh`, which is the maximum possible positive signed 32-bit integer. This ensures that the very first valid temperature encountered will be smaller and will correctly overwrite the initial value.
* **The Issue with `0`:** If `minTemp` started at `0`, any dataset where all temperatures happen to be positive (greater than 0) would fail to update the minimum correctly, because no valid temperature would be strictly less than `0`.

### 2. TODO 2 sums into `AL` — no `AND 0FFh` anywhere. Where is the mod-256?
* **Register Overflow:** The modulo-256 operation happens automatically at the hardware level because `AL` is an 8-bit register. 
* **Automatic Wrap-Around:** As bytes are continuously added into `AL`, any result exceeding 256 naturally wraps around within the 8-bit boundary, rendering explicit instructions like `AND 0FFh` unnecessary.

### 3. The outer loop uses `INC/CMP/JL` while the inner uses `LOOP`. Why would using `LOOP` for both be dangerous?
* **Register Conflict:** The `LOOP` instruction explicitly relies on and decrements the `ECX` register. 
* **Control Flow Breakdown:** If both the inner and outer loops used `LOOP`, the inner loop would destroy the `ECX` counter value required by the outer loop, resulting in a broken iteration count or an infinite loop.


## Submit

Push to `cisp310-labs-<username>/Lab04/`: the `.asm` file, `README.md`, and a screenshot of `ALL 5 CHECKS PASSED`. Paste the folder URL into Canvas. Canvas timestamp is the official clock.

## Grading

Builds with 0 errors · all 5 checks PASS · code quality (right instruction for the data type, comments that say *why*) · README. Point values are in the syllabus.

## Survival notes

- Infinite loop? The given `advance:` block moves ESI. Check that your reject path reaches it (`jne reject`, not a fall-through).
- Both rejected packets print `REJECTED`. If you see 8 `ok` lines, TODO 1 or 2 isn't rejecting.
