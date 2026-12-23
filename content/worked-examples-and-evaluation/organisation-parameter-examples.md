---
description: >-
  How early rewards change when a team varies the weights for risk, time and delayed pay.
---

# Organisation parameter examples

Suppose a trainer agrees to wait for part of a reward while a colleague takes the full fee. What should the trainer receive if the course succeeds? The [original business examples](data-modelling-examples.md) explore the settings below. The calculations here test how particular choices work. The numbers are illustrative.

## Startup parameters

**Risk**

The examples score risk out of ten. Consider demand, similar ventures that failed as well as those that survived, cash available before the first sale, capital needs, regulation, safety, staffing and exposure to outside shocks. A score of six cannot tell us that six in ten ventures fail. Also ask which person actually loses money on failure.

**Complexity**

Score complexity separately out of ten. Consider specialist skills and training time, the number of people who must coordinate, novelty, regulation and dependence on suppliers or unfamiliar technology. An established training service may have complex work but secure orders. A simple one may depend on a single customer. Avoid counting scarce skills again if they already attract higher pay.

**Minimum reward multiplier duration**

The original example allows extra weight for work in at least the first three years. This defines when people can earn a premium. A separate rule sets when their awards expire. Neither promises cash.

**Multiplier reward duration**

The [original model](data-modelling-examples.md#saas) takes the longer of three years and the years before pay reaches the market benchmark. For software the team reaches it in year nine, so the paid weight falls from 2.6 to one over eight steps. The unpaid weight starts at 6.5 and falls to a minimum of 1.1.

How can people know the weight for their work today if it depends on when pay reaches that level? One option fixes the first three weights in advance and lets an independent panel invite a new offer for later work. Another sets a final date for a limited extension. Avoid letting founders extend their own premium indefinitely by postponing break-even.

For example, a first-year weight of 2.6 includes a premium of 1.6 over ordinary weight. Reducing that premium by 0.4 a year gives 2.6, 2.2, 1.8 and 1.4 across four years. Work from year five earns the ordinary weight of one. These are terms for new work. Earlier awards keep their agreed weights until expiry.

**Startup paid income reward multiplier**

Multiply the sum of the two scores by 0.2. Scores of six and seven give 0.2 × 13 = 2.6, on a scale up to four. This is a scaled sum. Scores totalling less than five would actually reduce a paid contributor's weight below one. Set a floor of one if the aim is only to award a premium.

**Startup unpaid income reward multiplier**

Multiply the same sum by 0.5 to take the arithmetic mean. Six and seven give 6.5 out of ten. For any positive sum the unpaid part carries 2.5 times the paid weight. Raising both scores cannot change that ratio. It changes the result when later work has ordinary weight.

Suppose two trainers each do work valued at £1,000. One receives the full fee. The other takes £600 plus a contingent award in place of £400, assuming that bargain is lawful and freely chosen. The first has 1,000 × 2.6 = 2,600 points. The second has 600 × 2.6 + 400 × 6.5 = 4,160 points. With £650 to share by points, they receive £250 and £400, bringing total pay to £1,250 and £1,000. The larger weight recovers only £150 of the £400 given up. If the £400 is owed whatever happens, budget for that payment separately.

## Organisation parameters

**Break-even year**

The spreadsheet calls the first year that salaries and bonuses together reach market pay the break-even year. In the software example, sales of $748,000 then fall $152,000 short of the $900,000 wage bill even before other expenses. The company uses earlier savings to make up the difference.

To test whether the business can sustain itself, find the first year in which revenue covers the full cost of that year's work, including agreed pay and equipment used up. Covering cash outgoings by delaying fees can make that date look earlier. Reaching break-even also leaves open how to finance [earlier arrears](../valuing-and-rewarding-contributions/risk-deferred-payment-and-return-expectations.md).

**Contribution dividend to bonus ratio**

The model allocates twice the amount by which salaries and bonuses together exceed market pay to the contribution dividend. In year ten the clothing company pays $1,530,000 in salaries and $251,000 in bonuses. The first $100,000 of bonuses brings pay up to the $1,630,000 benchmark. Twice the remaining $151,000 gives $302,000.

A team can instead agree a two-to-one split of what remains after it meets its commitments. Of £900 available for additional rewards, £600 goes to eligible historical work and £300 to current bonuses. Someone can qualify for both. Compare with paying for current work alone where earlier work has little bearing on the new income.

**Unpaid income multiplier**

A factor of 1.1 on £400 makes £440 once or £532.40 after three years of annual compounding. Specify whether the figure is a promise, a conditional target or a weight. Check whether the higher starting weight already covers the same risk.

**Non dilutive governance & compensation rights duration**

The examples explore three to ten years. Protecting a number of units allows a person's percentage to fall as others join. Guaranteeing existing holders 100% between them leaves no share for new entrants. [Test the next intake](growth-business-examples.md) and agree which protection is intended. A one-off repair can justify a short term. A product with years of development may need a launch payment. [Set voting eligibility separately](../governance-and-accountability/voting-eligibility-and-voting-power.md).

**Contribution dividend distribution formula**

After meeting obligations, the original proposal gives priority to contributors below their assessed targets and then shares any balance according to contribution value. Comparing everyone's total payments with everyone's total targets can miss a shortfall. If two people each have a £500 target and have received £700 and £300, the totals match. The second person is still £200 short.

For a rule that gives individual shortfalls priority, work through the £600 historical pool above.

1. For each eligible person subtract relevant payments from their conditional target, counting a negative result as zero. In this case only the second person qualifies. Pay them £200. If the pool cannot cover the total shortfall, divide it in proportion to the positive shortfalls.
2. Share the £400 remaining by eligible contribution value. For weights of three to one in the original order, pay another £300 and £100. Each receives £300 from this pool in total. Going directly to weights would have paid £450 and £150.
3. Record each payment once. Skip the first step when no shortfall remains. If no active weights remain, apply the [agreed destination for unallocated money](../superintelligence-and-organisations/governance-after-the-last-worker.md#who-receives-the-surplus-when-every-unit-has-expired).

Agree how long conditional targets last. A genuine debt survives expiry. If catching up is the main aim and the organisation can afford a promise, a defined deferred fee gives the contributor more certainty with less calculation.
