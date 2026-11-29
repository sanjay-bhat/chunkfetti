<!-- The title becomes the commit subject and decides the release: start it with feat:, fix:, perf:, docs: or chore:. -->

## What this changes

<!-- What it does and why, in a few sentences. Link the issue it closes: "Closes #123". -->

## How it was tested

<!-- Commands you ran, worlds you tried it on, screenshots of the viewer. -->

## Checklist

- [ ] The title starts with `feat:`, `fix:`, `perf:`, `docs:` or `chore:` (add `!` for a breaking change)
- [ ] No game or mod files: no jars, textures, models, sounds, worlds or region files, not even for tests
- [ ] `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test` pass
- [ ] `npm run build` passes in `viewer/` (if the viewer changed)
- [ ] The README or CONTRIBUTING is updated (if behaviour or usage changed)
