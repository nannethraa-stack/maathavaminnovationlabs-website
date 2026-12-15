# Production release checklist — Maathavam Innovation Labs

## Current release state
- The redesign is on `website-redesign/phase-1` and is reviewed through PR #4.
- Vercel reported successful deployments for the current branch commit; these are preview deployments, not proof that the custom production domain serves this revision.
- Do not merge or change production domains until the checks below are complete.

## Before merge
- [ ] Add the approved generated laboratory image to `assets/images/`, optimize it for web delivery, and reference the local asset from `about.html`.
- [ ] Confirm the exact production project and its configured production branch in Vercel. Verify the custom domain is attached to that project and that `main` is the intended production branch.
- [ ] Review all six pages on desktop and mobile: Home, About, Technology, Partnerships, Contact and Privacy.
- [ ] Verify navigation, all CTA links, keyboard focus, mobile menu, image loading, browser console and responsive layouts.
- [ ] Test contact-form validation and complete a real delivery test to founders@maathavaminnovationlabs.com. Confirm any first-use FormSubmit recipient activation.
- [ ] Confirm legal entity name, contact details, privacy notice, DPIIT wording and image rights.
- [ ] Run Lighthouse or equivalent performance/accessibility checks and verify canonical URLs, sitemap.xml and robots.txt.
- [ ] Confirm a rollback target: the last known-good production deployment.

## Production release sequence
1. Record the current production deployment URL and commit SHA.
2. Confirm all pre-merge checks are complete and approve PR #4.
3. Merge the reviewed branch into `main` using the repository's normal merge policy.
4. Confirm Vercel creates a **production** deployment from `main` (not a preview deployment).
5. Verify the production domain serves the new commit over HTTPS.
6. Smoke-test all six routes, contact delivery, mobile layout, image loading, metadata and sitemap.
7. If any critical check fails, roll back to the recorded last-known-good Vercel production deployment and investigate before retrying.

## Scope controls
- No DNS, nameserver, CloudFront, AWS, or unrelated application changes are part of this release.
- Do not publish confidential concept details, unverified claims, partner logos, patent claims or clinical/performance outcomes.
- Keep the PR unmerged until the owner approves the final preview and release checks.
