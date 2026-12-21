# Contributing to ARA 2999 · 29xx Family Catalog

Thank you for improving the hub that maps all 99 agents of the 29xx family (ara2900–ara2998). Changes here affect discovery for every agent, so accuracy matters more than novelty.

## Principles
- **Catalog integrity:** keep exactly 99 agents, numbers contiguous from ara2900 to ara2998, each card linking to its own agent. The unfiltered counter must read 99 of 99.
- **Local-first:** search, group filters and favourites run on the device. No accounts, trackers, analytics or external requests for personal data.
- **i18n parity:** every label, group name and guide section exists in EN, PT-BR and ES with equivalent meaning. Update all three READMEs and `docs/guide.md` together; agent numbers stay stable across languages.
- **Accessibility:** keyboard navigation, visible focus, sufficient contrast, large touch targets, and no meaning conveyed by colour alone.
- **Privacy:** never commit real household details, addresses or notes in examples; use fictional people.

## Making a change
1. Fork and create a focused branch.
2. Edit the catalog, docs or examples, preserving count, links and i18n parity.
3. Run the checks:

   ```sh
   node tests/run.mjs
   ```

4. Open the hub locally: verify 99 of 99 unfiltered, search by word and by number, apply and clear each group filter, star and unstar a favourite, and switch EN/PT/ES.
5. Open a pull request stating what changed in the catalog, which languages were touched and the test output.

## Review checklist
- [ ] Still 99 agents, ara2900–ara2998, no duplicates or gaps
- [ ] EN/PT/ES parity maintained
- [ ] `node tests/run.mjs` passes
- [ ] No trackers or personal data
- [ ] Keyboard-only navigation checked
