# Newsletter, naming and review-time copy corrections: changelog
Prepared 2026-12-30 for Julie. Nothing has been committed or pushed. Site edits are saved in your repo folder only. The two Make email edits are live.

## Summary
- 29 site files edited, 48 text replacements. No other files touched.
- Make scenario "Runway - Approval Email" (6022760): 2 modules edited (Gmail module 3, ZeptoMail fallback module 5), live now.
- No URLs, page structure, internal links, keyword targeting, schema architecture or functionality changed. No pricing, paid placement or priority review added.
- Builder-submitted listing text untouched. Listing template, category pages and sitemap needed no changes.
- Validator: NOT yet run. Run `python3 docs/validate_build.py` from the repo folder before committing. It must report 0 errors.

## Rules applied
- Newsletter placement: guarantees became eligibility ("Every approved launch is eligible to be featured in The Runway Radar") or consideration ("Top-voted listings are considered for the featured spot"). The newsletter stays a listed benefit.
- Naming: "The Runway Digest" became "The Runway Radar" everywhere.
- Review time: "within 24 hours" became "Reviewed before publication" (short form) or "Review times vary based on submission volume" (explanations).

## Part 1: Site changes (before and after)
### index.html
| Line | Before | After | Reason |
|---|---|---|---|
| 376 | Weekly newsletter feature</div><div class="get-desc">Every Tuesday, new listings are featured in The Runway Radar, sent to builders actively looking for new launches to try and share. | Newsletter feature opportunity</div><div class="get-desc">Every approved launch is eligible to be featured in The Runway Radar, our weekly newsletter for builders actively looking for new launches to try and share. | newsletter guarantee |
| 377 | and earn a spot in weekly radar highlights. | and are considered for the weekly Runway Radar highlights. | newsletter guarantee |
| 436 | <span>✓</span> Newsletter feature</div> | <span>✓</span> Newsletter feature opportunity</div> | newsletter guarantee |

### browse.html
| Line | Before | After | Reason |
|---|---|---|---|
| 130 | Reviewed within 24 hours. | Reviewed before publication. | 24-hour promise |
| 134 | ✓</span> Newsletter feature</div> | ✓</span> Newsletter feature opportunity</div> | newsletter guarantee |

### faq.html
| Line | Before | After | Reason |
|---|---|---|---|
| 103 | We review every submission by hand, usually within 24 hours. We check | We review every submission by hand before it is published. Review times vary based on submission volume. We check | 24-hour promise |
| 223 | We review every submission by hand, usually within 24 hours. We check | We review every submission by hand before it is published. Review times vary based on submission volume. We check | 24-hour promise |
| 260 | Free forever. 24h review. Dofollow backlink. No credit card. | Free forever. Reviewed before publication. Dofollow backlink. No credit card. | 24-hour promise |

### free-product-launch-directory.html
| Line | Before | After | Reason |
|---|---|---|---|
| 89 | <h3>Weekly newsletter</h3><p>Featured in The Runway Digest: sent to bootstrap founders every Tuesday.</p> | <h3>Weekly newsletter</h3><p>Every approved launch is eligible to be featured in The Runway Radar, sent to bootstrap founders every Tuesday.</p> | newsletter guarantee + newsletter name |
| 112 | We review every submission manually and aim to go live within 24 hours. We review each | We review every submission manually before publication. Review times vary based on submission volume. We review each | 24-hour promise |

### launch-saas-free.html
| Line | Before | After | Reason |
|---|---|---|---|
| 87 | <h3>Weekly newsletter reach</h3><p>Featured in The Runway Digest: sent to bootstrap founders every Tuesday.</p> | <h3>Weekly newsletter</h3><p>Every approved launch is eligible to be featured in The Runway Radar, sent to bootstrap founders every Tuesday.</p> | newsletter guarantee + newsletter name |
| 96 | makes step one free and fast, submit your SaaS and get listed in 24 hours. | makes step one free, submit your SaaS and get a permanent listing once it has been reviewed. | 24-hour promise |
| 110 | Top-voted listings get featured in The Runway Digest newsletter. | Top-voted listings are considered for the featured spot in The Runway Radar newsletter. | newsletter guarantee + newsletter name |

### indie-maker-directory.html
| Line | Before | After | Reason |
|---|---|---|---|
| 109 | Top-voted products get featured in The Runway Digest newsletter. | Top-voted products are considered for the featured spot in The Runway Radar newsletter. | newsletter guarantee + newsletter name |

### bootstrap-founder-tools.html
| Line | Before | After | Reason |
|---|---|---|---|
| 90 | <h3>Weekly newsletter feature</h3><p>The Runway Digest goes out every Tuesday to bootstrap founders actively looking for products to try.</p> | <h3>Newsletter feature opportunity</h3><p>Every approved launch is eligible to be featured in The Runway Radar, which goes out every Tuesday to bootstrap founders actively looking for products to try.</p> | newsletter guarantee + newsletter name |
| 100 | LaunchFree.io's Runway Digest is | LaunchFree.io's Runway Radar is | newsletter name |

### submit-startup-free.html
| Line | Before | After | Reason |
|---|---|---|---|
| 15 | Get listed in 24 hours with no approval fees, no paywalls, and no queues. | Get a permanent listing, reviewed before publication, with no approval fees and no paywalls. | 24-hour promise |
| 20 | Get listed in 24 hours. No approval fees, no paywalls. | Reviewed before publication. No approval fees, no paywalls. | 24-hour promise |
| 74 | Get listed in <em>24 hours.</em> | Get listed <em>for free.</em> | 24-hour promise |
| 85 | We aim to review within 24 hours. | Review times vary based on submission volume. | 24-hour promise |
| 87 | Top listings get featured in The Runway Digest, our weekly newsletter for bootstrap founders. | Top-voted listings are considered for the featured spot in The Runway Radar, our weekly newsletter for bootstrap founders. | newsletter guarantee + newsletter name |
| 103 | We aim to review every submission within 24 hours. We manually check | Every submission is reviewed before publication, and review times vary based on submission volume. We manually check | 24-hour promise |
| 121 | Live in 24 hours. | Reviewed before publication. | 24-hour promise |

### submit.html
| Line | Before | After | Reason |
|---|---|---|---|
| 120 | <div class="next-title">24h review</div> | <div class="next-title">Reviewed before publication</div> | 24-hour promise |
| 121 | Your launch gets a permanent page and newsletter feature. | Your launch gets a permanent page and a chance to be featured in The Runway Radar newsletter. | newsletter guarantee |
| 356 | We review your submission within 24 hours | We review your submission before it is published | 24-hour promise |
| 359 | Featured in the next Runway Radar newsletter | Eligible to be featured in The Runway Radar newsletter | newsletter guarantee |

### product-hunt-alternative.html
| Line | Before | After | Reason |
|---|---|---|---|
| 105 | <td class="yes">✓ 24 hours</td> | <td class="yes">✓ Varies with volume</td> | 24-hour promise |

### llms.txt
| Line | Before | After | Reason |
|---|---|---|---|
| 3 | and a feature in the weekly "Runway Radar" newsletter. | and eligibility to be featured in the weekly "Runway Radar" newsletter. | newsletter guarantee |
| 11 | a badge, and a newsletter feature. | a badge, and a chance to be featured in the Runway Radar newsletter. | newsletter guarantee |

### radar/ guides (18 files, same single change in each)
Footer call-to-action line, once per file.
- Before: `Free forever. Human reviewed in 24 hours. Permanent listing with a dofollow backlink. No credit card, no catch.`
- After: `Free forever. Reviewed before publication. Permanent listing with a dofollow backlink. No credit card, no catch.`
Files: best-free-ai-tool-directories.html, best-free-startup-directories-dofollow-backlinks.html, do-directory-backlinks-help-seo.html, free-newsletter-directories-to-grow-your-audience.html, free-vs-pay-to-win-launch-platforms.html, how-long-should-your-launch-last.html, how-to-get-your-first-100-users.html, how-to-launch-with-no-audience-or-budget.html, launch-day-copy-guide.html, launch-platforms-for-indie-makers.html, pre-launch-website-checklist.html, product-hunt-alternatives-permanent-listing.html, show-hn-reddit-free-launch-communities.html, what-makes-a-good-launch-page.html, where-to-launch-a-vibe-coded-app-for-free-2026.html, where-to-launch-saas-vs-digital-product-vs-service.html, where-to-launch-your-product-for-free-2026.html, where-to-submit-your-startup-for-free.html

## Part 2: Make email changes (live)
Scenario 6022760 "Runway - Approval Email", Gmail module 3 and ZeptoMail fallback module 5 (identical text). Everything else in both modules is unchanged.
| Before | After |
|---|---|
| Share it this week, because votes decide the newsletter | Share it this week, because votes help decide the newsletter |
| The launch with the most votes the week it is approved earns the top feature in the next week's Runway Radar newsletter. | The launch with the most votes the week it is approved is considered for the featured spot in the next week's Runway Radar newsletter. |
The submission confirmation email (scenario 5005563, modules 3 and 5) was updated earlier today to your approved copy.

## Part 3: Needs your manual change in Beehiiv (not touched)
Publication: The Runway Radar.
1. Post template "Runway Radar - Weekly Issue Template", "Before you go" block:
   - Before: `Human reviewed, usually within 24 hours.`  After: `Reviewed before publication.`
   - Before: `Most votes when the issue closes takes the top spot.`  After: `The launch with the most votes when the issue closes is considered for the top spot.`
2. Published Issue 17 carries the same two lines. Sent emails cannot be changed. Only the web version can, if you want it. Issues 01 to 16 were not checked and probably carry them too.
3. The unnamed draft post ("New post") was not checked.
4. Checked and clean: the opt-in confirmation email. No live Beehiiv automations exist. Subscribe forms were not checked.

## Part 4: Found but deliberately left alone (your call)
| Where | Text | Why I left it |
|---|---|---|
| disclaimer.html line 82 | We review every report within 24 hours. | A promise about abuse reports, not submission review. Legal page. |
| advertise.html line 121 | Custom proposals from Julie, usually within one business day. | Sponsor inquiries, not review. |
| faq.html lines 127 and 238 | Every Tuesday, the top launches of the week go out... every launch is eligible. | Already conditional wording. |
| radar/how-long-should-your-launch-last.html and radar.html | "The 24-Hour Myth" titles and text | An article about other platforms, not a LaunchFree promise. |
| docs/OPERATIONS_MANUAL.md lines 19, 20, 180, 225 | "a spot in the weekly newsletter", "usually within about 24 hours", "top voted launch of the week" | Internal doc. It will keep teaching the old wording until updated. |
| Send day | Site says Tuesday, OPERATIONS_MANUAL.md says Fridays | Pick one and I will align them. |
| Dozens of listing pages | Builder text containing "24 hours", "24-hour" | Builder-written, must not be modified. |

## Evidence on newsletter selection
Beehiiv shows 17 published issues, each named for a vote winner. Issue 17 features one winner plus 31 launches that earned votes, out of 1,350 approved that week. So the vote-based weekly pick is a real process, but not every approved launch is listed in the issue. That is why the copy says "eligible" and "considered".

## To publish
1. Run `python3 docs/validate_build.py` in Terminal from the repo folder. It must report 0 errors.
2. In GitHub Desktop, commit and push the 29 changed files.
3. To revert the Make emails, restore the two Before lines in Part 2.
