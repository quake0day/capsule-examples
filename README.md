# capsule-examples

Reference capsules for the [capsule](https://github.com/quake0day/capsule) project — small, focused capsule.yaml files designed to be readable, composable, and verifiable in isolation.

## What's here

### `wolfctf/` — synthetic CTF education platform

A three-capsule composition demonstrating how an education platform's auth, lab runtime, and reporting layers fit together. Synthetic: there is no source code, only the capsule.yaml contracts.

| Capsule | Type | Purpose |
|---|---|---|
| [`auth-core`](wolfctf/auth-core/capsule.yaml) | subsystem | Student session tokens, introspection endpoint |
| [`lab-runtime-docker`](wolfctf/lab-runtime/capsule.yaml) | subsystem | Per-student container lifecycle and browser terminal proxy |
| [`ai-report`](wolfctf/ai-report/capsule.yaml) | subsystem | Subscribes to lab events, generates instructor reports |

`ai-report` depends on the other two; `lab-runtime-docker` depends on `auth-core`. The composer resolves the diamond and `capsule bundle --for claude` renders the whole picture as a single CLAUDE.md.

## Using these via the capsule registry

```bash
# (with $CAPSULE_REGISTRY pointing at a running capsule-registry server)
capsule man    capsule://capsule-examples/auth-core@0.3.0
capsule status capsule://capsule-examples/lab-runtime-docker@0.2.1
capsule pull   capsule://capsule-examples/ai-report@0.1.2
```

Or directly with local paths:

```bash
git clone https://github.com/quake0day/capsule-examples
capsule validate capsule-examples/wolfctf
capsule compose  capsule-examples/wolfctf
capsule graph    capsule-examples/wolfctf
capsule bundle   capsule-examples/wolfctf --for claude -o CLAUDE.md
```

## License

Apache-2.0.
