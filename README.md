# ddos — DoS / DDoS mitigation

> Part of the [Argus](https://github.com/Argus-Lib) security family.

Application-layer defenses: slowloris timeouts, request-size/flood limits, SYN-cookie guidance. Defends against volumetric and slow attacks.

Status: **scaffold** — directory convention + threat model in place; Nodes
reference and language ports to be filled in following [CONTRIBUTING.md](https://github.com/Argus-Lib/.github/blob/main/CONTRIBUTING.md).

## Layout (per-language, shared spec)

```
ddos/
├── spec/vectors/   # language-neutral tests
├── node/           # reference impl to build here
├── python/ go/ rust/ php/ ruby/ java/ cpp/ zig/   # ports to match spec/vectors
```

## Reference material

Composes with [rate-limit](https://github.com/Argus-Lib/rate-limit/) — rate-limit is the app-layer throttle; ddos adds timeout/size/concurrency guards.

## Threat model (to complete)

| Threat | Planned defense |
|---|---|
| … | … |

## License

Apache-2.0.

## Implementation status

🚧 **Scaffold.** Directory convention and threat model are in place. The Node
reference (`node/`) exposes a private package `@argus-lib/ddos` awaiting the first
implementation; language ports (`python/ go/ rust/ php/ ruby/ cpp/ java/ zig/`)
will mirror it once `spec/vectors` is defined. Contributions welcome — see
[CONTRIBUTING.md](https://github.com/Argus-Lib/.github/blob/main/CONTRIBUTING.md).
