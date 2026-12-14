# Releasing a new version

1. Make the change in `plugins/upshift-leadership-tools/`.
2. Bump the version to the same number in `.claude-plugin/marketplace.json` (both places) and `plugins/upshift-leadership-tools/.claude-plugin/plugin.json`.
3. Add an entry at the top of `CHANGELOG.md`. Name each change by what the user can now do.
4. Copy it into the whats-new skill: `cp CHANGELOG.md plugins/upshift-leadership-tools/skills/uphq-whats-new/references/changelog.md`
5. If a skill's version label changed, update its "type /uphq-whats-new" line.
6. Run `claude plugin validate .`, commit, push, and tag the release (`git tag v0.3.0 && git push --tags`).
