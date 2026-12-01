# Shedquarters: file structure

Every tracked file in the private source repository, 209 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized.

```
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── (tabs)/
│   │   ├── (ranks)/
│   │   │   ├── loading.tsx
│   │   │   └── page.tsx
│   │   ├── games/
│   │   │   ├── loading.tsx
│   │   │   └── page.tsx
│   │   ├── h2h/
│   │   │   ├── loading.tsx
│   │   │   └── page.tsx
│   │   ├── players/
│   │   │   └── [id]/  (1 files)
│   │   ├── roster/
│   │   │   ├── layout.tsx
│   │   │   ├── loading.tsx
│   │   │   └── page.tsx
│   │   ├── table/
│   │   │   ├── layout.tsx
│   │   │   ├── loading.tsx
│   │   │   └── page.tsx
│   │   └── layout.tsx
│   ├── api/
│   │   ├── cron/
│   │   │   └── backup/  (1 files)
│   │   └── games/
│   │       └── route.ts
│   ├── gate/
│   │   ├── actions.ts
│   │   └── page.tsx
│   ├── join/
│   │   └── [token]/
│   │       └── route.ts
│   ├── who/
│   │   └── page.tsx
│   ├── apple-icon.png
│   ├── error.tsx
│   ├── global-error.tsx
│   ├── globals.css
│   ├── icon.svg
│   ├── layout.tsx
│   └── manifest.ts
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── LiveDot.tsx
│   │   ├── PageSkeleton.tsx
│   │   ├── Pill.tsx
│   │   ├── PlayerBadges.tsx
│   │   ├── RailSpecular.tsx
│   │   ├── RankRow.tsx
│   │   ├── SectionRule.tsx
│   │   ├── Sheet.tsx
│   │   ├── ShieldsReveal.tsx
│   │   ├── Sidebar.tsx
│   │   ├── SportCard.tsx
│   │   └── … and 8 more files
│   ├── GateForm.tsx
│   ├── InstallHint.tsx
│   ├── LineupEditor.tsx
│   ├── PlayerEditor.tsx
│   ├── Providers.tsx
│   ├── RefreshIfStale.tsx
│   ├── RosterList.tsx
│   ├── ServiceWorker.tsx
│   ├── SessionSetup.tsx
│   ├── SportContext.tsx
│   ├── StaleCheck.tsx
│   ├── SwipeTabs.tsx
│   └── … and 3 more files
├── docs/
│   ├── media/
│   │   ├── demo.gif
│   │   ├── demo.mp4
│   │   ├── desktop.png
│   │   ├── game-log.png
│   │   ├── player.png
│   │   ├── rankings.png
│   │   └── table.png
│   ├── ACCESS.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── FOLLOWUPS.md
│   ├── OFFLINE.md
│   ├── OPERATIONS.md
│   └── RATINGS.md
├── lib/
│   ├── client/
│   │   ├── persist.ts
│   │   └── queue.ts
│   ├── domain/
│   │   ├── badges.ts
│   │   ├── easter-egg.ts
│   │   ├── game-log.ts
│   │   ├── gate-limit.ts
│   │   ├── invite.ts
│   │   ├── lineup.ts
│   │   ├── movement.ts
│   │   ├── player-summary.ts
│   │   ├── ratings.ts
│   │   ├── score.ts
│   │   ├── shame.ts
│   │   ├── sport.ts
│   │   └── … and 3 more files
│   ├── ui/
│   │   ├── badges.ts
│   │   ├── focus.ts
│   │   ├── format.ts
│   │   ├── h2h.ts
│   │   ├── lineup-labels.ts
│   │   ├── media.ts
│   │   ├── nav.ts
│   │   ├── pin.ts
│   │   └── swipe.ts
│   ├── actions.ts
│   ├── auth-token.ts
│   ├── auth.ts
│   ├── backup-store.ts
│   ├── backup.ts
│   ├── db-guard.ts
│   ├── db.ts
│   ├── gate.ts
│   ├── identity.ts
│   ├── probe-paths.ts
│   ├── queries.ts
│   ├── ratings-cache.ts
│   └── … and 5 more files
├── public/
│   ├── icons/
│   │   ├── icon-192.png
│   │   ├── icon-512.png
│   │   └── maskable-512.png
│   ├── _headers
│   ├── offline.html
│   └── sw.js
├── scripts/
│   ├── deploy.sh
│   ├── make-icons.tsx
│   ├── migrate.ts
│   ├── smoke-prod.ts
│   └── smoke-session.ts
├── tests/
│   ├── helpers/
│   │   ├── match-media.ts
│   │   └── no-open-nights.ts
│   ├── actions-gate.test.ts
│   ├── auth-token.test.ts
│   ├── backup-auth.test.ts
│   ├── backup-dump.test.ts
│   ├── badges.test.ts
│   ├── current-player-id.test.ts
│   ├── db-guard.test.ts
│   ├── db-route.test.ts
│   ├── design-tokens.test.ts
│   ├── easter-egg.test.ts
│   ├── game-log.test.ts
│   ├── games-route.test.ts
│   └── … and 48 more files
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── cloudflare-env.d.ts
├── custom-worker.ts
├── eslint.config.mjs
├── next.config.ts
├── open-next.config.ts
├── package-lock.json
├── package.json
├── postcss.config.mjs
└── … and 4 more files
```
