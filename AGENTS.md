# Artery development

1. Check git status and worktrees, read SECURITY.md and the relevant BEP in docs/UPSTREAM.md. Confirm the intended behavior and resource ceilings before editing.
2. Use Blood 0.0.22 and its matching store. Read the pinned Blood skill and use `blood guide` and `blood show` for APIs. Run `blood pkg fetch` on a fresh checkout. Change dependencies through Blood and inspect package.lock and all capability grants.
3. Keep all application and test sources in Blood. Put protocol, session and storage logic in packages/artery. Keep rendering in apps/desktop and argument handling in apps/cli or apps/daemon. Pass host services through typed needs rows. Close linear handles on every exit. Use explicit visibility and checked length arithmetic.
4. Add sibling *_tests.blood cases for success and hostile input. Use synthetic local files and ephemeral loopback sockets. Run `blood test --timeout 20` and inspect refusals and skipped tests. For parser changes run `blood test -k "binary strings retain" --engine vm --fuzz 256`.
5. Run `blood check`, `blood lint` and the affected README builds. Verify changed transfer paths between independent processes, compare bytes and record the platform and peer version. Keep unverified features explicit in FEATURE-PARITY.md. Record any new interoperability boundary in docs/adr before implementation.
