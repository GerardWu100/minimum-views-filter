# Insights

## Insights

- 2026-09-29: X can add a post to `seenTweetIds` before the local hide lands (1 of 39 posts, hidden 45 ms after first seen). Hiding cannot fix this; do not intercept or rewrite requests. Method: `docs/x-seen-list-check.md`.

## Tested ideas

- 2026-09-29: Highlight styles. The 1.9.0 teal outline at 35% alpha was nearly invisible on Dim/Lights out and overrode X's focus ring; the 1.10.0 fading background wash tinted the text background and the user rejected it. *Disproved*; the 3px amber inset left edge replaced both.

## Untried ideas
