# suckless-engineer

a collection of agent skills for simple, maintainable software engineering

## skills

- [suckless-engineer](./suckless-engineer) — architecture, implementation and dependency discipline
- [ruthless-reviewer](./ruthless-reviewer) — correctness, security and adversarial code review
- [indie-shipper](./indie-shipper) — testing, packaging and release engineering

## workflow

```mermaid
flowchart LR
    A["build<br/>suckless-engineer"] --> B["verify<br/>ruthless-reviewer"]
    B --> C["ship<br/>indie-shipper"]
```

engineering discipline, not just code generation

## philosophy

correctness first, simplicity second

prefer fewer dependencies, explicit control flow, portable software and small, reviewable changes

## usage

install the desired skill in your agent's skills directory or import it as a skill package if supported

each skill can be used independently

## license

MIT
