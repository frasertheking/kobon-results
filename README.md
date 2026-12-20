# Kobon triangles

Results from an ongoing computer search on the Kobon triangle problem: how many
non-overlapping triangles can you make with n straight lines?

Known values and bounds are collected in [OEIS A006066](https://oeis.org/A006066).
The best public collection of arrangements is the gallery by Parpalak and Utkin
([ud1/kobon-solutions](https://github.com/ud1/kobon-solutions)).

## Results

| n  | triangles | upper bound | found (2026) | file |
|----|-----------|-------------|--------------|------|
| 39 | 477 (now beaten: 480 by Parpalak–Utkin, Nov 21) | 481 | Nov 2  | [certificates/n39_477.json](certificates/n39_477.json) |
| 39 | 475 (superseded) | 481      | Oct 26 | [certificates/n39_475.json](certificates/n39_475.json) |
| 39 | 474 (superseded) | 481      | Oct 24 | [certificates/n39_474.json](certificates/n39_474.json) |
| 39 | 472 (superseded) | 481      | Oct 24 | [certificates/n39_472.json](certificates/n39_472.json) |
| 39 | 471 (ties lavaskiller's Oct 2 result) | 481 | Oct 23 | [certificates/n39_471.json](certificates/n39_471.json) |
| 40 | **500**   | 506         | Dec 19 | [certificates/n40_500.json](certificates/n40_500.json) |
| 40 | 499 (superseded) | 502      | Nov 24 | [certificates/n40_499.json](certificates/n40_499.json) |
| 40 | 497 (superseded) | 502      | Nov 3  | [certificates/n40_497.json](certificates/n40_497.json) |
| 40 | 496 (superseded) | 502         | Nov 2  | [certificates/n40_496.json](certificates/n40_496.json) |
| 40 | 495 (superseded) | 502      | Oct 21 | [certificates/n40_495.json](certificates/n40_495.json) |
| 47 | **701**   | 705         | Nov 2  | [certificates/n47_701.json](certificates/n47_701.json) |
| 47 | 694 (superseded) | 705      | Oct 30 | [certificates/n47_694.json](certificates/n47_694.json) |
| 47 | 693 (superseded) | 705      | Oct 26 | [certificates/n47_693.json](certificates/n47_693.json) |
| 47 | 692 (superseded) | 705      | Oct 26 | [certificates/n47_692.json](certificates/n47_692.json) |
| 48 | **725**   | 736         | Nov 3  | [certificates/n48_725.json](certificates/n48_725.json) |
| 48 | 724 (superseded) | 736      | Nov 2  | [certificates/n48_724.json](certificates/n48_724.json) |
| 48 | 723 (superseded) | 736      | Nov 2  | [certificates/n48_723.json](certificates/n48_723.json) |
| 48 | 722 (superseded) | 736      | Oct 26 | [certificates/n48_722.json](certificates/n48_722.json) |
| 74 | 1763 (now beaten: 1764 by Parpalak–Utkin) | 1767 | Oct 17 | [certificates/n74_1763.json](certificates/n74_1763.json) |
| 98 | 3119      | 3125        | Oct 19 | [certificates/n98_3119.json](certificates/n98_3119.json) |

**40 lines, 500 triangles (Dec 19).** One more than the 499 below. Unlike the 499, this
arrangement is not simple: lines 10, 17 and 24 meet in one point, and lines 16, 17 and 39 meet in
another (0-based indices in the file). There are no parallel lines, so the 40 lines cross in 776
points.

We took one of our 499-triangle arrangements and deleted line 17. (That 499 had been made by
adding a 40th line to Parpalak and Utkin's 39-line arrangement with 480 triangles and moving all
lines together.) The 39 lines that remain have
481 triangles in the projective plane, which is the maximum for 39 lines. We then listed the ways
a 40th line can be threaded through those 39 lines. Of 1,206 candidate routes, 124 would give 500
triangles if they could be drawn with a straight line. The one that worked passes through the
crossing of lines 10 and 24 as well as the crossing of lines 16 and 39, and goes around the
crossing of lines 10 and 26 on the other side. All 40 lines were then moved together numerically
until this arrangement was straight, with both triple points exact.

The original solution has coefficients of 4441 bits, and its crossings are too close together to
plot. The file here is a redrawing of it: the line at infinity was moved inside its cell, the
triangle sizes were evened out, and the coordinates were rounded to integers of at most 47 bits,
with line 17 rebuilt exactly through both triple points. All 780 pair determinants and all 9,880
triple determinants have the same signs as in the original, so it is the same labelled arrangement
with the same 500 triangles.

OEIS lists floor(n(n-2)/3) = 506 as the upper bound for 40 lines. Blanc's bound of 500 covers only
arrangements without triple points, so it does not apply here. Parpalak and Utkin conjecture
(arXiv:2611.03096, Conjecture 5.1) that floor(n(n-2)/3) - floor(n/6) is an upper bound for every
even n. For n = 40 that is 500, so if the conjecture holds, 500 is the maximum.

![40 lines, 500 triangles](images/n40_500.png)

Two print-ready posters of this arrangement are in [posters/40-500](posters/40-500).

**40 lines, 499 triangles (Nov 24).** On Nov 21 Parpalak and Utkin added a 39-line arrangement
with 480 triangles and a 40-line arrangement with 498 to their gallery
([ud1/kobon-solutions](https://github.com/ud1/kobon-solutions): 39-s/39-2m37p5wkx03lr and
40-s/40-1j0na3qsio4nd). Both beat our 477 and 497 below. Their 40 lines are the 39 lines plus
the line that was at infinity. Our 499 starts from their 498. That arrangement contains a bundle
of 20 lines that cross each other in a regular pattern. We kept the orientation of every triple
with at least two bundle lines, and let a SAT solver choose all the other triples again, asking
for 499 triangles. The answer differs from their arrangement in 18 triples and can be drawn with
straight lines. It is simple (no parallel lines, no triple points). For simple arrangements of
40 lines the upper bound is 500 (Blanc). Coordinates are exact integers of about 60 bits.

![40 lines, 499 triangles](images/n40_499.png)

**Far-line doubling: 39 lines / 477, 40 / 496, 47 / 701, 48 / 724 triangles.** All four
arrangements are simple (no parallel lines, no triple points) and come from one construction,
described in [notes/far_doubling.md](notes/far_doubling.md). Start from a perfect arrangement C
of m = 19 or 23 lines from the Parpalak–Utkin gallery
([ud1/kobon-solutions](https://github.com/ud1/kobon-solutions): P19-12daaceiiq6nr,
P19-12hco47xx8083, P23-23kpm7pjzyn1v). Add one line Y0 far outside C. Its triangles with C are
wedges of C, which can never be adjacent, so Y0 gets (m-1)/2 of them on alternating segments.
Then add a bundle of m (or m+1) lines running close to Y0, tangent to a conic and placed by a
linear program so that every pair crosses between the right two lines of C. Inside the thin
strip around Y0 the bundle adds m^2 (or m(m+1)) triangles and keeps every triangle of C and Y0:

- 39 = 19 + 1 + 19 lines: 107 + 9 + 19^2 = 477
- 40 = 19 + 1 + 20 lines: 107 + 9 + 19*20 = 496
- 47 = 23 + 1 + 23 lines: 161 + 11 + 23^2 = 701
- 48 = 23 + 1 + 24 lines: 161 + 11 + 23*24 = 724 (an earlier fit gave 723)

**40 lines, 497 triangles and 48 lines, 725 triangles (Nov 3).** The 24-wire bundle needs 24 rounds of crossings but the base
only leaves 23 slots, so in the 724 two rounds share a slot and waste segments. Rebuilding the end
of the bundle with triple points removes that: the second-to-last base line passes through 11
crossings of one round and the top three wires meet in one point. That gains exactly one
triangle: 161 + 11 + 23*24 + 1 = 725. The same tail on a different perfect 19-line base
(gallery P19-1tq863pkdurtf) gives 40 lines: 107 + 9 + 19*20 + 1 = 497 (10 triple points). The 48-line arrangement has no parallel lines and 12 triple
points (so it is not simple); coordinates are exact integers of about 1060 bits.

The classical doubling (Bartholdi et al.; Forge and Ramirez Alfonsin) needs an even number of
lines in the bundle, which is why it only reaches sizes 1 mod 4; using a far line with
alternating wedges removes that restriction. Coordinates are exact integers of about 190 bits.

![39 lines, 477 triangles](images/n39_477.png)

![47 lines, 701 triangles](images/n47_701.png)

![40 lines, 496 triangles](images/n40_496.png)

![40 lines, 497 triangles](images/n40_497.png)

![48 lines, 725 triangles](images/n48_725.png)

**39 lines, 475 triangles** (superseded by the 477 above). The previous best we know of is our 474 (below), and OEIS has
no value for n = 39 yet. The upper bound is floor(n(n-2)/3) = 481. The arrangement is
simple: no parallel lines and no triple points.

How it was found: from a 474-triangle arrangement found by the annealing program described
below, we deleted two lines at once and worked out exactly the best way to put two lines
back as pseudolines: 475. The resulting arrangement of pseudolines was then drawn with
straight lines from scratch, by solving for line positions that put every crossing on the
correct side of every line. The 474 came from the 470-triangle arrangement
multiline_plateau_n39_470_9fe1da3675e9e6a5 in the
[rsi-kobon-triangles](https://github.com/Rohith18p/rsi-kobon-triangles) repo.

![39 lines, 475 triangles](images/n39_475.png)

**39 lines, 474 triangles** (superseded by the 475 above). The arrangement is simple: no
parallel lines and no triple points.

How it was found: we extended lavaskiller's annealing program so that a line can be pinned
exactly through a crossing point of two other lines, which creates a triple point. While it
runs, the program can pin and release lines, so it can pass through arrangements with triple
points, which the original program cannot represent. Started from a 470-triangle arrangement
with triple points in the [rsi-kobon-triangles](https://github.com/Rohith18p/rsi-kobon-triangles)
repo (multiline_plateau_n39_470_068ffb94d6bbe4d3), one 15-minute run reached 474 and ended
with no triple points left. The lines were then rounded to integers and the triangles counted
exactly. The same program also found two different 473-triangle arrangements in its first hour.

![39 lines, 474 triangles](images/n39_474.png)

**39 lines, 472 triangles** (superseded by the 474 above).

How it was found: we ran lavaskiller's simulated annealing program (from
[lavaskiller/openmath-2026-htpeo](https://github.com/lavaskiller/openmath-2026-htpeo/tree/main/entries/hills/kobon-n39-lavaskiller))
for much longer and from many more starting arrangements than the original run. It moves
one line at a time by a small random amount and keeps the change when the number of
triangles does not drop too much. One 15-minute run, started from a 470-triangle
arrangement in the [rsi-kobon-triangles](https://github.com/Rohith18p/rsi-kobon-triangles)
repo, reached 472. The lines were then rounded to integers and the triangles counted exactly.

![39 lines, 472 triangles](images/n39_472.png)

**39 lines, 471 triangles.** *Correction, 24 October 2026:* we missed that a different
471-triangle arrangement was published first, by lavaskiller (team HTPeo) on 2 October
2026, with a Lean certificate
([lavaskiller/openmath-2026-htpeo](https://github.com/lavaskiller/openmath-2026-htpeo/tree/main/entries/hills/kobon-n39-lavaskiller)).
So 471 is not a new value for n = 39. Our arrangement was found independently and is not
the same one: it has four triple points, while theirs has none.

We started from a 470-triangle arrangement, deleted one line, and computed
exactly which way of putting one line back gives the most triangles. For this one the best
re-inserted line passes through no crossing points and gives 471. To draw it straight, the
other lines had to move slightly, while keeping the existing four triple points exact and
keeping the new line's direction in the right range.

![39 lines, 471 triangles](images/n39_471.png)

**40 lines, 495 triangles** (superseded by the 496 above). The previous best we know of is 494, and OEIS has no
value for n = 40 yet. The arrangement has two triple points, both on the same line,
and no parallel lines.

How it was found: take a 494-triangle arrangement from our search, delete one line,
and work out exactly which way of putting a line back (as a pseudoline, allowed to
pass through existing crossing points) gives the most triangles. For this base the
answer is 495, using a line through two crossing points. The rest of the
arrangement was then nudged slightly until the straight line through those two
points crosses everything in the same order. This is the same kind of move as in
Parpalak and Utkin's 50-line arrangement with 792 triangles.

![40 lines, 495 triangles](images/n40_495.png)

**47 lines, 694 triangles** (superseded by the 701 above). The previous best we know of is our 693 (below), and OEIS has
no value for n = 47 yet. The upper bound is Tamura's floor(n(n-2)/3) = 705. The arrangement
is simple: no parallel lines and no triple points.

How it was found: one more round of the same two-line move, starting from a 693-triangle
arrangement found the same way. We deleted two lines at once, worked out exactly the best way to put two pseudolines back
(694), straightened the whole arrangement from scratch and counted the triangles exactly.

![47 lines, 694 triangles](images/n47_694.png)

**47 lines, 693 triangles** (superseded by the 694 above). The previous best we knew of was
691 (Zarzuelo's general construction). The arrangement is simple: no parallel lines and no
triple points.

How it was found: the same two-line move as for the 692 below, applied twice. We started
from a 691-triangle arrangement of the standard kind (46 lines plus one added line),
annealed it, re-routed two lines to get 692, then re-routed two more to get 693. Each time
the whole arrangement was straightened and the triangles counted exactly.

![47 lines, 693 triangles](images/n47_693.png)

**47 lines, 692 triangles** (superseded by the 693 above). The arrangement is simple: no
parallel lines and no triple points.

How it was found: start from the 49-line arrangement 49-b5 in Parpalak's
[triangle-maximal-18-series](https://github.com/parpalak/triangle-maximal-18-series)
gallery and delete two lines, which leaves 676 triangles. The annealing program used for
39 and 48 lines brought it to 691. Then we deleted two lines at once and worked out exactly
the best way to put two lines back as pseudolines: 692. The resulting arrangement of
pseudolines was then drawn with straight lines from scratch, by solving for line
positions that put every crossing on the correct side of every line. Re-routing one line
at a time never got past 691.

![47 lines, 692 triangles](images/n47_692.png)

**48 lines, 722 triangles** (superseded by the 723 above). The previous best we know of is 721 (the
[rsi-kobon-triangles](https://github.com/Rohith18p/rsi-kobon-triangles) table, and
Zarzuelo's general construction), and OEIS has no value for n = 48 yet. The upper bound
in the table is Tamura's floor(n(n-2)/3) = 736. The arrangement has three triple points
and no parallel lines.

How it was found: start from the 49-line arrangement 49-b5 in Parpalak's
[triangle-maximal-18-series](https://github.com/parpalak/triangle-maximal-18-series)
gallery and delete one line, which leaves 720 triangles. A 30-minute run of the annealing
program that can pin lines through crossing points (the one used for 39 lines) brought
it to 721 with one triple point. Then, as for 40 lines, we deleted one line and worked
out exactly which way of putting a line back gives the most triangles: 722. The rest of
the arrangement was nudged slightly so that this line could be drawn straight.

![48 lines, 722 triangles](images/n48_722.png)

**74 lines, 1763 triangles.** We start from a perfect 73-line arrangement (1727
triangles) and add one line far out, beyond every crossing point, at an angle where it
closes off 36 of the outer wedges into new triangles. None of the original triangles
are lost.

The idea itself is not new. Bartholdi, Blanc and Loisel describe it, and Zarzuelo
proves that it always gains m triangles for 2m+1 lines in this situation. What's new
here is the explicit 74-line file. The classical construction gives 1752 for n = 74.
The 73-line base is a cleaned-up version of a perfect arrangement from the
[rsi-kobon-triangles](https://github.com/Rohith18p/rsi-kobon-triangles) repo.

*Update, 23 October 2026:* Parpalak and Utkin have since added a 74-line arrangement
with 1764 triangles to their gallery
([ud1/kobon-solutions](https://github.com/ud1/kobon-solutions)), so 1763 is no longer
the best known for n = 74.

**98 lines, 3119 triangles.** Same construction: a perfect 97-line arrangement (3071
triangles, a doubling from the rsi-kobon-triangles repo) plus a far line that adds 48.
The classical construction gives 3104 for n = 98, and we don't know of an explicit
98-line arrangement with more.

There are interactive pictures in [viewer/n40_495.html](viewer/n40_495.html) and
[viewer/n74_1763.html](viewer/n74_1763.html).
Download it and open it in a browser. Most of the triangles are tiny, so zoom in.

## Adding one line to a perfect arrangement

We also proved a small lemma (see [notes/single_line.md](notes/single_line.md)).
Take a perfect arrangement of n = 2m+1 lines and add one more line that doesn't pass
through any existing crossing point. The number of triangles goes up by at most m.
The only exception is a gain of m+1, which needs the new line to cross one of the
segments that isn't part of any triangle. There are 2 of these when n ≡ 1 (mod 3) and
none otherwise.

So for these arrangements, the far-out line is already the best single line you can
add. Using this as a search constraint, we checked:

* None of the 88 perfect 43-line arrangements in the Parpalak–Utkin gallery reaches
  609 triangles with one more line in general position. 608 is the current best for
  n = 44.
* No line in general position added to our perfect 73-line base reaches 1764.

Lines through existing crossing points aren't covered by the proof, but they are now
checked by computer: for each of the 88 bases we compute the best possible added
line exactly, including pseudolines and lines through crossing points. None of them
gets past 608.

## Checking a file

Every file lists its lines as integer triples (a, b, c), meaning a·x + b·y + c = 0.
The counter only needs Python:

    python3 verify.py certificates/n74_1763.json

It uses exact integer arithmetic, so there is no floating point anywhere.

For 39, 40, 47 and 48 lines there is also a list of the triangles themselves:
[certificates/n39_475_triangles.json](certificates/n39_475_triangles.json),
[certificates/n47_694_triangles.json](certificates/n47_694_triangles.json),
[certificates/n47_693_triangles.json](certificates/n47_693_triangles.json),
[certificates/n39_474_triangles.json](certificates/n39_474_triangles.json),
[certificates/n39_472_triangles.json](certificates/n39_472_triangles.json),
[certificates/n39_471_triangles.json](certificates/n39_471_triangles.json),
[certificates/n40_495_triangles.json](certificates/n40_495_triangles.json),
[certificates/n40_499_triangles.json](certificates/n40_499_triangles.json),
[certificates/n40_500_triangles.json](certificates/n40_500_triangles.json),
[certificates/n47_692_triangles.json](certificates/n47_692_triangles.json) and
[certificates/n48_722_triangles.json](certificates/n48_722_triangles.json). Each entry
gives the three lines (0-based indices into the lines file) and the corners as exact
fractions. A second script checks the list without counting anything itself:

    python3 check_triangles.py certificates/n40_495.json certificates/n40_495_triangles.json

For each listed triangle it checks that the three lines really bound a triangle (no two
parallel, not all through one point) and that no other line passes through its inside.
Such a triangle is a face of the arrangement, and different faces never overlap, so
495 passing triangles show directly that 40 lines can make at least 495.

## Status

Still searching, mainly for n = 39, 40, 44, 47 and 48, where OEIS has no value yet.
This repo only gets updated when something is verified.

Fraser King, 2026
