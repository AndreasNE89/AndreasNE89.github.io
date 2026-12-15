# AndreasNE89.github.io

Public privacy, support and contact pages for all apps, served at <https://andreasne89.github.io/>.

| App | Pages |
| --- | --- |
| Pryglass (formerly Signal/Block) | `/pryglass/` (about, privacy, support); `/signal-block/` redirects there |
| Repbook Iron Plan | `/repbook/` (home), `/repbook/privacy.html`, `/repbook/support.html`; source in the RepbookIronPlan repo, `Repbook-android/store/site/` |
| Dioptra | `/dioptra/privacy.html` (privacy), `/dioptra/support.html`; `/dioptra/` carries the same policy text (see below) |
| Clipwell | `/clipwell/` (privacy, generated from the clipwell repo), `/clipwell/plus.html` |
| StampStack | `/quell/privacy-policy.html`, `/quell/attributions.html` |
| Brolly | `/brolly-privacy/` |
| TagSentry | `/tagsentry/privacy-policy.html` (from the tagsentry repo's `docs/privacy-policy.html`, added 2026-12-15) |
| X Country Block | `/x-country-block/privacy.html` |
| Kinglet | `/kinglet/support.html`, `/kinglet/privacy.html`; source text in the Kinglet (Wren) repo, `docs/support.md` and `docs/privacy-policy.md`. They load nothing: a `Content-Security-Policy` of `default-src 'none'` and the icon inline |

Paths match the URLs already used in store listings — do not rename them without adding a redirect.

## Dioptra: two copies of one policy

`/dioptra/privacy.html` is the Dioptra privacy policy's permanent address. `/dioptra/index.html` carries the
same full text, because Dioptra 1.1 opens `/dioptra/` from Help ▸ Privacy Policy and the App Store record
points there until it is changed. Keep the two identical, including the "Last updated" date, apart from the
note at the top of `index.html` and the canonical link in `privacy.html`, and keep both in step with
`docs/PRIVACY.md` in the app repository. Dioptra's pages keep their own look (teal and amber, inline mark)
and load nothing: each carries a `Content-Security-Policy` meta tag of `default-src 'none'`.

The support page's "Known issues in versions 1.0 and 1.1" section, and the version-1.0 note in the Photos
and Mail answer, come out once 1.2 is on the App Store and 1.0 is no longer in use. Check the 1.2 release
notes against each known issue first.

Until a 1.2 build has passed the app's `docs/TEST_ROUTINE.md`, both pages describe 1.2 as planned, not as
fact: the support page's "planned for version 1.2" sentences (known issues, the Reclaim paragraph, "at
least" in the Space answer, "planned to be the default from 1.2" for folder sizes) and the policy's
"Ratings and reviews" section. When 1.2 ships, re-check each against the shipped build before rewording it
as fact. For the ratings text in particular: whether the prompt exists and how often it can appear, whether
Rate Dioptra… opens the App Store app (an `https` link opens the default browser), and what the app stores
to decide when to ask. 1.2's Help ▸ Privacy Policy opens `/dioptra/privacy.html` (`AppCommands.privacyPolicyURL`
in the app), so the policy's "`/dioptra/`, which Dioptra 1.1 opens" stays true; at most, add that 1.2 opens
`privacy.html`.

In 1.2, a Reclaim started inside a `.git`, `.svn` or `.hg` folder, the Trash, a media library or project
bundle, or a device backup offers nothing (`SpaceAnalyzer.isWithinProtectedFolder`). The home Library is
deliberately left out of that check, so the support page still says not to start Reclaim from inside
Library. That sentence can go only once the app refuses a Library starting folder too.

The policy's support-email, website and rights sections are adapted from Pryglass's policy
(`/pryglass/privacy.html`, sections 1 and 11 to 13) and describe the same mailbox. Keep the retention period
and the legal basis in step between the two.

They differ on one sentence, where the emails are kept. Pryglass's section 11 says the mailbox is hosted by
a provider "acting on my behalf" and that Standard Contractual Clauses protect any transfer outside the EEA.
Dioptra's says only that the provider holds the emails under its own terms and may store them outside the
EEA, because the published address is a consumer Outlook.com account (live.no), which comes with no data
processing agreement, so neither claim could be shown to hold. Which mailbox support uses, and whether it has such an
agreement, is the owner's decision; once it is made, give both policies the same sentence.
