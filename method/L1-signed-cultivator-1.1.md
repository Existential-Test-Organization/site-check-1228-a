# Conviction and standing · L1-signed-cultivator-1.1

A standing band shows how an idea ranked in the area chosen for comparison
when the app assessed it. The record keeps that band and method version
even as the collection changes. It is the publisher’s dated statement under
that version, not a certification of truth. Public information may let a
reader check an input digest. It cannot reproduce the private scoring inputs
or learned weights.

Your personal mind uses conviction to select ideas for reflection. The inner
mind assesses ideas for team records. The outer mind assesses the organization’s
published collection. By default, the personal and inner minds use model review
when scoring and revisiting passages of text (chunks). The outer mind uses
the calculation alone for those steps.

## How an idea gets its band

The app looks for ratified or active areas linked directly to the idea or
containing a document that mentions it. For document placement it can follow
one link to an equivalent idea. It chooses the first matching area in order
of the app’s area IDs. Both records use that same area.

Each eligible idea contributes the average of its qualifying scored mentions
across the collection. Both minds keep both means unrounded for ranking.
The recorded integer score is rounded only after comparison. Equivalent
ideas count separately. Each uses its own mentions and recurrence pattern.

- **Inner mind.** The candidate and its comparison group use all scored mentions.
- **Outer mind.** Placement and scoring use current mentions in wholly
  human-written chunks.

Let N count distinct eligible ideas across the mind, including those outside
any area, using the comparison group’s rules. The chosen area must have at
least `max(5, min(25, ceil(N / 5)))` eligible ideas. With no qualifying area
there is no band. If the chosen area is too small, the app does not try another
area. Changes to other ideas, note placement, area status or links can change
standing. Even growth elsewhere in the mind can raise the minimum.

Position is the fraction of comparison values strictly below the candidate’s
value. Ties stay in the total and never count as lower. The app divides
possible positions into five equal ranges using
`min(5, floor(position * 5) + 1)`. The number of ideas can vary by range
and some bands can be empty. If all values including the candidate’s are
equal, every idea with that value falls in band 1.

“Top” is band 5, at or above 0.80 (at least 80% of values are lower).
“Second” is band 4, “third” band 3, “fourth” band 2 and “bottom” band 1.

## Which ideas mature

**Selection.** The personal and inner minds rank ideas by connectedness,
spread across documents, recurrence, conviction and how often supporting
chunks have been assessed. Each search takes up to five ideas meeting a
minimum combined rating. The inner mind searches contributions from the
last seven days and the whole collection separately, counting the same
group of related ideas once. The outer mind considers ideas with current
human mentions in scored chunks, highest conviction first. A human passage
in a mixed chunk can qualify an idea for consideration on any mind. Only
wholly human chunks supply the candidate’s conviction. A missing qualifying
average counts as zero.

An idea can have a band before it matures. The inner and outer minds require
band 5 and all three of the following conditions.

1. **Persistence.** The idea had qualifying scored mentions in at least 3
   distinct eligible cycles for that mind and team. The inner mind counts
   scheduled assessment days and the outer mind counts published cycles.
   Each cycle fixes its list once. Retries add nothing. The cycles can be
   nonconsecutive, and earlier selection or top standing is unnecessary.
2. **Recurrence.** The pattern must be emerging or stable. The inner mind
   treats a missing pattern as stable. The outer mind waits for a qualifying
   pattern. The app counts distinct times when documents mentioning the idea
   entered the collection, including mentions outside the conviction check.
   It compares the daily rate over the last 30 days with the preceding 60 days.
   With no activity in 90 days the idea is dormant. Otherwise it is emerging
   above 1.5 times the earlier rate, including recent activity after none,
   declining below half the earlier rate, and stable in between.
3. **Enough referenced material.** The sum of conviction across all chunks
   of documents classified as referenced, divided by 1000, must be at least 0.3.
   This includes other areas and chunks with mixed authorship. A collection of
   authored documents alone cannot pass. The outer mind normally classifies
   its own publications as authored unless explicit attribution changes that.

Further checks and processing limits can delay or prevent publication.
The outer mind allows up to three fresh generation attempts per pass.
Prepared records reuse their saved band and method version. The inner mind
separately averages available component histories, including mentions of
equivalent ideas, so those averages may differ from the basis for standing.
The outer mind saves no component averages with its pending record.

## How a chunk contributes

The app limits each component to [0, 1], multiplies it by its weight and adds
the four products. The weights sum to 0.9. These are the starting settings.

| Component | Weight | Minimum | Maximum |
| --- | ---: | ---: | ---: |
| semantic_density | 0.35 | 0.2 | 0.5 |
| recency | 0.2 | 0.1 | 0.35 |
| temporal_depth | 0.2 | 0.1 | 0.35 |
| domain_novelty | 0.15 | 0.05 | 0.3 |

A model or fixed rules can select changes to test. The app can adjust the
balance after testing, revise limits with approval, and reverse or reapply
changes. New calculations use the settings then in effect. Changing settings
alone leaves existing assessments in place. If a complete valid set of
weights is unavailable, the app uses the starting weights.

### Initial estimates and review

- **Semantic density** starts as the chunk’s token count divided by 1000.
- **Recency** starts at one.
- **Temporal depth** uses the whole days since the earliest recorded first
  appearance of any idea mentioned, divided by 365 days and capped at one.
  Unknown ages count as zero. Removing material can change that first appearance.
- **Domain novelty** is one minus the highest cosine similarity to another
  eligible chunk measured in the same way. Adding or replacing a note excludes
  the entire note from comparison. During decay only the chunk itself is
  excluded from the eligible collection, so other parts of the note can count.
  A missing or zero vector for the chunk gives midpoint novelty. Otherwise,
  no comparable vector gives maximum novelty.

A previous assessment means the latest accepted one still available for that
chunk. Retired, unresolved, excluded and unfinished updates do not count.

Where review is enabled, a model can keep or replace semantic density,
domain novelty and temporal depth with estimates between 0 and 1. It judges
how much each word conveys, how new the subject is and how much it builds on
recurring ideas. It sees the estimates, up to 600 initial characters and up
to 12 idea names per chunk, in groups of up to 16 chunks. Review may finish
later or retry in smaller groups, with up to three attempts. Only a valid
answer for the matching current text triggers recalculation with the latest
recency and feedback. Until then the existing calculation stands.

### Decay and a second review

After at least seven days since the last accepted calculation, recency starts
afresh from one for that interval, with a 14-day half-life and a floor of 0.1.
Without an earlier calculation it stays at one. Each accepted recalculation,
including feedback or model review, restarts the wait. Recency can stay the
same or rise if the next interval is shorter.

The first pass updates recency, temporal depth and novelty and keeps feedback.
It keeps density only if the latest accepted assessment carries a model
judgment, including a decision to keep earlier estimates. Otherwise it uses
length again. Ordinary decay, feedback or a formula upgrade can therefore
return density to the length estimate at the next check.

Where enabled, a model can review up to 60 eligible chunks with prior
assessments, longest waiting first. It considers recent assessments, how
widely the ideas occur and the old and new estimates. It makes a yes or no
decision. A yes restores the previous density, temporal depth, novelty and
feedback, keeps the new recency and recalculates conviction with current
settings. Without a yes, the first pass stands. A newer calculation takes
precedence over a delayed decision.

### Feedback and the final calculation

Feedback starts neutral and adds a signed term,
`clamp(cultivator_signal - 0.5, -0.15, +0.15)`. An up or down correction
sets each chunk’s term to the positive or negative limit. Corrections do
not accumulate. Undoing the latest applicable correction restores each
chunk’s prior feedback, including any opening adjustment.

Opening an indexed note in the Library can queue at most one opening per note
per UTC day. The app gives +0.05 only to neutral chunks with no pending
correction. Repeated openings do not accumulate. A chunk that returns to
neutral can qualify again.

Feedback changes trigger a fresh calculation with current settings. If earlier
estimates are unavailable, the app uses midpoint density and novelty, full
recency and zero temporal depth. The final calculation limits the sum to
[0, 1] and rounds down after scaling, with a small offset for rounding error.

`floor(clamp(weighted sum + signed term, 0, 1) * 1000 + 1e-9)`

### When notes or settings change

A formula upgrade can recalculate older versioned assessments from saved
inputs. Restoring learning restores matching assessments and can clear
unmatched ones. A reset can clear them too. Both preserve applicable later
feedback results in full, including openings. Processing a new note version
replaces its chunks with full recency and neutral feedback. Retrying the same
step reuses its initial estimates. A move can preserve history and resume
missing review. A merged note may initially lack assessments and idea
mentions. Unassessed chunks supply no conviction for standing.
