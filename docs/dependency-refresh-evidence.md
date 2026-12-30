# Dependency refresh evidence, 2026-12-30

Recorded output for the dependency refresh. It describes commit `24e9031c3432a0405d6be766a575f19ccf59a30f`, compared with main at `0c0b0db4398385e6e1d40ca8e14dfb9b01e5a076`. The commit that adds this file changes no other file. Output is trimmed where noted.

## Locked install

Fresh clone of the commit, with no `vendor` or `node_modules`. Hashes before:

```text
24e9031c3432a0405d6be766a575f19ccf59a30f
fc5eb20114235fc2afd4fb84559668546ed900cf451025a46f67f20a6f0c8652  composer.lock
994a1b1a43abf8607a2910106129f959b36f4e9353734d4dcbf3d1d01e5a94f8  bun.lock
```

`composer install --no-interaction` (package lines trimmed):

```text
Installing dependencies from lock file (including require-dev)
Verifying lock file contents can be installed on current platform.
Package operations: 172 installs, 0 updates, 0 removals
Generating optimized autoload files
exit=0
```

`bun install --frozen-lockfile`:

```text
bun install v1.3.14 (0d9b296a)

$ vp config

+ @tailwindcss/vite@4.3.5
+ @types/node@26.6.12
+ @types/react@19.3.4
+ @types/react-dom@19.3.0
+ laravel-vite-plugin@3.2.2
+ playwright@1.65.2
+ shadcn@4.24.1
+ tailwindcss@4.3.5
+ vite@8.4.5000
+ vite-plus@1.12.0
+ @base-ui/react@1.10.0
+ @inertiajs/react@3.12.0
+ @inertiajs/vite@3.12.0
+ @laravel/vite-plugin-wayfinder@0.1.15
+ @nckrtl/launch-ui@0.1.1
+ @vitejs/plugin-react@6.4.0
+ class-variance-authority@0.7.1
+ clsx@2.1.1
+ lucide-react@1.96.0
+ next-themes@0.4.6
+ react@19.3.1
+ react-dom@19.3.1
+ sonner@2.0.8
+ tailwind-merge@3.7.3
+ tw-animate-css@1.5.0
+ typescript@7.1.2

344 packages installed [853.00ms]
exit=0
```

Hashes and Git state after both installs. The hashes are the same, so neither lock changed:

```text
fc5eb20114235fc2afd4fb84559668546ed900cf451025a46f67f20a6f0c8652  composer.lock
994a1b1a43abf8607a2910106129f959b36f4e9353734d4dcbf3d1d01e5a94f8  bun.lock
git status --porcelain: []
git diff exit=0
```

## Age exceptions

Each exception covers a release that was younger than seven days on 2026-12-30. Remove it when the release is seven days old.

| Package                                            | Locked           | Published  | Advisory                                                                                                                                                                                                           |
| -------------------------------------------------- | ---------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| egulias/email-validator                            | 4.0.7            | 2026-12-28 | [GHSA-gqww-hx7q-rvqm](https://github.com/egulias/EmailValidator/security/advisories/GHSA-gqww-hx7q-rvqm), [GHSA-8fc8-4g95-gg3h](https://github.com/egulias/EmailValidator/security/advisories/GHSA-8fc8-4g95-gg3h) |
| league/commonmark                                  | 2.12.0           | 2026-12-28 | [GHSA-5gh6-chcf-gvwv](https://github.com/thephpleague/commonmark/security/advisories/GHSA-5gh6-chcf-gvwv)                                                                                                          |
| nesbot/carbon                                      | 3.17.0           | 2026-12-26 | [GHSA-5cvh-686p-h46c](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-5cvh-686p-h46c), [GHSA-3hfg-7jjg-93f8](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-3hfg-7jjg-93f8)             |
| nette/utils                                        | 4.1.7            | 2026-12-26 | [GHSA-hccp-p4jh-xqp3](https://github.com/nette/utils/security/advisories/GHSA-hccp-p4jh-xqp3)                                                                                                                      |
| minimatch                                          | 11.0.25          | 2026-12-25 | [GHSA-p9q2-3w37-w9wr](https://github.com/advisories/GHSA-p9q2-3w37-w9wr)                                                                                                                                           |
| @isaacs/nonrecursive-glob-match                    | 1.1.13           | 2026-12-25 | Required by minimatch 11.0.25                                                                                                                                                                                      |
| vite-plus                                          | 1.12.0           | 2026-12-24 | [GHSA-wjh6-3hx9-jchm](https://github.com/advisories/GHSA-wjh6-3hx9-jchm), first fixed in 1.12.0                                                                                                                    |
| @voidzero-dev/vite-plus-core and platform packages | 8.4.5000, 1.12.0 | 2026-12-24 | Pinned exactly by vite-plus 1.12.0                                                                                                                                                                                 |

## Deferred versions

| Version                                                                                                                                                | Reason                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| nckrtl/launch-laravel 0.4, PHP ^8.5, laravel/framework ^13.46                                                                                          | Belongs to pull request #15                                                           |
| symfony/clock 8.2.3                                                                                                                                    | Published 2026-12-30. Vet accepts it by its older commit date, so it was held by hand |
| playwright 1.66                                                                                                                                        | Closes its server on stdin EOF under Pest (#14). Not retested                         |
| laravel/framework 13.50.0, guzzlehttp/guzzle 8.9.1, guzzlehttp/psr7 3.8.0, league/commonmark 2.13.0, other symfony 8.2.3 releases, lucide-react 1.97.0 | Younger than seven days, no advisory requires them                                    |

## composer check

Exit 0. It runs Pint, Rector, PHPStan, `vp check`, Pest, the client and SSR builds, and the browser tests.

```text
{"tool":"pint","result":"passed"}
 [OK] Rector is done!
Note: Using configuration file phpstan.neon.

 [OK] No errors

pass: All 75 files are correctly formatted (9ms, 4 threads)
pass: Found no warnings, lint errors, or type errors in 54 files (123ms, 4 threads)

   PASS  Tests\Unit\ArchitectureTest
  ✓ application code does not depend on test or analysis tools           0.30s
  ✓ application code does not ship debugging calls                       0.01s
  ✓ controllers use the Controller suffix

   PASS  Tests\Unit\BrowserTestRunnerTest
  ✓ it forces inertia ssr to throw so browser tests cannot silently fall back to csr
  ✓ it fails closed with an actionable message when the ssr bundle is missing
  ✓ it starts the built ssr server and stops only the owned process      0.12s
  ✓ it cleans up an owned ssr process that exits before becoming health… 0.10s
  ✓ it stops an owned ssr process even when pest exits non-zero

   PASS  Tests\Unit\ExampleTest
  ✓ it asserts true is true

   PASS  Tests\Unit\PestRunnerTest
  ✓ it runs the full suite when there is no git repository               0.01s
  ✓ it runs the full suite after git init but before the first commit    0.01s
  ✓ it enables tia once a git baseline commit exists                     0.02s
  ✓ it does not auto-add tia when a filter or path is passed             0.02s
  ✓ it creates a git baseline even when global commit.gpgsign is requir… 0.01s

   PASS  Tests\Feature\AgentDocsTest
  ✓ it serves llms.txt as plain text                                     0.05s
  ✓ it points agents from llms.txt to the full setup guide
  ✓ it lists every local environment addendum in llms.txt
  ✓ it links the conventions document from llms.txt and the end of setu… 0.01s
  ✓ it serves the conventions separately from the setup guide
  ✓ it serves the setup guide as markdown
  ✓ it includes the non-interactive setup commands in the guide
  ✓ it tells agents to install the Playwright Chromium binary
  ✓ it makes the guide branch on the detected environment before writing .env
  ✓ it gives agents a parallel plan with an accurate critical path
  ✓ it warns that composer dev never exits
  ✓ it serves an addendum per supported environment with ('/herd.md', 'herd secure')
  ✓ it serves an addendum per supported environment with ('/orbit.md', 'orbit instance:register')
  ✓ it serves an addendum per supported environment with ('/solo.md', 'mcp__solo__start_all_commands')
  ✓ it tells agents to detect Solo from their tool list, not the shell
  ✓ it ships no solo.yml, leaving it to the setup flow
  ✓ it gives process ownership to Orbit whenever Orbit is present
  ✓ it tells both environments not to start a second PHP server with ('/herd.md')
  ✓ it tells both environments not to start a second PHP server with ('/orbit.md')
  ✓ it does not send agents to the non-existent orbit link command
  ✓ it advertises the setup guide to agents from the homepage head       0.01s

   PASS  Tests\Feature\AppServiceProviderTest
  ✓ it configures the testing hot file path when booting in the testing… 0.01s

   PASS  Tests\Feature\AppearanceDefaultTest
  ✓ appearance defaults → it renders new visitors in system mode by default
  ✓ appearance defaults → it preserves system appearance cookie setting
  ✓ appearance defaults → it honors explicit dark or light appearance cookies
  ✓ appearance defaults → it initializes the client preference as system

   PASS  Tests\Feature\ComposerConfigurationTest
  ✓ it does not ship a root package version that would stale path create-project locks
  ✓ it runs Pest through the git-aware runner
  ✓ it ships a committed git hook that installs itself
  ✓ it forwards composer test arguments to pest instead of artisan       0.46s
  ✓ it does not reintroduce git config hooks, which cannot ship configured
  ✓ it keeps the composer manifest installable from a public registry

   PASS  Tests\Feature\ContentSecurityPolicyTest
  ✓ it allows the local Vite dev server and Agentation sync server       0.01s
  ✓ it emits no IPv6 literals, which browsers reject as invalid CSP sources
  ✓ it stays out of the way in production
  ✓ it does not emit a hostless origin when APP_URL cannot be parsed

   PASS  Tests\Feature\DesignTokensTest
  ✓ glow token explicitly consumes the accent-glow color variable
  ✓ reduced motion styles disable animations and transitions
  ✓ noscrollbar utility disables scrollbars across browser engines

   PASS  Tests\Feature\ExampleTest
  ✓ it returns a successful response

   PASS  Tests\Feature\HomepageTest
  ✓ it renders the homepage with the Home inertia component              0.01s

   PASS  Tests\Feature\SonnerToasterTest
  ✓ it provides the shadcn sonner toaster component
  ✓ it does not install a default app layout for the toaster

   PASS  Tests\Feature\WorkspaceIsolationTest
  ✓ it runs tests on in-memory SQLite and array drivers without service credentials
  ✓ it never loads a cached configuration file

  Tests:    59 passed (234 assertions)
  Duration: 1.33s

$ vp build && vp build --ssr
[plugin @laravel/vite-plugin-wayfinder] Types generated for actions, routes, form variants
transforming...
✓ 3144 modules transformed.
rendering chunks...
computing gzip size...
public/build/manifest.json                                               1.28 kB │ gzip:   0.34 kB
public/build/assets/instrument-sans-variable-latin-ext-B5bTHO_g.woff2   11.14 kB
public/build/assets/instrument-sans-variable-latin-BbzFLZTg.woff2       30.09 kB
public/build/assets/jetbrains-mono-variable-BeqGHA24.woff2             113.67 kB
public/build/assets/app-Drclmlcl.css                                    88.00 kB │ gzip:  15.67 kB
public/build/assets/Home-CrXJHYA3.js                                   275.81 kB │ gzip:  88.33 kB
public/build/assets/app-C1EfxJUs.js                                    360.21 kB │ gzip: 112.29 kB

✓ built in 449ms
Inertia SSR entry: resources/js/app.tsx
[plugin @laravel/vite-plugin-wayfinder] Types generated for actions, routes, form variants
transforming...
✓ 27 modules transformed.
rendering chunks...
computing gzip size...
bootstrap/ssr/ssr-manifest.json          2.80 kB │ gzip:  0.39 kB
bootstrap/ssr/app.js                     3.46 kB │ gzip:  1.25 kB │ map:   6.02 kB
bootstrap/ssr/assets/Home-QTfG6tve.js  154.09 kB │ gzip: 36.45 kB │ map: 308.21 kB

✓ built in 236ms

   PASS  Tests\Browser\AppearanceTest
  ✓ it renders light, dark, and system modes without javascript errors   0.97s
  ✓ it hydrates and renders without javascript errors when the OS prefe… 0.20s
  ✓ it hydrates and renders without javascript errors on mobile in dark… 0.18s
  ✓ it allows interaction across stack layers and cta prompt without ja… 0.33s
  ✓ it supports keyboard arrow navigation on stack tabs and space activ… 0.22s
  ✓ it exposes valid desktop ARIA tablist, tab, and tabpanel relationsh… 0.20s
  ✓ it removes orphan tabpanels and dangling aria references on mobile   0.18s

   PASS  Tests\Browser\HomepageTest
  ✓ it renders the launch marketing homepage without javascript errors   0.25s

  Tests:    8 passed (52 assertions)
  Duration: 2.76s

exit=0
```

## composer audit:dependencies

Exit 1. Composer finds no vulnerability but fails because `laravel/vet` is abandoned and has no replacement. The script then stops before `bun audit`. Main also exits 1.

```text
No security vulnerability advisories found.
Found 1 abandoned package:
+-------------------+----------------------------------------------------------------------------------+
| Abandoned Package | Suggested Replacement                                                            |
+-------------------+----------------------------------------------------------------------------------+
| laravel/vet       | none                                                                             |
+-------------------+----------------------------------------------------------------------------------+
Script @composer audit --locked --no-interaction handling the audit:php event returned with error code 1
Script @audit:php was called via audit:dependencies
exit=1
```

`bun audit`, run separately:

```text
[0.03ms] ".env"
bun audit v1.3.14 (0d9b296a)
No vulnerabilities found
exit=0
```

Main for comparison: Composer reports 6 advisories in 4 packages and the same abandoned package. Bun reports 14 vulnerabilities (1 critical, 7 high, 5 moderate, 1 low).

## Documentation responses

Main is on port 8101 and the commit on port 8102. The number is the body size in bytes. Then follow the first lines of both bodies, and the guide link in `/llms.txt`.

```text
## 8101 /llms.txt
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
2074
## 8102 /llms.txt
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
2074
## 8101 /create.md
HTTP/1.1 200 OK
Content-Type: text/markdown; charset=utf-8
11422
## 8102 /create.md
HTTP/1.1 200 OK
Content-Type: text/markdown; charset=utf-8
11422
# Launch

> A Laravel 13 + React 19 + Inertia v3 starter kit with SSR, Tailwind CSS v4, shadcn (base-nova/Base UI), attribute-based routing, and a typed frontend route layer. Built to be set up and extended by AI coding agents.

If you were pointed at this site to scaffold a new project, read the setup guide below. It is self-contained: follow it top to bottom and you will have a running application.

## Setup

- [Create a new project](https://launch.nckrtl.com/create.md): Complete, non-interactive instructions to create, configure, and run a new Launch project. Start here.

## Building on it

- [Conventions](https://launch.nckrtl.com/conventions.md): The rules a Launch project expects — attribute routing, typed frontend URLs, Base UI over Radix, design tokens, SSR constraints, commands, and the quality gates a feature must clear. Read after setup, before writing code.

----
# Create a new project with the Launch starter kit

You are most likely an AI coding agent that was told to start a new project based on
`launch.nckrtl.com`. This document contains everything you need. Follow it top to bottom.

Do not run `composer setup` — that script is interactive and expects a human at a TTY.
The steps below are the equivalent non-interactive path.

----
9:- [Create a new project](https://launch.nckrtl.com/create.md): Complete, non-interactive instructions to create, configure, and run a new Launch project. Start here.
llms.txt identical to main
create.md identical to main
```

## Browser

Headless Chromium 159 with Playwright 1.65.2. Desktop is 1440x900. Phone is 390x844 at 2x with touch. Both commits ran side by side as production builds with SSR, and SSR errors were set to throw. "branch" is the commit under test.

| Observation                             | desktop main                                                       | desktop branch                                                     | phone main                                                         | phone branch                                                       |
| --------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Select Light                            | dark class false, stored light, cookie light, rgb(250, 250, 250)   | dark class false, stored light, cookie light, rgb(250, 250, 250)   | dark class false, stored light, cookie light, rgb(250, 250, 250)   | dark class false, stored light, cookie light, rgb(250, 250, 250)   |
| Select Dark                             | dark class true, stored dark, cookie dark, rgb(10, 10, 10)         | dark class true, stored dark, cookie dark, rgb(10, 10, 10)         | dark class true, stored dark, cookie dark, rgb(10, 10, 10)         | dark class true, stored dark, cookie dark, rgb(10, 10, 10)         |
| Select System (OS light)                | dark class false, stored system, cookie system, rgb(250, 250, 250) | dark class false, stored system, cookie system, rgb(250, 250, 250) | dark class false, stored system, cookie system, rgb(250, 250, 250) | dark class false, stored system, cookie system, rgb(250, 250, 250) |
| OS switches to dark in System           | page turns dark                                                    | page turns dark                                                    | page turns dark                                                    | page turns dark                                                    |
| Dark first load, OS dark                | server HTML has hero: true; dark: true; menu opens with 3 items    | server HTML has hero: true; dark: true; menu opens with 3 items    | server HTML has hero: true; dark: true; menu opens with 3 items    | server HTML has hero: true; dark: true; menu opens with 3 items    |
| Dark first load, dark cookie            | server HTML has hero: true; dark: true; menu opens with 3 items    | server HTML has hero: true; dark: true; menu opens with 3 items    | server HTML has hero: true; dark: true; menu opens with 3 items    | server HTML has hero: true; dark: true; menu opens with 3 items    |
| Phone navigation menu                   | n/a                                                                | n/a                                                                | opens                                                              | opens                                                              |
| Page height; visible text length        | 4865px; 7173                                                       | 4865px; 7173                                                       | 6691px; 7158                                                       | 6691px; 7158                                                       |
| Horizontal overflow on /                | 0px                                                                | 0px                                                                | 0px                                                                | 0px                                                                |
| Text or controls past the viewport edge | 0                                                                  | 0                                                                  | 3                                                                  | 3                                                                  |
| Broken images                           | 0                                                                  | 0                                                                  | 0                                                                  | 0                                                                  |
| Open /create.md                         | 200, 11360 characters visible, overflow 0px                        | 200, 11360 characters visible, overflow 0px                        | 200, 11360 characters visible, overflow 0px                        | 200, 11360 characters visible, overflow 0px                        |
| Responses seen                          | 65                                                                 | 65                                                                 | 65                                                                 | 65                                                                 |
| Failed requests, 4xx/5xx, page errors   | 0                                                                  | 0                                                                  | 0                                                                  | 0                                                                  |
| Console and hydration messages          | 0                                                                  | 0                                                                  | 0                                                                  | 0                                                                  |

The three elements past the phone edge are the demo labels "Get started", "Docs" and "Ghost". They are the same on main.

### Screenshot comparison

With the page clock frozen, full-page screenshots are compared pixel by pixel. "control" is a second run of main. `text` compares visible text, `clipped` the elements past the edge, `menu` the theme menu items, and `errs` the console messages, page errors and failed requests. `boxes` compares element positions and also differs between two runs of main, because the page animates.

```text
desktop light main vs control size 1440x4865/1440x4865 exact-diff-px=0  text true boxes false clipped true 0 menu 3 3 dark  errs 0 0
desktop light main vs branch size 1440x4865/1440x4865 exact-diff-px=0  text true boxes false clipped true 0 menu 3 3 dark  errs 0 0
desktop dark main vs control size 1440x4865/1440x4865 exact-diff-px=0  text true boxes false clipped true 0 menu 3 3 dark dark errs 0 0
desktop dark main vs branch size 1440x4865/1440x4865 exact-diff-px=0  text true boxes false clipped true 0 menu 3 3 dark dark errs 0 0
phone light main vs control size 780x13382/780x13382 exact-diff-px=278772 x34-745 y11267-12227 text true boxes false clipped true 3 menu 3 3 dark  errs 0 0
phone light main vs branch size 780x13382/780x13382 exact-diff-px=325903 x34-745 y11267-12227 text true boxes false clipped true 3 menu 3 3 dark  errs 0 0
phone dark main vs control size 780x13382/780x13382 exact-diff-px=0  text true boxes false clipped true 3 menu 3 3 dark dark errs 0 0
phone dark main vs branch size 780x13382/780x13382 exact-diff-px=0  text true boxes false clipped true 3 menu 3 3 dark dark errs 0 0
```

The phone difference is the auto-rotating stack carousel stopped on another layer. It also occurs between two runs of main. With each layer selected by hand, the number of differing pixels is:

```text
light main vs control Laravel:0 Inertia:0 React:0 Tailwind:0 Vite:0 Base UI:0 shadcn:0
light main vs branch Laravel:0 Inertia:0 React:0 Tailwind:0 Vite:0 Base UI:0 shadcn:0
dark main vs control Laravel:0 Inertia:0 React:0 Tailwind:0 Vite:0 Base UI:0 shadcn:0
dark main vs branch Laravel:0 Inertia:0 React:0 Tailwind:0 Vite:0 Base UI:0 shadcn:0
```

Without a frozen clock, screenshots after each theme change, on dark first load, of `/create.md` and of the open phone menu gave the following. Nonzero rows fall on animated sections:

```text
== desktop: text same=true boxes same=false (1862/1862) create.md same=true
  home-light: 1440x4865 vs 1440x4865 diffpx=0
  home-dark: 1440x4865 vs 1440x4865 diffpx=7816 rows 780,895
  home-system: 1440x4865 vs 1440x4865 diffpx=0
  home-darkfirst: 1440x4865 vs 1440x4865 diffpx=0
  create: 1440x4271 vs 1440x4271 diffpx=0
== phone: text same=true boxes same=false (1693/1693) create.md same=true
  home-light: 780x13382 vs 780x13382 diffpx=0
  home-dark: 780x13382 vs 780x13382 diffpx=0
  home-system: 780x13382 vs 780x13382 diffpx=24349 rows 4574,4889
  home-darkfirst: 780x13382 vs 780x13382 diffpx=48342 rows 7828,12227
  create: 1960x8542 vs 1960x8542 diffpx=0
  menu: 780x1688 vs 780x1688 diffpx=0
```

### Limits

Chromium only. The servers used plain HTTP and `APP_ENV=staging`, so the production CSP and HTTPS asset URLs were not exercised.
