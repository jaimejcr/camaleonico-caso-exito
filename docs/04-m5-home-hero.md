# M5 — Rebuilding the home hero

## Where I am in the project
While reviewing the home page, I confirmed that the LCP issue was heavily concentrated in the hero section.

The main problem was not spread across the whole page. It came from a specific image inside Slider Revolution. That made the decision clearer: this was not just a performance problem, it was also a design and maintainability issue.

## Decision
Instead of patching the current slider-based hero, I decided to rebuild it.

I want to keep the overall brand direction:
- the chameleon as the main visual element
- the blue background
- the content placed on the right
- two clear calls to action

But I am changing the way the hero is built:
- no Slider Revolution in the critical area
- real text instead of a title image
- a cleaner structure
- a lighter and more maintainable block

## What stays
- the general color direction
- the chameleon as the visual focus
- the left / right composition
- the current copy, for now

## What goes away
- the slider-based hero
- the title image
- the dependency between LCP and a delayed image layer

## What I am building instead
The new hero will include:
- a visual block with the chameleon on the left
- a content block on the right
- a real H1
- a real supporting paragraph
- two large buttons
- cleaner hover behavior
- no heavy effects that hurt performance again

## Technical goal
I want the new hero to:
- load earlier
- stop depending on the slider
- be easier for Google to understand
- be easier to maintain

## Visual goal
I want the new hero to:
- feel stronger from the first screen
- make the brand more recognisable
- look more intentional
- work better as part of the portfolio story

## What I am not changing yet
- the copy
- the rest of the home page
- JavaScript interactions
- fine responsive adjustments

## What I will validate next
Once the new hero is in place, I will check:
- whether the page still feels consistent with production
- whether LCP improves clearly
- whether this new block is strong enough to become the base for the next round of optimisation
