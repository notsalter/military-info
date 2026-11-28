## What changed

<!-- One or two sentences. Link the issue if there is one. -->

## Verification

- [ ] `npm run verify` passes locally on this branch
- [ ] New or changed behaviour has a test that failed before the change
- [ ] `npm audit --audit-level=moderate` result is recorded below
- [ ] No secrets, keys, private evidence or generated artifacts are included

Commands and results:

```
npm run verify
npm audit --audit-level=moderate
```

## Risk and limits

<!-- What could break, what was not tested, and whether this needs a deployment check. -->

## Deployment

- [ ] Not applicable (docs or tests only)
- [ ] Needs a deployed check of the feed function, the share pages or raw metadata after merge
