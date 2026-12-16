# Change Log

## [4.18.1](https://github.com/frontegg/frontegg-vue/compare/v4.18.0...v4.18.1) (2026-12-16)

- FR-29321 - Fixed login box treating redirect path prefixes as Frontegg routes


- FR-24457 - Fixed account search showing results of an older search
- FR-27918 - Fixed SSO guide IdPs staying disabled after going back



## [4.18.0](https://github.com/frontegg/frontegg-vue/compare/v4.17.3...v4.18.0) (2026-11-26)

- FR-28678 - Fixed ua-parser-js ReDoS in the admin portal
- FR-27878 - Added WhatsApp channel to MFA SMS pre-verify


- FR-28670 - Added option to skip the SSO issuer URL check when the page CSP blocks it (behind flag)



## [4.17.3](https://github.com/frontegg/frontegg-vue/compare/v4.17.2...v4.17.3) (2026-11-16)

- FR-28071 - Added environment roles to the invite user dialog

- FR-28423 - Fixed activation losing the redirect when another user is signed in (behind flag)

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Dependency-only change, but it ships auth/admin UX fixes (invites and activation redirect) that can affect user onboarding flows.
> 
> **Overview**
> Bumps **`@frontegg/js`** in **`packages/vue`** from **7.134.0** to **7.136.0**, with **`yarn.lock`** updated for the matching **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** pins.
> 
> Consumers of the Vue SDK pick up Admin Portal **7.136.0** behavior, including **environment roles in the invite-user dialog** (FR-28071) and a fix for **activation redirect loss when another user is already signed in**, gated behind a feature flag (FR-28423).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit e2f584276ec3ed71e484b034f899fe3a90f23615. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.17.2](https://github.com/frontegg/frontegg-vue/compare/v4.17.1...v4.17.2) (2026-11-11)

- FR-28071 - Fixed environment roles hidden for accounts targeted by tenant
- FR-28071 - Fixed new environments missing until a page refresh
- FR-28071 - Fixed the roles +N cut off for long role names

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only version bump with no local source changes; risk is limited to behavior changes in the pinned Frontegg release.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.133.0** to **7.134.0**, with **`yarn.lock`** updated for the matching **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** versions. No application code in this repo changes; consumers of **`@frontegg/vue`** pick up upstream Admin Portal fixes (FR-28071) for tenant-targeted environment roles visibility, new environments showing without refresh, and long role-name **+N** display.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit e582b5c2e445c5a628cc67b2b7f5155ad374988b. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.17.1](https://github.com/frontegg/frontegg-vue/compare/v4.17.0...v4.17.1) (2026-10-29)

- FR-28081 - Fixed the admin portal rendering before the metadata overrides load

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only bump with no local code changes; risk is limited to upstream 7.133.0 behavior in the admin portal loading path.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.132.0** to **7.133.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** packages move to the same version.
> 
> There are no application code changes in this repo—the update pulls in upstream **Admin Portal** behavior from **7.133.0**, including **FR-28081**, which fixes the admin portal rendering before metadata overrides finish loading.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 5a9e8a9bacee5d969fe55ceda16f01dd3ebada52. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-27164 - Added roleVisibility option for the Admin Portal Roles page

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency version bump only with lockfile updates; no local logic changes, though consumers inherit new Admin Portal configuration from the upstream release.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.131.0** to **7.132.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** entries move to **7.132.0** as well.
> 
> There are no application or wrapper code changes in this repo—the update pulls in upstream Admin Portal behavior from that release, including the **`roleVisibility`** option for the Roles page (FR-27164) described in the PR notes.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 280ca3076feb988b49516522ef93752a61d7d369. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.17.0](https://github.com/frontegg/frontegg-vue/compare/v4.16.1...v4.17.0) (2026-10-25)

- FR-27164 - Added roleVisibility option for the Admin Portal Roles page

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency version bump only with lockfile updates; no local logic changes, though consumers inherit new Admin Portal configuration from the upstream release.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.131.0** to **7.132.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** entries move to **7.132.0** as well.
> 
> There are no application or wrapper code changes in this repo—the update pulls in upstream Admin Portal behavior from that release, including the **`roleVisibility`** option for the Roles page (FR-27164) described in the PR notes.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 280ca3076feb988b49516522ef93752a61d7d369. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-27075 - Added SSO enforcement handling on tenant switch and token refresh

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Upgrades auth-related Frontegg SDK behavior (SSO enforcement on tenant switch and token refresh) via dependency only, with no local code review of those paths.
> 
> **Overview**
> Bumps the Vue package’s `@frontegg/js` dependency from **7.130.0** to **7.131.0** and refreshes `yarn.lock` for the aligned `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api` versions. There are no application code changes in this repo; consumers of `@frontegg/vue` pick up upstream **7.131.0** behavior, including SSO enforcement handling on tenant switch and token refresh (FR-27075).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 76cbe983c2f78b61f1518d042cdf45ef34f337b5. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.16.1](https://github.com/frontegg/frontegg-vue/compare/v4.16.0...v4.16.1) (2026-10-6)

- FR-26746 - Fixed the infinite loader on Resend invitation email failure


- FR-27326 - Fixed double redirect to sso

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only bump with no local code changes; SSO redirect behavior may change via the updated @frontegg/js runtime.
> 
> **Overview**
> Bumps the **`@frontegg/vue`** package’s **`@frontegg/js`** dependency from **7.128.0** to **7.130.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** packages move to **7.130.0** as well.
> 
> There are **no application source changes** in this repo—only the version pin and lockfile. Per the PR notes, the upstream release is intended to address **FR-27326** (double redirect during SSO).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 494ea31b6c61b437fbf473e6b377aa39c4587ce1. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.16.0](https://github.com/frontegg/frontegg-vue/compare/v4.15.1...v4.16.0) (2026-9-27)

- FR-26965 - Added request details, title and a clearer layout to the approval flow page
- FR-26993 - Added invite link V1 fallback stranded on next&#x2F;v7.125.x
- FR-24962 - Changed the MFA SMS factor label to &#39;Phone number&#39; in LoginBox and the Admin Portal

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only bump with no local logic changes; behavior shifts come from the upstream Frontegg release and should be validated in auth/admin flows.
> 
> **Overview**
> Bumps the Vue SDK’s **`@frontegg/js`** dependency from **7.127.0** to **7.128.0** and refreshes **`yarn.lock`** for the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** packages. There are no application code changes in this repo—the update pulls in the Admin Portal / shared JS release that includes approval-flow UI improvements (request details, title, clearer layout), an invite-link V1 fallback, and renaming the MFA SMS factor label to **Phone number** in LoginBox and Admin Portal.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit f87d5c7305a05daf54b2d258f98d2e2ab653ad4b. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.15.1](https://github.com/frontegg/frontegg-vue/compare/v4.15.0...v4.15.1) (2026-9-22)

- FR-27124 - Fixed the edit account name action showing on the root account

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only bump with no local logic changes; risk is limited to upstream 7.127.0 behavior in the Admin Portal.
> 
> **Overview**
> Bumps the Vue SDK’s **`@frontegg/js`** dependency from **7.126.0** to **7.127.0** and refreshes **`yarn.lock`** so related **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** entries align on **7.127.0**. There are no application or library source edits in this repo—the Admin Portal behavior change (FR-27124: hide **edit account name** on the root account) ships in the updated Frontegg packages consumed by **`@frontegg/vue`**.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit fff00c80b79436130018eac005a03d880b3134a2. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.15.0](https://github.com/frontegg/frontegg-vue/compare/v4.14.0...v4.15.0) (2026-9-15)

- FR-27031 - Added the @frontegg&#x2F;js SDK identifier to outgoing requests

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only version bump with no local logic changes; risk is limited to upstream SDK behavior in API request headers/metadata.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.125.0** to **7.126.0** and refreshes **`yarn.lock`** for the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** versions.
> 
> There are no application code changes in this repo; consumers pick up **7.126.0** behavior (including FR-27031: attaching the **`@frontegg/js`** SDK identifier on outgoing requests) via the updated SDK.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit fadb3c5343cc7a6511296bae940b694357d7067b. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.14.0](https://github.com/frontegg/frontegg-vue/compare/v4.13.2...v4.14.0) (2026-9-6)

- FR-26860 - Fixed lastTermsCheck missing on signup when terms are text-only
- FR-25906 - Fixed the passkey button reading as disabled after a cancelled credential sheet
- FR-26334 - Fixed the MFA method-selection page painting without layout on iOS
- FR-23613 - Changed role pickers to restrict equal-level assignment
- FR-26112 - Fixed email keyboard and passkey autofill on the login identifier

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Touches auth, signup, MFA, passkeys, and role assignment via a third-party bump; no local logic changes, but regressions would affect security-sensitive flows.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.124.0** to **7.125.0** and refreshes **`yarn.lock`** for the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** packages.
> 
> This pulls in AdminPortal **7.125.0** fixes: **`lastTermsCheck`** on text-only signup terms, passkey UI after a cancelled credential sheet, MFA method-selection layout on iOS, equal-level restrictions on role pickers, and login identifier email keyboard / passkey autofill.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit ab497708c7e71273c1d125921dc8594d2fdc4c2f. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.13.2](https://github.com/frontegg/frontegg-vue/compare/v4.13.1...v4.13.2) (2026-8-17)

- FR-26036 - Fixed tenant selection takes precedence over skipUserLoading

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only version bump with no local code changes; risk is limited to upstream Frontegg SDK behavior in auth/tenant loading flows.
> 
> **Overview**
> Bumps the Vue package’s `@frontegg/js` dependency from **7.123.0** to **7.124.0** and refreshes `yarn.lock` so related `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api` resolve to the same version.
> 
> Consumers of `@frontegg/vue` pick up upstream **7.124.0** behavior, including the fix for **FR-26036** where tenant selection no longer incorrectly overrides `skipUserLoading`.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 708a44f3f148c4542bd6911674b97ede1fc09678. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.13.1](https://github.com/frontegg/frontegg-vue/compare/v4.13.0...v4.13.1) (2026-8-17)

- FR-26036 - Added tenantChoicePending to fix the hosted postlogin vs tenant-chooser race
- FR-26413 - Fixed the identifier field showing the default keyboard instead of the email keyboard on iOS
- FR-23291 - Added Admin Portal users filter by role UI

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Dependency-only change, but it updates auth/login and Admin Portal flows (tenant selection race, login UI), so regression risk is in those user-facing paths rather than in this repo’s code.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.122.0** to **7.123.0** and refreshes **`yarn.lock`** for the matching **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** versions. There are no local source changes in this repo—consumers pick up upstream Admin Portal / SDK behavior from the new release.
> 
> Notable fixes and features carried in via **7.123.0** (per release notes): **`tenantChoicePending`** to address a hosted post-login vs tenant-chooser race, correct **email keyboard** on iOS for the identifier field, and **Admin Portal users filter by role** UI.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit f633f6e10b43f1e6149e9badcf0af25d3e556e7d. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.13.0](https://github.com/frontegg/frontegg-vue/compare/v4.12.0...v4.13.0) (2026-8-2)

- FR-24113 - Added mobile-friendly authenticator setup-key enrollment UI
- FR-24965 - Added remember last used MFA factor preference
- FR-26112 - Fixed iOS Password AutoFill on the embedded login page

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Dependency-only change, but the upgraded SDK touches MFA enrollment, MFA preference, and embedded login/AutoFill—auth flows that warrant regression testing even without local code edits.
> 
> **Overview**
> Updates **`@frontegg/js`** in `packages/vue/package.json` from **7.121.0** to **7.122.0**, with **`yarn.lock`** pinned to the matching **`@frontegg/types`**, **`redux-store`**, and **`rest-api`** **7.122.0** artifacts. No local Vue source changes—consumers pick up upstream Admin Portal / auth UI behavior from the new SDK release.
> 
> Per release notes, **7.122.0** brings mobile-friendly authenticator setup-key enrollment, remembering the last used MFA factor, and an iOS Password AutoFill fix on the embedded login page.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 544b7d562a7be5671bb86e24297d797354906fe2. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.12.0](https://github.com/frontegg/frontegg-vue/compare/v4.11.9...v4.12.0) (2026-7-27)

- FR-25731 - Fixed chooser load-error state seeding when switchable list empties after opening


- FR-25731 - Added post-auth Choose Organization step in login-box (forward-port of #2864 to v7.120.x)

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Login and organization-selection flows come from the upgraded Frontegg SDK; risk is moderate because auth UX changes without local code review in this PR.
> 
> **Overview**
> Bumps the Vue package’s `@frontegg/js` dependency from **7.119.0** to **7.121.0** and refreshes `yarn.lock` so the linked `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api` packages align on **7.121.0**. There are no application source changes in this repo—consumers pick up upstream Admin Portal / login-box behavior from that release (e.g. post-auth **Choose Organization** and chooser load-error handling per FR-25731).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 46a4b821d0d7b2ee1fbb643ac4563cc912fe7842. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-26014 - Added admin-box addressType redux branch (external instant-nav) [7.119.x]

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Scope is limited to upgrading Frontegg SDK packages; behavior changes come from the upstream 7.119.0 release rather than local code edits.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.118.0** to **7.119.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** packages move to the same version.
> 
> This pulls in Admin Portal **7.119.x**, including **FR-26014** (admin-box **`addressType`** redux branch for external instant-nav). There are no application source changes in this repo—only the version pins.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 248a634c133f0cd6073b32beffc59003c4351040. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.9](https://github.com/frontegg/frontegg-vue/compare/v4.11.8...v4.11.9) (2026-7-23)

- FR-26014 - Added admin-box addressType redux branch (external instant-nav) [7.119.x]

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Scope is limited to upgrading Frontegg SDK packages; behavior changes come from the upstream 7.119.0 release rather than local code edits.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.118.0** to **7.119.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** packages move to the same version.
> 
> This pulls in Admin Portal **7.119.x**, including **FR-26014** (admin-box **`addressType`** redux branch for external instant-nav). There are no application source changes in this repo—only the version pins.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 248a634c133f0cd6073b32beffc59003c4351040. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-24939 - Fixed native step-up challenge not rendering in the embedded login WebView
- FR-24853 - Removed identifiers flag

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Login and step-up flows change via upstream auth SDK behavior even though this repo only bumps versions; regression risk is moderate for embedded WebView and identifier-related config.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.117.0** to **7.118.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** entries move to the same version.
> 
> There are no changes to Vue wrapper source in this PR; consumers pick up upstream AdminPortal behavior from **7.118.0**, including fixes for **native step-up challenge rendering in the embedded login WebView** (FR-24939) and **removal of the identifiers flag** (FR-24853).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit b3830c214bda967512e272ac6ddeb30d50372782. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-23757 - Fixed the actor of system audit logs to not be unknown

- FR-25580 - Fixed token refresh resilience with retry backoff

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Touches auth-related upstream SDK versions (token refresh behavior) without local code review in this PR; regression risk is mainly in login/session flows after upgrade.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.115.0** to **7.117.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** entries move to **7.117.0** as well. There are no application source changes in this repo—consumers pick up upstream Admin Portal / SDK behavior from the new release (e.g. improved token refresh with retry backoff per FR-25580).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 5c3a2539d9acc308629506863a8d0b8d84f710c2. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.8](https://github.com/frontegg/frontegg-vue/compare/v4.11.7...v4.11.8) (2026-7-6)

- FR-23757 - Fixed the actor of system audit logs to not be unknown

- FR-25580 - Fixed token refresh resilience with retry backoff

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Touches auth-related upstream SDK versions (token refresh behavior) without local code review in this PR; regression risk is mainly in login/session flows after upgrade.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.115.0** to **7.117.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** entries move to **7.117.0** as well. There are no application source changes in this repo—consumers pick up upstream Admin Portal / SDK behavior from the new release (e.g. improved token refresh with retry backoff per FR-25580).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 5c3a2539d9acc308629506863a8d0b8d84f710c2. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-24939 - Fixed step-up gate ignoring max_age when the token has no auth_time
- FR-24939 - Fixed mobile SDK step-up looping to a blank&#x2F;error page instead of the MFA challenge

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Dependency-only bump, but it ships auth step-up/MFA behavior changes in `@frontegg/js` that can affect login and sensitive-action flows.
> 
> **Overview**
> Bumps the Vue package’s `@frontegg/js` dependency from **7.114.0** to **7.115.0** and refreshes `yarn.lock` so the aligned `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api` packages move to **7.115.0** as well. There are no changes to Vue SDK source in this PR.
> 
> Consumers of `@frontegg/vue` pick up upstream Admin Portal / JS fixes described for this release, including step-up handling when tokens lack `auth_time` (`max_age` respected) and a fix for mobile SDK step-up routing to a blank or error page instead of the MFA challenge (FR-24939).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 55f732a5a71cec64937458df104eb87160acda13. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.7](https://github.com/frontegg/frontegg-vue/compare/v4.11.6...v4.11.7) (2026-6-25)

- FR-24988 - Fixed hosted login box accessibility issues
- FR-25494 - fixed stale frontegg oauth stale

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Version pin and lockfile update only; behavior changes live in the external `@frontegg/js` package rather than modified local logic.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.113.0** to **7.114.0** and refreshes **`yarn.lock`** so the aligned Frontegg stack (`@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`) resolves to **7.114.0** as well.
> 
> There are **no application source changes** in this repo—consumers pick up upstream fixes from that release, including **hosted login box accessibility** (FR-24988) and **stale Frontegg OAuth** handling (FR-25494).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit c7e1b3574ac818d377d447ef52dc1dfda6912dea. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.6](https://github.com/frontegg/frontegg-vue/compare/v4.11.5...v4.11.6) (2026-6-22)

- FR-24579 - Fixed admin-portal white screen in mobile SDK by refreshing session from native tokens

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Version pin and lockfile update only; auth/session behavior changes live in the upstream `@frontegg/js` package rather than local code.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.112.0** to **7.113.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** entries move to the same version.
> 
> There are no application source changes in this repo; consumers of **`@frontegg/vue`** pick up upstream **7.113.0** behavior, including the admin-portal fix for a mobile SDK white screen by refreshing the session from native tokens (**FR-24579**).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 7fe5480c41dff9486d1c7b1f0fef1b71902648c7. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.5](https://github.com/frontegg/frontegg-vue/compare/v4.11.4...v4.11.5) (2026-6-22)

- FR-24579 - Fixed admin-portal redirect race on native auth handoff
- FR-24579 - Fixed admin-portal mobile bridge capability gating and stuck loading

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Touches auth/admin-portal behavior via an SDK upgrade, but scope is limited to a patch dependency bump with no local logic changes.
> 
> **Overview**
> Bumps **`@frontegg/js`** from **7.111.0** to **7.112.0** in `packages/vue` and refreshes **`yarn.lock`** for the linked **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** packages at the same version.
> 
> This pulls in upstream Admin Portal fixes (FR-24579): redirect race on native auth handoff and mobile bridge capability gating that could leave loading stuck. No application source in this repo changes—only the SDK dependency pin.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit b2aad4e2c939ec5cd409c5c3310830fed538da4d. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.4](https://github.com/frontegg/frontegg-vue/compare/v4.11.3...v4.11.4) (2026-6-21)

- FR-24579 - Added native token bridge for the admin portal (no second login)
- FR-20973 - Fixed sso with username
- FR-20975 - Fixed description username login with magic code
- FR-22194 - Fixed error massage of username already exists missing from UI
- FR-20977 - Fixed resend with username in magic link

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only bump with no local code changes; risk is limited to upstream 7.111.0 behavior in auth/admin flows.
> 
> **Overview**
> Updates the Vue package to **`@frontegg/js` 7.111.0** (from 7.110.0) and locks **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** to the matching 7.111.0 versions in `yarn.lock`. There are **no application source changes** in this repo—behavior comes from the upstream release (admin portal native token bridge, SSO/username and magic-link fixes per the PR notes).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 4b76ec3a0ab76b81def9c1f4a6266be0688f6fb2. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.3](https://github.com/frontegg/frontegg-vue/compare/v4.11.2...v4.11.3) (2026-6-4)

- FR-25111 - Fixed tenant regex

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Version pin and lockfile update only; no application logic changed in this repository.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.109.0** to **7.110.0** and refreshes **`yarn.lock`** so the aligned **`@frontegg/types`**, **`redux-store`**, and **`rest-api`** packages resolve at the same version.
> 
> This is a **dependency-only** change in this repo; the Admin Portal behavior called out in the PR (e.g. **FR-25111** tenant regex fix) ships in the upstream Frontegg release, not in local source edits here.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit eac88848150ce56c3a8d660b926cc50153b2dce9. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.2](https://github.com/frontegg/frontegg-vue/compare/v4.11.1...v4.11.2) (2026-6-1)

- FR-25022 - Changed phone validations

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Dependency-only change, but it pulls in altered phone validation in the Frontegg Admin Portal path, which can affect user profile/signup flows.
> 
> **Overview**
> Bumps the Vue package’s **`@frontegg/js`** dependency from **7.108.0** to **7.109.0** and refreshes **`yarn.lock`** so transitive **`@frontegg/types`**, **`@frontegg/redux-store`**, and **`@frontegg/rest-api`** align on **7.109.0**.
> 
> Per the release notes, **7.109.0** includes **FR-25022** (updated **phone validation** behavior in the Admin Portal stack). There are **no other code changes** in this repo—only the version pins.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 6cd80e3c895a9c7166a5fce76b5384c1affbbfcb. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.1](https://github.com/frontegg/frontegg-vue/compare/v4.11.0...v4.11.1) (2026-5-19)

- FR-23507 - Fixed custom login box favicon not displaying pulls from main login box instead

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Low risk dependency bump in the Vue package; primary risk is unintended behavior changes introduced by the upstream Frontegg release.
> 
> **Overview**
> Updates the `@frontegg/vue` package to depend on `@frontegg/js@7.108.0` (from `7.107.0`).
> 
> Regenerates `yarn.lock` to pull in the aligned `7.108.0` Frontegg transitive packages (`@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit e7f0311cc87f3f688a123b6863b73afdd34f625b. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.11.0](https://github.com/frontegg/frontegg-vue/compare/v4.10.17...v4.11.0) (2026-5-17)

- FR-24663 - Fixed country restriction dark theme input
- FR-24664 - Fixed country field background in modern theme
- FR-24693 - Fixed country restriction admin portal not full list of countries display for allow deny lists
- FR-24661 - Fixed country restriction tip counter updates
- FR-24667 - Added country restriction admin portal current country is not added to the list after enabling the counter restriction toggle

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Low risk dependency-only change; behavior changes are limited to whatever updates ship in `@frontegg/js` and its transitive packages.
> 
> **Overview**
> Updates the Vue package to use `@frontegg/js` `7.107.0` (from `7.106.0`).
> 
> Refreshes `yarn.lock` accordingly, pulling in the matching `7.107.0` versions of Frontegg transitive deps (`@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 90e70a3d2070a696b47aa1a5ce4e4d3b7fb67f03. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-24187 - Fixed CPU issues

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Low-risk dependency update, but it may introduce behavior/performance changes from the upstream `@frontegg/*` packages at runtime.
> 
> **Overview**
> Updates the `@frontegg/vue` package to depend on `@frontegg/js` `7.106.0` (from `7.105.0`).
> 
> Regenerates `yarn.lock` to pull in the corresponding `7.106.0` versions of related transitive Frontegg packages (`@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit b2af4f5010ebbe85aba9301ad776b3b5844a5af2. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.17](https://github.com/frontegg/frontegg-vue/compare/v4.10.16...v4.10.17) (2026-5-5)

- FR-24187 - Fixed CPU issues

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Low-risk dependency update, but it may introduce behavior/performance changes from the upstream `@frontegg/*` packages at runtime.
> 
> **Overview**
> Updates the `@frontegg/vue` package to depend on `@frontegg/js` `7.106.0` (from `7.105.0`).
> 
> Regenerates `yarn.lock` to pull in the corresponding `7.106.0` versions of related transitive Frontegg packages (`@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`).
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit b2af4f5010ebbe85aba9301ad776b3b5844a5af2. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-23435 - Added country restriction features to Security Center
- FR-23515 - Fixed wrong audit log tooltips
- FR-23524 - Added guidesCdnUrl to SSOPage

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Dependency-only update, but it upgrades the core `@frontegg/js` bundle (and transitive `@frontegg/*` packages), which could change AdminPortal/auth behavior at runtime.
> 
> **Overview**
> Updates the Vue package to use `@frontegg/js` `7.105.0` (from `7.104.0`).
> 
> Refreshes `yarn.lock` to pull the matching `7.105.0` versions of `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api`.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit 95ef6c5e0e0819bab4793ff66f705def64f3db1b. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.16](https://github.com/frontegg/frontegg-vue/compare/v4.10.15...v4.10.16) (2026-3-31)

- FR-23900 - Added validation for reset password token and improved user feedback for expired links

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Moderate risk because this updates a core third-party auth/admin SDK and its transitive packages, which can change runtime behavior without local code changes.
> 
> **Overview**
> Updates the Vue package to use `@frontegg/js@7.104.0`, with `yarn.lock` reflecting the corresponding bumps to `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api`.
> 
> No application code changes are included; the PR is purely a dependency/lockfile upgrade.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit f8399726c614fb62e54ec62247facbcb015a6197. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.15](https://github.com/frontegg/frontegg-vue/compare/v4.10.14...v4.10.15) (2026-3-19)

- FR-23610 - Added login completed GTM
- FR-23421 - Added support for CMC SCIM guide dialog and fix SSO guide

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Low risk dependency bump limited to the Vue package; behavior changes come only from upstream `@frontegg/*` packages and should be validated with smoke/regression tests.
> 
> **Overview**
> Updates the `@frontegg/vue` package to depend on `@frontegg/js` `7.103.0` (from `7.102.0`).
> 
> Regenerates `yarn.lock` to pull in matching `@frontegg/*` transitive version bumps (`types`, `redux-store`, `rest-api`) aligned to `7.103.0`.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit e50decf54640fa19b2d02428a3f51a4da2768b51. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.14](https://github.com/frontegg/frontegg-vue/compare/v4.10.13...v4.10.14) (2026-3-8)

- FR-22979 - Changed callback in InviteUserForm to handle errors and reset form state

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Dependency-only update, but it bumps the Frontegg SDK and its transitive `@frontegg/*` packages, which may change authentication/admin-portal behavior at runtime.
> 
> **Overview**
> Updates `@frontegg/vue` to depend on `@frontegg/js@7.102.0` (from `7.101.0`).
> 
> Regenerates `yarn.lock` accordingly, moving the pinned `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api` packages to `7.102.0` to match.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit a0129bf3e5ae458d533cbe2342196516f5cabc6f. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.13](https://github.com/frontegg/frontegg-vue/compare/v4.10.12...v4.10.13) (2026-2-16)

- FR-22346 - Fixed enable session per tenant data mismatch between user jwt and sdk    
- FR-22346 - Fixed enable session per tenant data mismatch between user jwt and sdk    

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only bump with no in-repo logic changes; primary risk is behavioral change/regression coming from the updated Frontegg SDK.
> 
> **Overview**
> Updates `@frontegg/vue` to depend on `@frontegg/js` `7.101.0` (from `7.100.0`).
> 
> Refreshes `yarn.lock` to pull the matching `7.101.0` Frontegg package set (`@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`).
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit 35b40f1e3de097fb63ff365e55c18de0475d90d1. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.12](https://github.com/frontegg/frontegg-vue/compare/v4.10.11...v4.10.12) (2026-2-10)

- FR-23484 - Added an option to render SSO guides outside of admin box

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dependency-only version bump with no source code changes; risk is limited to behavior changes introduced by the upstream Frontegg packages.
> 
> **Overview**
> Updates the `@frontegg/vue` package to depend on `@frontegg/js` `7.100.0` (from `7.99.0`).
> 
> Refreshes `yarn.lock` to pull the matching `7.100.0` Frontegg dependency set (`@frontegg/js`, `@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`).
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit 404c40de2195c9b29b282700358ba56fd41f258d. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.11](https://github.com/frontegg/frontegg-vue/compare/v4.10.10...v4.10.11) (2026-1-27)

- FR-22263 - Fixed publish

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> Updates Frontegg dependencies to the latest 7.99.0 release.
> 
> - Bumps `@frontegg/js` to `7.99.0` in `packages/vue/package.json`
> - Refreshes `yarn.lock` to `7.99.0` for transitive Frontegg packages (`@frontegg/types`, `@frontegg/rest-api`, `@frontegg/redux-store`)
> 
> No source code changes.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit e49d9f6f1c0286f6170dddfc3bc0f4f957de2575. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.10](https://github.com/frontegg/frontegg-vue/compare/v4.10.9...v4.10.10) (2026-1-14)

- FR-23141 - Added username edit config

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Dependency upgrade**
> 
> - Bumps `@frontegg/js` from `7.96.0` to `7.97.0` in `packages/vue/package.json`
> - Updates lockfile to `@frontegg/js@7.97.0` and aligned transitive deps: `@frontegg/types@7.97.0`, `@frontegg/redux-store@7.97.0`, `@frontegg/rest-api@7.97.0`
> 
> *Scope/Risk*: Dependency-only change; no source code modifications.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit 6979fa195aabeabee21eda71492c57da9607ca3c. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.9](https://github.com/frontegg/frontegg-vue/compare/v4.10.8...v4.10.9) (2026-1-5)

- FR-17084 - Fixed loader

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Dependency upgrade**
> 
> - Bumps `@frontegg/js` from `7.95.0` to `7.96.0` in `packages/vue/package.json`
> - Updates `yarn.lock` to `7.96.0` for transitive Frontegg packages: `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api`
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit b374baa18c35aca24a33aefd0119a85193f79ff6. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-21830 - Fixed IP location

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> Bumps `@frontegg/js` to 7.95.0 and updates related Frontegg packages in the lockfile.
> 
> - **Dependencies**:
>   - Upgrade `@frontegg/js` to `7.95.0` in `packages/vue/package.json`.
>   - Align `yarn.lock` to `7.95.0` for `@frontegg/js`, `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api`.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit 4b2596a7dd8cfa3bccc549873d9ab3e9ee09fe1b. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.8](https://github.com/frontegg/frontegg-vue/compare/v4.10.7...v4.10.8) (2025-12-11)

- FR-21830 - Fixed IP location

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> Bumps `@frontegg/js` to 7.95.0 and updates related Frontegg packages in the lockfile.
> 
> - **Dependencies**:
>   - Upgrade `@frontegg/js` to `7.95.0` in `packages/vue/package.json`.
>   - Align `yarn.lock` to `7.95.0` for `@frontegg/js`, `@frontegg/types`, `@frontegg/redux-store`, and `@frontegg/rest-api`.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit 4b2596a7dd8cfa3bccc549873d9ab3e9ee09fe1b. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->
- FR-22289 - Added support new columns in users table

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> Updates @frontegg/js to 7.94.0 and refreshes related Frontegg dependencies in yarn.lock.
> 
> - **Dependencies**:
>   - Bump `@frontegg/js` to `7.94.0` in `packages/vue/package.json`.
>   - Update lockfile to `@frontegg/*` `7.94.0` (`js`, `types`, `redux-store`, `rest-api`).
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit 072c460ec9997a7f61b29ecaabc04150fb6f7c6c. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.7](https://github.com/frontegg/frontegg-vue/compare/v4.10.6...v4.10.7) (2025-11-30)

- FR-22193 - Added admin portal support for searching by username, email, name, etc. in the users table

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> Upgrade Frontegg JS SDK to 7.93.0 and align related Frontegg packages in yarn.lock.
> 
> - **Dependencies**:
>   - Bump `@frontegg/js` to `7.93.0` in `packages/vue/package.json`.
>   - Update lockfile to `7.93.0` for related packages: `@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api`.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit 417623b16711d4e7b6df3aab797d7bf626f64441. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.6](https://github.com/frontegg/frontegg-vue/compare/v4.10.5...v4.10.6) (2025-10-19)

- FR-22210 - Added Netherlands
- FR-22239 - Fixed share link design and texts


- FR-22258 - Added approval flow

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> Upgrade Frontegg JS SDK to 7.92.0 in the Vue package, aligning related Frontegg dependencies.
> 
> - **Dependencies**:
>   - Update `packages/vue/package.json`: bump `@frontegg/js` from `7.90.0` to `7.92.0`.
>   - Align Frontegg ecosystem versions in lockfile: `@frontegg/types`, `@frontegg/redux-store`, `@frontegg/rest-api` to `7.92.0`.
> 
> <sup>Written by [Cursor Bugbot](https://cursor.com/dashboard?tab=bugbot) for commit ed20b934cd816999ff290141cd9b30880f91255d. This will update automatically on new commits. Configure [here](https://cursor.com/dashboard?tab=bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## [4.10.5](https://github.com/frontegg/frontegg-vue/compare/v4.10.4...v4.10.5) (2025-9-25)

- FR-22238 - Added a &#39;Back&#39; button when both link and form invitations …
- FR-22167 - Fixed username field to be hidden by default in the invite…


- FR-22185 - Fixed running afterAuthRedirect in social login callback
- FR-22201 - Added invitation user form state preservation for enhanced…


- FR-22185 - Added support for whitelisting direct login action with metadataOverrides



## [4.10.4](https://github.com/frontegg/frontegg-vue/compare/v4.10.3...v4.10.4) (2025-9-14)

- FR-22130 - Removed autoFocus from invite user&#39;s email field 



## [4.10.3](https://github.com/frontegg/frontegg-vue/compare/v4.10.2...v4.10.3) (2025-9-10)

- FR-22001 - Added Embedded Social Login in MobileSDK

- FR-22006 - Fixed signup login direct action with basename



## [4.10.2](https://github.com/frontegg/frontegg-vue/compare/v4.10.1...v4.10.2) (2025-9-3)

- FR-21916 - Added username field to InviteUserForm with validation
- FR-21330 - Fixed empty names
- FR-22047 - Fixed user invite initial dialog to use inviteByEmailEnable...
- FR-21924 - Added roles to invitation link flow
- FR-21914 - Added smart navigation for invite dialog based on enabled …
- FR-21913 - Added dialog step management enum and logic for enhanced invite user modal


- FR-22006 - Added signup to login direct action
- FR-21912 - Added InvitationLink component (basic version)
- FR-21911 - Added InviteUserViaLink component (basic version)
- FR-21910 - Added an InviteUserSelector component
- FR-21909 - Changed InviteUserForm component to separate file from InviteUserDialog



## [4.10.1](https://github.com/frontegg/frontegg-vue/compare/v4.10.0...v4.10.1) (2025-8-12)

- FR-21734 - Added the applications that are free-access for this tenant to the user&#39;s application list
- FR-21350 - Added FREE-ACCESS application tenant to the user&#39;s application list
- FR-21495 - Changed Georgia phone country code as requested

- FR-21351 - Changed user loading methods to use the new V3 API
- FR-21350 - Added usage for tenant-application access types in hosted Admin box


## [4.10.0](https://github.com/frontegg/frontegg-vue/compare/v4.9.1...v4.10.0) (2025-7-29)

- FR-21351 - Changed user loading methods to use the new V3 API
- FR-21350 - Added usage for tenant-application access types in hosted Admin box
 - FR-20601 - Fixed metadata sync when using custom signup fields
- FR-20601 - Fixed custom signup fields visiblity
- FR-21194 - Fixed translations options to have all supported languages
- FR-21242 - Added customization for select phone number country codes



## [4.9.1](https://github.com/frontegg/frontegg-vue/compare/v4.9.0...v4.9.1) (2025-6-23)

- FR-20838 - Added search for role in the edit roles dialog of users page
- FR-21222 - Fixed reset password selector icons to be aligned to the center
- FR-21206 - Fixed user goes to &quot;Forget password?&quot; page after clicking on &quot;Try another method&quot;
- FR-21208 - Added support for dynamic redirect url after signup
- FR-21174 - Changed forgot password sms option translation
- FR-21173 - Fixed password reset success state handling


- FR-0000 - Fixed node version
- FR-21160 - Removed exclusion of set user email policy state
- FR-20862 - Fixed useLoginHint and add tests to simulate hosted prelogin flow
- FR-21121 - Added reset password with email&#x2F;sms actions and a Forgot password sms otc page 
- FR-21097 - Added suspense to renderCMCComponent
- FR-21120 - Added BaseOTC component and use it in login otc flows
- FR-21112 - Added password recovery selector and a determinePasswordRecoveryStrategy function
- FR-21118 - Fixed default language handle
- FR-20838 - Added search functionality to roles popper
- FR-20178 - Added generic IdentifierField and used it in login and forgot password flows
- FR-20945 - Added username in profile
- FR-20868 - Added usernames



## [4.9.0](https://github.com/frontegg/frontegg-vue/compare/v4.8.0...v4.9.0) (2025-6-12)

- FR-20862 - Fixed useLoginHint and add tests to simulate hosted prelogin flow
- FR-21121 - Added reset password with email&#x2F;sms actions and a Forgot password sms otc page 
- FR-21097 - Added suspense to renderCMCComponent
- FR-21120 - Added BaseOTC component and use it in login otc flows
- FR-21112 - Added password recovery selector and a determinePasswordRecoveryStrategy function
- FR-21118 - Fixed default language handle
- FR-20838 - Added search functionality to roles popper
- FR-20178 - Added generic IdentifierField and used it in login and forgot password flows
- FR-20945 - Added username in profile
- FR-20868 - Added usernames

- FR-21024 - Added callback to reset password cmc
- FR-20953 - Added Display specific countries for phone number
- FR-20733 - Fixed Screen flickering after forget password success
- FR-20104 - Fixed Issue with search term persistence in the Personal and non-Personal API Tokens modals
- FR-20811 - Fixed optional localizations deep partial type
- FR-20407 - Added localization support for 25 languages



## [4.8.0](https://github.com/frontegg/frontegg-vue/compare/v4.7.2...v4.8.0) (2025-5-27)

- FR-20899 - Changed logout user session button
- FR-20901 - Fixed select actions menu item
- FR-20871 - Added support for default language
- FR-20894 - Added support regex in string input


- FR-19718 - Added username strategies

- FR-20337 - Fixed errors not displayed on submit



## [4.7.2](https://github.com/frontegg/frontegg-vue/compare/v4.7.1...v4.7.2) (2025-5-20)

- FR-20337 - Fixed errors not displayed on submit

- FR-19738 - Added support for CMC components

- FR-20047 - Added support for overrideSignupFields as string js code
- FR-19797 - Fixed bug duplicate request on double click
- FR-20479 - Added type error validation method to yup interfaces



## [4.7.1](https://github.com/frontegg/frontegg-vue/compare/v4.7.0...v4.7.1) (2025-5-5)

- FR-20047 - Added support for overrideSignupFields as string js code
- FR-19797 - Fixed bug duplicate request on double click
- FR-20479 - Added type error validation method to yup interfaces

- FR-20482 - Added one of validation method to yup boolean interface
- FR-19402 - Fixed UI delete all checkbox
- FR-20398 - Added delete all option to SCIM deletion
- FR-20047 - Added Custom Signup Fields



## [4.7.0](https://github.com/frontegg/frontegg-vue/compare/v4.6.5...v4.7.0) (2025-4-14)

- FR-18986 - Added tooltip functionality for individual chips in GroupsChipsList component
- FR-20385 - Fixed user impersonation with identifiers
- FR-20254 - Added localizations for activate with social logins
- FR-20280 - Added support for signup with phone number



## [4.6.5](https://github.com/frontegg/frontegg-vue/compare/v4.6.4...v4.6.5) (2025-3-31)

- FR-20267 - Added support for direction by metadata
- FR-20250 - Fixed min optional tests on password strength
- FR-19976 - Fixed pre step shouldn&#39;t appear when shouldSetPassword is not false


# Change Log

## [4.6.4](https://github.com/frontegg/frontegg-vue/compare/v4.6.3...v4.6.4) (2025-3-23)

- FR-19299 - Fixed Hebrew translation of password rotation
- FR-17951 - Changed the api routes of  profile pages phone number

- FR-20068 - Added password config custom tests


## [4.6.3](https://github.com/frontegg/frontegg-vue/compare/v4.6.2...v4.6.3) (2025-3-16)

- FR-20068 - Added password config custom tests
- FR-13869 - Fixed autocomplete overrides input theme
- FR-19956 - Fixed missing email for unenreolled MFA users
- FR-20037 - Fixed input focus on user invite dialog



## [4.6.2](https://github.com/frontegg/frontegg-vue/compare/v4.6.1...v4.6.2) (2025-3-5)

- FR-19452 - Added a &quot;silent refresh&quot; to switchTenant



## [4.6.1](https://github.com/frontegg/frontegg-vue/compare/v4.6.0...v4.6.1) (2025-3-4)

- FR-19752 - Fixed error not shown in custom role creation
- FR-18568 - Added password rotation support


- FR-19037 - Added fallback for skip user load
- FR-19037 - Added an option to skip user load



## [4.6.0](https://github.com/frontegg/frontegg-vue/compare/v4.5.1...v4.6.0) (2025-2-20)

- FR-18630 - Fixed input transparent autofill for vite
- FR-15942 - Changed titles in SSO configuration guides
- FR-19747 - Added a pre step toggler to the dashboard that enables a confirmation mechanism on relevant emails, to prevent automated scanners from invalidating magic links


- FR-19677 - Added hebrew translations for the pre step screens
- FR-19547 - Changed pre step titles



## [4.5.1](https://github.com/frontegg/frontegg-vue/compare/v4.5.0...v4.5.1) (2025-2-10)

- FR-19547 - Changed prestep component to get t instead of texts



## [4.5.0](https://github.com/frontegg/frontegg-vue/compare/v4.4.9...v4.5.0) (2025-2-10)

- FR-19547 - Added prestep support for auth flows
- FR-19048 - Changed sign-up with 6 digit code flow
- FR-19626 - Added support for social login eventually style
- FR-9045 - Fixed login form placeholder color



## [4.4.9](https://github.com/frontegg/frontegg-vue/compare/v4.4.8...v4.4.9) (2025-2-5)

- FR-19618 - Fixed FRONTEGG_AFTER_AUTH_REDIRECT_URL usage on custom login
- FR-19509 - Fixed sms as main auth strategy validation



## [4.4.8](https://github.com/frontegg/frontegg-vue/compare/v4.4.7...v4.4.8) (2025-2-2)

- FR-19573 - Fixed redundant required asterisk on optional field
- FR-19566 - Fixed navbar route title appearing without items
- FR-19351 - Fixed SMS input calling code replace



## [4.4.7](https://github.com/frontegg/frontegg-vue/compare/v4.4.6...v4.4.7) (2025-1-26)

- FR-19351 - Fixed MFA with SMS error and inital state bugs
- FR-19269 - Changed initial requests to run in parallel



## [4.4.6](https://github.com/frontegg/frontegg-vue/compare/v4.4.5...v4.4.6) (2025-1-16)

- FR-19387 - Fixed login with apple in iOS devices
- FR-18450 - Changed permissions tree components (refactor)



## [4.4.5](https://github.com/frontegg/frontegg-vue/compare/v4.4.4...v4.4.5) (2025-1-14)

- FR-19236 - Fixed error handling on OIDC failure
- FR-19301 - Fixed settings list item title
- FR-19121 - Fixed security center recommendations after policy changed



## [4.4.4](https://github.com/frontegg/frontegg-vue/compare/v4.4.3...v4.4.4) (2025-1-6)

- FR-19272 - Fixed sso input


- FR-19068 - Fixed MFA error appears after reset


## [4.4.3](https://github.com/frontegg/frontegg-vue/compare/v4.4.2...v4.4.3) (2024-12-31)

- FR-19220 - Fixed roles selection for MSP users
- FR-19205 - Added filter country code by country calling code
- FR-18963 - Added SMS enhancements



## [4.4.2](https://github.com/frontegg/frontegg-vue/compare/v4.4.1...v4.4.2) (2024-12-29)

- FR-19191 - Fixed infinite loop on get ip metadata



## [4.4.1](https://github.com/frontegg/frontegg-vue/compare/v4.4.0...v4.4.1) (2024-12-24)

- FR-19079 - Added Suggest Save password in mobile sdk



## [4.4.0](https://github.com/frontegg/frontegg-vue/compare/v4.3.1...v4.4.0) (2024-12-23)

- FR-19047 - Fixed permissions evalutaion when have more than one permission
- FR-18988 - Fixed missing email on MFA verification description
- FR-19068 - Fixed MFA error appears after clicking on verify another way
- FR-18917 - Fixed user roles deletion



## [4.3.1](https://github.com/frontegg/frontegg-vue/compare/v4.3.0...v4.3.1) (2024-12-19)

- FR-18683 - Changed phone number selector input



## [4.3.0](https://github.com/frontegg/frontegg-vue/compare/v4.2.2...v4.3.0) (2024-12-15)

- FR-18941 - Fixed permissions evaluation without permissions in JWT
- FR-18966 - Added override error message infrastructure


- FR-18896 - Added RTL support



## [4.2.2](https://github.com/frontegg/frontegg-vue/compare/v4.2.1...v4.2.2) (2024-12-5)

FR-18954 - Fixed MFA with email active state, step and missing erros
FR-18973 - Added login to show error page only for 5xx errors


## [4.2.1](https://github.com/frontegg/frontegg-vue/compare/v4.2.0...v4.2.1) (2024-12-3)

- FR-18925 - Fixed wrong ip presented in Audit logs table IP column


- FR-18682 - Changed country flags image


## [4.2.0](https://github.com/frontegg/frontegg-vue/compare/v4.1.0...v4.2.0) (2024-11-28)

- FR-18838 - Added MFA with email code
- FR-17593 - Fixed SAML enable with non SSO user try to login not throwing an error


# Change Log

## [4.1.0](https://github.com/frontegg/frontegg-vue/compare/v4.0.10...v4.1.0) (2024-11-21)

- FR-18699 - Removed entitlements automatic 30 seconds refresh mechanism
- FR-18138 - Added logic to improve login box and admin portal stability and resiliency



## [4.0.10](https://github.com/frontegg/frontegg-vue/compare/v4.0.9...v4.0.10) (2024-11-19)

- FR-18341 - Fixed social login button size
- FR-12722 - Fixed Incorrect order of social logins display
- FR-18646 - Fixed missing permissions with wildcard on custom roles
- FR-18341 - Fixed Google Chrome Translate feature causes a crash
- FR-16902 - Fixed login box scroll on mobile browsers



## [4.0.9](https://github.com/frontegg/frontegg-vue/compare/v4.0.8...v4.0.9) (2024-11-12)

- FR-18594 - Fixed blinking bug On IP and domain page
- FR-18499 - Fixed otc page blink
- FR-18005 - Fixed search api tokens with null descriptions 
- FR-18499 - Fixed activate with code and password
- FR-18582 - Fixed loader size and wrong massage

- FR-18561 - Fixed get ip metadata when app name is provided
- FR-17091 - Fixed long name in groups and roles



## [4.0.8](https://github.com/frontegg/frontegg-vue/compare/v4.0.7...v4.0.8) (2024-11-10)

- FR-18561 - Fixed get ip metadata when app name is provided
- FR-17091 - Fixed long name in groups and roles


### VueJS Wrapper 4.0.8:
- FR-18541: fix update version script
- FR-18541: support minor versions

## [4.0.7](https://github.com/frontegg/frontegg-vue/compare/v4.0.6...v4.0.7) (2024-11-5)

- FR-18529 - Fixed empty roles field bug when appName is provided


- FR-18353 - Fixed tooltips mount component
- FR-18476 - Added url for beforeRequestInterceptor function
- FR-18476 - Added request interceptor
- FR-18472 - Fixed Google one tap login stuck after unmounting login
- FR-18436 - Fixed activate account with empty redirect bug



## [4.0.6](https://github.com/frontegg/frontegg-vue/compare/v4.0.5...v4.0.6) (2024-10-29)

- FR-17943 - Added code pages


- FR-18427 - Added Support for triggering MFA after native passkeys &#x2F; iOS apple login
- FR-18211 - Fixed email overlapping roles field



## [4.0.5](https://github.com/frontegg/frontegg-vue/compare/v4.0.4...v4.0.5) (2024-10-22)

- FR-18356 - Fixed validations localization override type



## [4.0.4](https://github.com/frontegg/frontegg-vue/compare/v4.0.3...v4.0.4) (2024-10-10)

- FR-18217 - Fixed impersonation on embedded
- FR-18167 - Fixed back to login on magic link
- FR-8030 - Fixed website dialog cancel button typeography
- FR-17760 - Fixed empty lastSeen column on expanded user info 
- FR-17762 - Fixed tree component using mui/x-tree-view
- FR-17517 - Fixed login direct action race condition
- FR-17649 - Fixed autofill sms code iOS SDK
- FR-17650 - Fixed auto capitalize email input in login page
- FR-17443 - Fixed infinite loader when using direct login action

# Change Log

## [4.0.3](https://github.com/frontegg/frontegg-vue/compare/v4.0.2...v4.0.3) (2024-8-28)

- FR-17626 - Fix clientId on request authorize for multi-apps
- FR-17182 - Fix copy invite user link in hosted admin portal


# Change Log

## [4.0.2](https://github.com/frontegg/frontegg-vue/compare/v4.0.1...v4.0.2) (2024-8-26)


# Change Log

## [4.0.1](https://github.com/frontegg/frontegg-vue/compare/v4.0.0...v4.0.1) (2024-8-18)

- FR-17169 - Added support in send unlock account email

# Change Log

## [4.0.0](https://github.com/frontegg/frontegg-vue/compare/v3.0.37...v4.0.0) (2024-8-5)

### 🚀 Major Changes
- **Store Management:**  
  Replaced the existing Redux store with Valtio. This change significantly reduces the bundle size, removes the boilerplate code associated with generator functions, and enables actions to be `async/await`. The new approach provides better stack traces and allows actions to be awaited directly, eliminating the need for callback functions.

### 🔧 Upgrades
- **TypeScript:**  
  Upgraded TypeScript from version `v3.9.7` to `v5.5.4`. This update ensures compatibility with the latest TypeScript features and improves overall type-checking and developer experience.

- **Testing Framework:**  
  Upgraded Jest to version `v29`. This upgrade includes performance improvements, new features, and bug fixes, ensuring more reliable and faster tests.

- **UI Dependencies:**  
  Upgraded Material UI, Emotion, and Stylis to their latest versions, enhancing UI component performance, styling flexibility, and overall user experience.

- **Node.js:**  
  Upgraded Node.js from version `16` to `18.18`, ensuring compatibility with the latest features and security updates.

### 🛠 Enhancements
- **Refactor:**  
  Refactored code to use nested imports in Material UI, which helps reduce bundle size.

- **Dependencies:**  
  Incremented various dependencies, Node.js, and TypeScript to align with the latest standards and ensure better performance and security.

- **New Feature:**  
  Added a "Resend Invitation Email" action to the users table on the "All Accounts" page, improving user management capabilities.

### ⚠️ Breaking Changes
- **Permissions & Privacy Page:**  
  Removed permissions from the privacy page. The user privacy page will now be displayed for all users in the admin portal.



## [3.0.37](https://github.com/frontegg/frontegg-vue/compare/v3.0.36...v3.0.37) (2024-7-22)

- FR-16990 - Fixed social logins container styling
- FR-17117 - Added URL validation to direct login action


## [3.0.36](https://github.com/frontegg/frontegg-vue/compare/v3.0.35...v3.0.36) (2024-7-18)

- FR-17009 - Add the option to disable/enable users from users table

## [3.0.35](https://github.com/frontegg/frontegg-vue/compare/v3.0.34...v3.0.35) (2024-7-16)

* FR-17055 - Fix SSO redirect race condition



## [3.0.34](https://github.com/frontegg/frontegg-vue/compare/v3.0.33...v3.0.34) (2024-7-10)

- FR-16987 - Add additional params to vanilla js loginWithRedircet
- FR-16960 - Fix typography color in SSO guides dark mode



## [3.0.33](https://github.com/frontegg/frontegg-vue/compare/v3.0.32...v3.0.33) (2024-7-9)

- FR-16737 - Allow terms and conditions checkbox on sign up form being optional



## [3.0.32](https://github.com/frontegg/frontegg-vue/compare/v3.0.31...v3.0.32) (2024-7-4)

- FR-16881 - Fixed hosted login redirect url when using basename
- FR-16812 - Fixed dark theme disabled input palette
- FR-16704 - Fixed password meter unsuspended async component



## [3.0.31](https://github.com/frontegg/frontegg-vue/compare/v3.0.30...v3.0.31) (2024-6-30)

FR-15484 - Fix update tenant state after account settings change
FR-16613 - Add automatic sub-account access in MSP


## [3.0.30](https://github.com/frontegg/frontegg-vue/compare/v3.0.29...v3.0.30) (2024-6-5)

- FR-16513 - Show client id on all tokens in API tokens table 



## [3.0.29](https://github.com/frontegg/frontegg-vue/compare/v3.0.28...v3.0.29) (2024-5-28)

- FR-16341 - Support hiding columns in admin portal users table



## [3.0.28](https://github.com/frontegg/frontegg-vue/compare/v3.0.27...v3.0.28) (2024-5-27)

- FR-16463 - Removed domain restrictions validation when invite user from All Accounts page
- FR-16421 - Fixed error handling in edit phone number dialog

# Change Log

## [3.0.27](https://github.com/frontegg/frontegg-vue/compare/v3.0.26...v3.0.27) (2024-4-21)

- FR-15737 - Added an option for accounts to open sub-account management for their sub-accounts
- FR-15603 - Added support for embedded SCIM guides

# Change Log

## [3.0.26](https://github.com/frontegg/frontegg-vue/compare/v3.0.25...v3.0.26) (2024-4-18)

- FR-16088 - Suppot hosted admin portal
- FR-FR-15124 - Support multi-apps 

# Change Log

## [3.0.25](https://github.com/frontegg/frontegg-vue/compare/v3.0.24...v3.0.25) (2024-4-2)

- FR-15863 - Changed chip list design in admin portal
- FR-15367 - Fixed user logo upload for SCIM users
- FR-15111 - Fixed impersonation embedded redirection

# Change Log

## [3.0.24](https://github.com/frontegg/frontegg-vue/compare/v3.0.23...v3.0.24) (2024-3-24)



## [3.0.23](https://github.com/frontegg/frontegg-vue/compare/v3.0.22...v3.0.23) (2024-3-20)

- FR-15233 - Fix autocomplete popper
- FR-13828 - Add option to specify prompt consent from loginDirectAction
- FR-15315 - Added sort for role selections in Admin Portal 



## [3.0.22](https://github.com/frontegg/frontegg-vue/compare/v3.0.21...v3.0.22) (2024-3-4)


# Change Log

## [3.0.21](https://github.com/frontegg/frontegg-vue/compare/v3.0.20...v3.0.21) (2024-3-3)

- FR-15270 - Added new roles page to the Admin Portal
- FR-15395 - Fixed tab tenant not cleared after logout

# Change Log

## [3.0.20](https://github.com/frontegg/frontegg-vue/compare/v3.0.19...v3.0.20) (2024-2-28)

- FR-15376 - fixed null group description exception
- FR-15305 - Fixed changed fields sent on edit group to support SCIM group update
- FR-15219 - Fixed missing row actions in users table when using MSP


# Change Log

## [3.0.19](https://github.com/frontegg/frontegg-vue/compare/v3.0.18...v3.0.19) (2024-2-8)

- FR-14855 - Add option to enable promptConsent from authOptions
- FR-14855 - Fix Microsoft prompt value for custom configuration
- FR-15100 - Fix Apple custom SSO scopes


# Change Log

## [3.0.18](https://github.com/frontegg/frontegg-vue/compare/v3.0.17...v3.0.18) (2024-2-1)

- FR-15087 - Added oidc support for linkedin
- FR-14997 - Fixed invite user dialog UI issues


# Change Log

## [3.0.17](https://github.com/frontegg/frontegg-vue/compare/v3.0.16...v3.0.17) (2024-1-28)

- FR-14910 - Fixed handling entitlements errors 
- FR-14740 - Send tenant alias for hosted custom login auth user


### VueJS Wrapper 3.0.17:
- FR-14999 - Fixed support for vue-router 4 in vue 3

# Change Log

## [3.0.16](https://github.com/frontegg/frontegg-vue/compare/v3.0.15...v3.0.16) (2024-1-25)

- FR-14197 - Added Canada to MFA sms list of countries
- FR-14859 - fix roles filtering for MSP


# Change Log

## [3.0.15](https://github.com/frontegg/frontegg-vue/compare/v3.0.14...v3.0.15) (2024-1-16)

- FR-14855 - Add support for social login consent, by default it's false.
- FR-14813 - Add support for open app page with basename
- FR-14813 - Fix texts in open app
- FR-14813 - Support mobile deep link redirect page
- FR-14228 - Added Step Up feature to allow a second layer of authentication for sensitive actions

### VueJS Wrapper 3.0.15:
- FR-14228 - Added Step Up feature to allow a second layer of authentication for sensitive actions

## [3.0.14](https://github.com/frontegg/frontegg-vue/compare/v3.0.13...v3.0.14) (2024-1-15)


### VueJS Wrapper 3.0.14:
- FR-14866 - Fixed Vue 3 entitlement type

## [3.0.13](https://github.com/frontegg/frontegg-vue/compare/v3.0.12...v3.0.13) (2024-1-3)


### VueJS Wrapper 3.0.13:
- FR-14757 - Add redirect uri to frontegg auth guard

## [3.0.12](https://github.com/frontegg/frontegg-vue/compare/v3.0.11...v3.0.12) (2023-12-31)

- FR-14578 - Fixed custom login without tenant alias
- FR-14638 - Missing exp on user interface
- FR-14560 - added temporary users feature


- FR-14644 - Fixed enroll authenticator app missing error message when code is wrong


- FR-14219 - Step up - Embedded flow

- FR-14324 - Fix direct login custom social login


# Change Log

## [3.0.11](https://github.com/frontegg/frontegg-vue/compare/v3.0.10...v3.0.11) (2023-12-17)

- FR-10692 - Remove the ability to select a full category on webhooks page
- FR-14287 - Fix grammar of 1 day expiry of api tokens
- FR-14308 - Fixed alignment issue with icon in custom social login button

# Change Log

## [3.0.10](https://github.com/frontegg/frontegg-vue/compare/v3.0.9...v3.0.10) (2023-11-29)

- FR-13527 - Added a11y support for admin portal pages: SSO, security, profile, personal tokens, users, groups, provisioning, audit logs, API tokens, webhooks, and account details.


## [3.0.9](https://github.com/frontegg/frontegg-vue/compare/v3.0.8...v3.0.9) (2023-11-20)

- FR-14201 - Fixed login with SMS resend code action


- FR-13913 - Let tenants&#x2F;users set expiry on client credentials API tokens
- FR-14099 - Fix load custom login routes only when necessary
- FR-13605 - Support adding phone number field to signup page and control his required state


# Change Log

## [3.0.8](https://github.com/frontegg/frontegg-vue/compare/v3.0.7...v3.0.8) (2023-11-6)

- FR-14102 - Fixed entitlements Frontegg user-id attribute usage 
- FR-13123 - Added support to provide scopes for social logins

# Change Log

## [3.0.7](https://github.com/frontegg/frontegg-vue/compare/v3.0.6...v3.0.7) (2023-11-1)

- FR-13327 - Update modern theme grey palette
- FR-13834 - Added Rule based entitlements
- FR-13508 - Mobile native module bridge
- FR-13772 - Fixed issue on edit user roles modal - at least 1 role is required
- FR-13808 - Support Login with SMS
- FR-13786 - Support tab per tenant

# Change Log

## [3.0.6](https://github.com/frontegg/frontegg-vue/compare/v3.0.5...v3.0.6) (2023-10-24)

- FR-13772 - Fixed issue on edit user roles modal - at least 1 role is required
- FR-13808 - Support Login with SMS
- FR-13786 - Support tab per tenant

# Change Log

## [3.0.5](https://github.com/frontegg/frontegg-vue/compare/v3.0.4...v3.0.5) (2023-10-11)

- FR-13798 - Added support for login with SMS
- FR-13364 - Improved validations text for sign-in form
  
# Change Log

## [3.0.4](https://github.com/frontegg/frontegg-vue/compare/v3.0.3...v3.0.4) (2023-10-4)

- FR-13364 - Improved validations text for sign in form
- FR-13737 - Changed breached password page to be shown just for block breached password policy
- FR-13665 - Enhance hasPermission with inEntitled in admin portal in case entitlements is enabled


## [3.0.3](https://github.com/frontegg/frontegg-vue/compare/v3.0.2...v3.0.3) (2023-10-2)

- FR-13455 - Fixed impersonation with custom login on embedded initial blank screen
- FR-13649 - Fixed testimonial quote layout for split signup mode


# Change Log

## [3.0.2](https://github.com/frontegg/frontegg-vue/compare/v3.0.1...v3.0.2) (2023-9-28)

Revamped the security page in the Admin Portal
#### Note: No migration is needed to upgrade between versions 2 to 3.

# Change Log

## [3.0.1](https://github.com/frontegg/frontegg-vue/compare/v2.0.45...v3.0.1) (2023-9-27)

- FR-13509 - Added GTM integration

## [2.0.45](https://github.com/frontegg/frontegg-vue/compare/v2.0.44...v2.0.45) (2023-9-5)

- Releasing the new Security Center Page, which will replace the current Security Page. Currently exposed on Early Access with limited availability by a feature flag.



## [2.0.44](https://github.com/frontegg/frontegg-vue/compare/v2.0.43...v2.0.44) (2023-8-28)

- FR-13142 - Support setRootAccountData action for all account feature 
- FR-12321 - Added max validations to session management fields 


- FR-12974 - Fixed the issue with permissions and roles granted from user groups on User context
- FR-12322 - Change redirect to SSO text
- FR-12979 - Fixed MFA options save button to be disabled if the user has no security write permission

# Change Log

## [2.0.43](https://github.com/frontegg/frontegg-vue/compare/v2.0.42...v2.0.43) (2023-8-14)

# v2.0.43
- FR-11857 - Added new support for hosted login to load user on load
- FR-12828 - Updated entitlements API response
- FR-12224 - Supported custom login for authenticated users without a tenant alias
- FR-12780 - Improved Entitlements Vanilla JS SDK

### VueJS Wrapper 2.0.43:
- FR-12986 - Added support of reporting Vue version header
- FR-12190 - Supported entitlements SDK
  
# Change Log

## [2.0.42](https://github.com/frontegg/frontegg-vue/compare/v2.0.41...v2.0.42) (2023-7-31)

# v2.0.42

- FR-12828 - Added entitlements feature
- FR-12224 - Added custom login support for authenticated users without a tenant alias
- FR-12688 - Changed the Admin box to be compatible with the updated type of `IUserProfile`
- FR-12114 - Removed inactive custom social login provider
- FR-12098 - Fixed admin portal user status updates when email verification is off
- FR-12098 - Fixed workspace title for the vivid theme

### VueJS Wrapper 2.0.42:
- FR-12190 - Added entitlements feature

## [2.0.41](https://github.com/frontegg/frontegg-vue/compare/v2.0.40...v2.0.41) (2023-7-13)

• FR-12550 - Align all auth methods to get the right login response type
• FR-12664 - Rename redux-saga file to prevent loop imports by webpack
• FR-12098 - Updated Admin portal user status to the correct one if email verification is off
• FR-12020 - Fixed blinking workspace title in admin portal vivid theme
• FR-12114 - Fixed custom social login provider shouldn't be shown if not active
• FR-12628 - Fixed custom login with hosted Oauth in URL
• FR-12575 - Changed remember my device value to be true by default
• FR-12581 - Added support for custom inline html and script
• FR-12343 - Added support for SSO per tenant
• FR-12488 - Backward compatible support for loadUsersV1
• FR-12164 - Added support for MSP bulk user invitation
• FR-12479 - Fixed MSP warning dialog issue
• FR-12408 - Redesigned Entitlements structure

### VueJS Wrapper 2.0.41:
- FR-12528 - remove entitlements

## [2.0.40](https://github.com/frontegg/frontegg-vue/compare/v2.0.39...v2.0.40) (2023-6-30)

- MSP update visibility, bugfix
- add security login flows

## [2.0.39](https://github.com/frontegg/frontegg-vue/compare/v2.0.38...v2.0.39) (2023-6-28)

- FR-12277 - Extended tenants state with the active tenant to support MSP sub-accounts
- FR-12405 - MSP bug fixes
- FR-12381 - Migrated users table to load users by users V2 API


## [2.0.38](https://github.com/frontegg/frontegg-vue/compare/v2.0.37...v2.0.38) (2023-6-22)

- Update load tenants to new version
- MSP bugfix, improvements
- Fix new sso guide dark theme
- Add support props and frontegg hooks in custom components


## [2.0.37](https://github.com/frontegg/frontegg-vue/compare/v2.0.36...v2.0.37) (2023-6-19)

- Added support to load cdn component with the new vite version
- Fix for new sso guide dark theme
- Fix for login per tenant embedded with sub domain logout route
- Create MSP all accounts main page

## [2.0.36](https://github.com/frontegg/frontegg-vue/compare/v2.0.35...v2.0.36) (2023-6-6)

- Improve login preview for login per tenant self service to rendered inside iframe
- Added required to fields in invite user modal
- Improve error handling for login 
- Added MSP - all accounts main page and state


## [2.0.35](https://github.com/frontegg/frontegg-vue/compare/v2.0.34...v2.0.35) (2023-5-28)

- Fixed hosted login with hash router
- Support login per tenant self service
- Added Cyprus phone area code 2 fa screen
- Added option to upload metadata file instead of metadata url


## [2.0.34](https://github.com/frontegg/frontegg-vue/compare/v2.0.33...v2.0.34) (2023-5-23)

- Fix the issue with unnecessary white borders on the dark mode theme
- Add metadataHeaders type to contextOptions
- Add source header to all admin portal and login box requests
- Add login per tenant self service
- SSO Guides enhancements
- [Snyk] Security upgrade babel-plugin-module-resolver from 4.1.0 to 5.0.0
- Remove admin provisioning feature flag
- Report version and framework as requests headers

## [2.0.33](https://github.com/frontegg/frontegg-vue/compare/v2.0.32...v2.0.33) (2023-5-12)

- FR-11442 - Removed admin portal provisioning feature flag
- FR-11723 - Fixed refresh token when computer clock is set to a future time
- FR-11735 - Added support for customizing login per tenant in the admin portal
- FR-11442 - Removed legacy SSO tab code
- FR-11718 - Fix users' table UI issues
- FR-11113 - Fixed Frontegg logo overlapping navigation
- FR-11442 - Extract the provisioning tab to a separated page in the admin portal
- FR-11617 - Fixed a11y enter key press issue
- FR-11352 - Added support for nested table
- [Snyk] Security upgrade @azure/storage-blob from 12.11.0 to 12.13.0


## [2.0.32](https://github.com/frontegg/frontegg-vue/compare/v2.0.31...v2.0.32) (2023-5-4)

- FR-11581 - fix a11y login-box onEnter event for links
- FR-11353 - add new tree graph component

## [2.0.31](https://github.com/frontegg/frontegg-vue/compare/v2.0.30...v2.0.31) (2023-4-28)

- FR-11564 - Social login button shouldn't inherit from secondary color


## [2.0.30](https://github.com/frontegg/frontegg-vue/compare/v2.0.29...v2.0.30) (2023-4-27)

- Fixed passkeys issue with reCaptcha
- Removed feature flag from passkeys button
- Enable loading Frontegg helper scripts by providing query params to Frontegg external source
- Security upgrade webpack from 5.74.0 to 5.76.0


## [2.0.29](https://github.com/frontegg/frontegg-vue/compare/v2.0.28...v2.0.29) (2023-4-27)

- Fixed input hover issue on suffix icon
- A11y improvements 


## [2.0.28](https://github.com/frontegg/frontegg-vue/compare/v2.0.27...v2.0.28) (2023-4-25)

- Fix Passkeys button style 
- Support login per tenant with search param


## [2.0.27](https://github.com/frontegg/frontegg-vue/compare/v2.0.26...v2.0.27) (2023-4-23)
- Lock reduxjs/toolkit version to be compatible in Vite types plugin
- Fixed password input placeholder text in the login box
- Fixed social login buttons order
- Fix Vite js-sha256 warning
- Fixed company name error in split mode sign up
- Fixed phone number dropdown theming
- Added aria labels to buttons

## [2.0.26](https://github.com/frontegg/frontegg-vue/compare/v2.0.25...v2.0.26) (2023-4-17)
- Added support to preserve query params between all auth routes
- Added support for generating a code challenge in non-secure domains [HostedLogin Mode]
- Fixed issue with updating SSO group name in the admin portal
- Added live SSO integration guide
- Added support to seperate first and last name in sign up form

### VueJS Wrapper 2.0.26:
- Added support to preserve query params between all auth routes

### VueJS Wrapper 2.0.26:
- FR-11351 - preserve-query-params-for-login-per-tenant

## [2.0.25](https://github.com/frontegg/frontegg-vue/compare/v2.0.24...v2.0.25) (2023-4-3)

- Added support for SCIM groups
- Updated texts across login box - grammar and terminology
- Added impersonation indicator to show impersonator that they're in an impersonation session
- Added passkeys feature

## [2.0.24](https://github.com/frontegg/frontegg-vue/compare/v2.0.23...v2.0.24) (2023-3-27)

- FR-11247 - fix version branch 6.82

- FR-11065 - add passkeys mock ff
- FR-11189 - mfa authenticator app change input type
- FR-10821 - fix table color
- FR-11204 - add unit testing with jest
- FR-11139 - fix groups
- FR-11039 - fix groups dummy
- FR-11039 - ff groups
- FR-10530 - fix ff store name
- FR-11067 - error handling on profile image upload
- FR-11039 - extend users table with groups column

- FR-10530 - fix ff
- FR-10654 - Fix OIDC loading screen
- FR-10530 - fix ff store name
- FR-10530 - fix ff store name
- FR-10530 - change ff behavior  
- FR-10976 - Remove idle session export from default items


## [2.0.23](https://github.com/frontegg/frontegg-vue/compare/v2.0.22...v2.0.23) (2023-3-16)

- Fixed use permission regex issue to accept a wild card
- User groups design fixes
- Fixed passkeys loading mode and login flow with MFA
- Update dependencies between passkeys and MFA on the privacy page
- Added support to reset Idle session timeout by post messages from the client iFrame
- Added an option to enforce redirect URLs to the same site only to avoid security issues
- Added support for customized social login providers


## [2.0.22](https://github.com/frontegg/frontegg-vue/compare/v2.0.21...v2.0.22) (2023-3-10)

- Fixed resend OTC with reCaptcha
- Added  support to let tenants create a manage user groups in the admin portal under a FF
- Added support to login with passkeys and manage passkeys in the admin portal under a FF
- Fixed invite users issue when the vendor is not forcing roles and permissions
- Support auth strategy and social logins for login per tenants
- Refactored feature flag mechanism to be based on rest-api package
- Fixed validation for postcode in admin portal forms
- Fixed SMS code input to have input type number
- Improved auth screens form UX 

## [2.0.21](https://github.com/frontegg/frontegg-vue/compare/v2.0.20...v2.0.21) (2023-2-21)

- Fixed Admin portal SSO provider's options to be correlated with the vendor choice
- Fixed background for table pivot column
- Fixed impersonation by removing unnecessary redirects and adding a refresh call
- Fixed style reorder bug when using @emotion/react and Frontegg Next.JS

## [2.0.20](https://github.com/frontegg/frontegg-vue/compare/v2.0.19...v2.0.20) (2023-2-8)

- Updated M2M tokens to reflect the vendor choice


## [2.0.19](https://github.com/frontegg/frontegg-vue/compare/v2.0.18...v2.0.19) (2023-2-7)

- Fixed go-to-sign-up message position in speedy login layout
- Added an input component to the library for adding members to a tenant
- Fix filtering SSO providers according to the vendor selection
- Added user groups card header component to the library
- Improved the admin portal and login box performance and bundle size


## [2.0.18](https://github.com/frontegg/frontegg-vue/compare/v2.0.17...v2.0.18) (2023-1-29)

- Fixed error message position in login with SMS screen
- Fixed missing client ID after creating API token

## [2.0.17](https://github.com/frontegg/frontegg-vue/compare/v2.0.16...v2.0.17) (2023-1-25)

- Added email type to all email inputs in the login box and admin portal
- Fixed mobile width of the login box in modern and classic theme
- Fixed the scrolling issue in the privacy page in the admin portal
- Updated SCIM UI
- Added API to customize forget password button in the login with password page
- Improve split mode values layout
- Added support to access API tokens
- Updated Accept Invitation text, icon, and debounce
- Fixed OTC login for mobile
- Added support to sync vendor security policies
- Added impersonation indication for audit logs
- Added support for Impersonation


## [2.0.16](https://github.com/frontegg/frontegg-vue/compare/v2.0.15...v2.0.16) (2023-1-16)

- Fixed sign up position in dark theme
- Added margin to login error

## [2.0.15](https://github.com/frontegg/frontegg-vue/compare/v2.0.14...v2.0.15) (2023-1-12)

- Fixed login with apple redirect URL
- Added impersonation indication in login session table
- Added support for session expired logout on Hosted Login
- Added support for login with Linkedin
- Added support for Google one tap
- Improve insert OTC screen UI
- Improve UX of authentication forms
- Fix apple logo color and match to font color

## [2.0.14](https://github.com/frontegg/frontegg-vue/compare/v2.0.13...v2.0.14) (2022-12-22)

- Few bug fixes


## [2.0.13](https://github.com/frontegg/frontegg-vue/compare/v2.0.12...v2.0.13) (2022-12-20)

- Added support for Composition API
- Enabled scim without roles
- Fixed menu component for dark theme
- Added api navigation icon
- Added tests for mfa
- Added apple social login types
- Added support for Hiding Invoices
- Expose contextHolder


## [2.0.12](https://github.com/frontegg/frontegg-vue/compare/v2.0.11...v2.0.12) (2022-12-8)

- Fixed ignoring `urlPrefix` issue
- Added the ability to Invite a user by bulk API in the admin portal
- Fixed OTC digits are not visible on mobile devices
- Added MFA devices management section in the admin portal under FF
- Fixed the ability to copy invite link for dynamic base URL as well
- Added new abilities to MFA flows under FF
- Added support for providing an external CDN to load fonts in Frontegg components


## [2.0.11](https://github.com/frontegg/frontegg-vue/compare/v2.0.10...v2.0.11) (2022-11-28)

- Update hide fields API according to new security tabs naming
- Changed max length for secret fields to 100 characters
- Added support for customizing invite user dialog fields

## [2.0.10](https://github.com/frontegg/frontegg-vue/compare/v2.0.9...v2.0.10) (2022-11-23)

- Added support for admin portal pre-defined theme options (dark, vivid, modern, and classic themes)
- Added support for customizing admin portal navigation hover color
- Fixed typo of Andorra country in countries dropdown
- Fixed select popup alignment issue
- Changed no local authentication feature to also hide the sign-up form when there is no local authentication option (use only social logins and SSO for signing up)
- Added mock for feature flags API for admin portal preview mode
- Fixed resend invitation and activate your account API calls
- Fixed creating custom webhook on the Admin Portal is sent with the event ID and not with the event Key
- Added support for customizing fields and tabs in the admin portal
### VueJS Wrapper 2.0.10:
- Updated README.md with the current integration guide

## [2.0.9](https://github.com/frontegg/frontegg-vue/compare/v2.0.8...v2.0.9) (2022-11-11)

### VueJS Wrapper 2.0.9:
- Added authorized content guard support

## [2.0.8](https://github.com/frontegg/frontegg-vue/compare/v2.0.7...v2.0.8) (2022-10-26)

### VueJS Wrapper 2.0.8:
- FR-9186 - Generate changelog based on AdminPortal and LoginBox changes

## [0.2.10](https://github.com/frontegg/frontegg-vue/compare/v0.2.9...v0.2.10) (2021-08-09)


### Bug Fixes

* Update pre-release workflow ([1f91996](https://github.com/frontegg/frontegg-vue/commit/1f91996ad320614f3e61bfc3187724e6de133a26))
* **build:** Refactor Pipeline to support new publish flow ([330e0d3](https://github.com/frontegg/frontegg-vue/commit/330e0d3a5d643eb4f032c838c90faf98e4ee8fbc))
