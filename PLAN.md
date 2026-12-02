# Splittr — milestones

## Start here · planning only

On paper, split ₹450 between Asha, Dev, and Mira. Each share is ₹150. Now mark Asha as paying ₹300 and Dev as paying ₹150. Only the balances change. Asha gets ₹150 back, Dev is settled, and Mira owes ₹150.

## V1 · one offline expense

| Milestone | What to build | How to tell it works |
| --- | --- | --- |
| 1. Browser calculator | Build the total, people, optional payments, and review screens in React, Vite, and TypeScript. Add the five money rules in [SPEC.md](SPEC.md). | Match the paper example before and after entering payments. With Asha as sole payer, she gets ₹300 back. Split ₹1,100 among eleven people and see ₹100 each. Verify ₹100 split three ways gives ₹33.34, ₹33.33, and ₹33.33 in saved order. |
| 2A. Manual items and saved drafts | Build the item editor, tappable Exclude / Only in chips, uneven item splits, charge overrides, coverage, and IndexedDB draft storage. | Pass the item example and checks below by tapping through the editor. Refresh and verify that the draft and corrections persist. Switch to a whole-bill split and verify charges appear once. |
| 2B. Text rules and offline browser | Parse typed or pasted expenses and rules locally. Suggest item matches, ask about ambiguous names, and add the service worker that caches the browser app. | Resolve “wrap” when two items match. Reopen the browser offline after the first visit and verify that the correction survives. |
| 3. Android release | Package the app with Capacitor. Add on-device Indian English dictation on the Galaxy S23. | With the language pack installed, dictate a total, names, and an exclusion in airplane mode. Correct the transcript and verify the dues. Deny microphone access and repeat by typing. Release Android and web after both pass. |

### Check an itemised split by hand

Three wraps cost ₹120 together. Asha had two and Dev had one. Mira selects **Only in** and taps the ₹40 juice. Asha and Dev each exclude juice, so Mira takes the entire ₹40. The three item subtotals are ₹80, ₹40, and ₹40. Split ₹30 delivery equally, then allocate ₹16 GST and an ₹8 coupon in proportion to those subtotals. The raw dues are **₹94, ₹52, and ₹52**, totalling ₹198.

If Asha covers Mira, the final dues are **₹146, ₹52, and ₹0**. If Dev then covers Asha, Dev owes all ₹198. Trying to make Mira cover Dev must flag a loop. Changing who paid must preserve these dues.

Check each of these edits independently in 2A, starting from the original item setup.

- Clear Asha’s and Dev’s juice exclusions. The juice shares are ₹13.34, ₹13.33, and ₹13.33 in saved order. Mira still uses **Only in**. Add a new item. Asha and Dev join it by default. Mira joins when she selects it. Repeat the new-item check with a late extraction result in milestone 4.
- Add a payer with no assigned items and a friend who excludes every item. The original three sharers still pay ₹10 each for delivery.
- Exclude Dev from the wraps. With only two of three units assigned, the app asks for a corrected split before confirmation.

## Later · receipts and Splitwise

| Milestone | What to add | How to tell it works |
| --- | --- | --- |
| 4. Receipt import and extraction | Add paste, Android Share, and image picker inputs. Add consent, a crop or redacted-copy preview, Gemini extraction, and manual correction. Verify App Check early on the intended Android build. | Try each input and all four merchants. Include a long grocery receipt with repeated items, quantities, and a discount. Add people while extraction runs. Correct a matched item without repeating extraction. Compare every line with the source. A missing row or a ₹0.01 mismatch blocks confirmation until corrected. |
| 5. Group capacity | Check the project’s active quotas against measured requests and tokens per bill, including long receipts and retries. | Demonstrate 100 extractions in a day across the group using synthetic or redacted bills. Separately simulate a rate limit. The draft must survive so the user can retry or finish manually. [Gemini rate limits](https://ai.google.dev/gemini-api/docs/rate-limits) |
| 6. Multiple invoices | Give each invoice its own editable split. Add a combined review. | Match the worked task below. Editing one bill recalculates that bill and the combined review. |
| 7. Splitwise posting | Register the app and deploy the serverless OAuth helper with the Splitwise client secret. Verify sign-in with two friends’ accounts. Add group selection, member matching, and confirmed posting. | Run the worked task in a test group. Missing payments or a one-paisa payment shortfall block posting while dues remain visible. Once paid shares reconcile, one confirmation creates one ₹500 expense with the exact paid and owed shares below. A double tap or lost response followed by recovery leaves one entry. |

### Receipt pilot setup in milestone 4

- Use Firebase App Check’s debug provider with private tokens for personal sideloaded test builds. For a pilot through Google Play, use Internal Testing. If distributing the pilot APK directly, configure Play Integrity for off-Play distribution and verify cloud extraction on the Galaxy S23 before sharing it. [Debug provider](https://firebase.google.com/docs/app-check/android/debug-provider) · [Play Integrity settings](https://firebase.google.com/docs/app-check/android/play-integrity-provider)
- Start the free-tier pilot with synthetic or properly redacted receipts. Test that the actual upload contains the cropped pixels only. A paid-tier pilot with real receipts is optional. Review eligible billing, pricing and data terms before opting in, and still ask before each upload. [Gemini billing](https://ai.google.dev/gemini-api/docs/billing) · [Gemini terms](https://ai.google.dev/gemini-api/terms)

### Worked task for milestones 6 and 7

| Invoice | Paid by | Shares owed |
| --- | --- | --- |
| ₹120 lunch | Asha | Asha ₹60, Dev ₹60 |
| ₹180 groceries | Dev | Asha ₹30, Dev ₹60, Mira ₹90 (weights 1, 2, 3) |
| ₹200 dinner | Mira | Asha, Dev, Mira, and Ravi ₹50 each |

| Combined review | Paid | Owed | Net result |
| --- | ---: | ---: | --- |
| Asha | ₹120 | ₹140 | Owes ₹20 |
| Dev | ₹180 | ₹170 | Gets ₹10 |
| Mira | ₹200 | ₹140 | Gets ₹60 |
| Ravi | ₹0 | ₹50 | Owes ₹50 |
| **Total** | **₹500** | **₹500** | **Balances** |
