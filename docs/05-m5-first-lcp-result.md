# M5 — First LCP improvement after rebuilding the home hero

## What I changed
I rebuilt the home hero and removed Slider Revolution from the critical area of the page.

The goal was not only to improve performance, but also to replace a fragile setup with a cleaner and easier-to-maintain structure.

## Why I changed it
The previous hero was heavily tied to Slider Revolution, and the LCP issue was concentrated there. The title was also handled as an image, which made the hero heavier and less flexible than it needed to be.

I decided to replace that setup with a simpler hero:
- real heading text
- simpler layout
- no slider dependency in the first screen
- a more intentional visual structure

## First local result
This is still a local test, not the final production validation, but the first result is strong enough to confirm that the decision was moving in the right direction.

### Before the rebuild
- Local LCP: `11.6 s`

### After the rebuild
- Local mobile score: `70`
- Local FCP: `3.3 s`
- Local LCP: `5.8 s`
- Local TBT: `120 ms`
- Local CLS: `0.004`
- Local Speed Index: `3.7 s`

## What this tells me
The new hero has already reduced the main performance problem in a meaningful way.

At this stage, I can say that:
- removing the slider from the critical area helped
- moving the main heading into real HTML was the right decision
- the home is now in a better place both visually and technically

## What I still need to validate
Before I move on, I still want to confirm which element is now responsible for the current LCP.

That will tell me whether:
- the new hero still needs another pass
- or the bottleneck has shifted to another resource on the page

## Hero image follow-up
After the first round of testing, I replaced the hero image with a new PNG export that looked visually correct but turned out to be far too heavy for the page.

That test made the issue obvious: the visual direction was not the problem, but the image format and weight were.

I then replaced it with a lighter WebP version (`1024x480`, 26 KB), which brought the home page back to a much healthier result.

### Updated local result
- Local mobile LCP: `5.3 s`
- Local mobile score: `71`

## What I confirmed
At this point, I can treat the new hero as a valid base:
- the slider is gone from the critical area
- the main heading is now real text
- the hero image is lightweight enough to support the design
- the home performs much better than the original local starting point