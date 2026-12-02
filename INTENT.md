# Splittr — intent

Splittr answers two questions friends ask after a meal or grocery order. **What is my share?** needs only the bill and the people sharing it. **Who should get money back?** also needs to know who paid. About ten friends are expected to use the app. Each expense can include as many participants as needed.

## The first release

Type, paste, or dictate “Split ₹450 between Asha, Dev, and Mira.” Each owes ₹150. Later, enter that Asha paid ₹300 and Dev paid ₹150. The same split now shows Asha gets ₹150 back, Dev is settled, and Mira owes ₹150.

V1 handles one INR expense per task, offline and account-free. A total is enough to start. For a detailed bill, enter items, add people, say who shared what, adjust uneven shares, and optionally cover a friend. One person edits the active draft on one device. Android is the primary release, with the Galaxy S23 as the reference phone. The browser supports the typed and manual flow. Keep the shared code reusable for iOS.

## Later releases

Import a receipt while adding people. Review the extracted items, correct them, and use the same split rules as a manually entered bill. Combine several independently split invoices into one task. Once all payments balance, a friend can sign in to Splitwise and post one confirmed group expense.

See [SPEC.md](SPEC.md) for the rules and [PLAN.md](PLAN.md) for the milestones.
