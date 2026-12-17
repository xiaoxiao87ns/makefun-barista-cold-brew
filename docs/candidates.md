# Candidates and revision notes

Gate: `/output/entry.txt` UTF-8, 1-180 characters, not all whitespace.
Judge brief (specialty coffee roaster, pairwise): subject completeness,
ratio precision, repeatability, flavor balance, crystal-clear steps.
Every candidate must carry: exact coffee grams, exact water grams, a grind
cue, a steep time, a dilution ratio, one anti-bitterness secret.

## Candidate pool (character counts measured)

- C1 (214 chars, rejected — over limit): "100g coffee + 550g water (1:5.5), coarse grind like raw sugar, steep 16h cold, strain, dilute 1:1 with water/milk. Secret: rinse paper filter with hot water first to remove papery bitterness." All five elements present, but 34 chars over the cap; trimming the secret's explanation was needed.
- C2 (223 chars, rejected — over limit): bloom version with an em dash and fuller phrasing. Over limit and the dash reads less crisp.
- C3 (194 chars, rejected — over limit): "Steep 16h cold, strain slowly, dilute 1:1... Secret: rinse filter with hot water first." Still 14 over; "strain slowly" adds no repeatable number.
- C4 (199 chars, rejected — over limit): 1:6 ratio, 90g + 540g, 18h steep. Over limit, and 18h pushes past a typical overnight window for repeatability.
- C5 (163 chars, viable but weak secret): "Cold brew concentrate: 100g coffee + 500g water (1:5), coarse grind, steep 14h cold, strain, dilute 1:2 with water. Secret: add a pinch of salt to kill bitterness." Fits, but "a pinch" is unmeasurable (hurts repeatability) and the salt trick is less credible than a bloom to a roaster judge.

## v1 (172 chars)

"Cold brew concentrate (1:5.5): 100g coffee + 550g water, coarse grind like raw sugar, steep 16h cold, strain, dilute 1:1 with water or milk. Secret: rinse filter hot first."

All five elements present. Weaknesses: the filter-rinse secret targets paper
taste, not extraction bitterness; "water or milk" leaves the dilution target
open; the ratio sits in parentheses before the amounts.

## v2 final (173 chars)

"Cold brew concentrate: 100g coffee, 550g water (1:5.5), coarse grind like raw sugar. Steep 16h cold, strain, dilute 1:1 with water/milk. Secret: bloom 50g water 2 min first."

Changes from v1: the secret is now a measured bloom (50g water, 2 min) that
degasses the grounds before the full pour — a real bitterness lever with
exact numbers; the ratio moved next to the gram amounts; sentences split so
the steps scan in order (dose, grind, steep, strain, dilute, secret).
Verified: two clean runs produce byte-identical `entry.txt` (174 bytes with
trailing newline, 173 characters of recipe text).
