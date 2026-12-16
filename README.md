# AI Digital Self System

**English** | [中文](./README.zh-CN.md)

A local-first filesystem framework for building, maintaining, and evolving a personal AI digital self.

## Try the public framework

Start with the [quick example](Quick_Start_Example.md) and [fictional profile](examples/fictional-user/). Read the [privacy boundary](00_System_Overview/Privacy_Boundary.md) before creating your own copy outside this public repository. For contributions, follow [AGENTS.md](AGENTS.md).

## What is this?

Most AI conversations are temporary. Context disappears. Memory is unstable. And deeper patterns of how a person thinks, judges, and creates are rarely preserved over time.

AI Digital Self System solves this by using the local filesystem as the authoritative source of truth.

It separates:

- System evolution
- Content creation
- Personal material
- Knowledge resources
- Periodic self-review

The result is a migratable, iterable, model-agnostic framework for long-term personal AI modeling.

## Who is this for?

This project is for:

- **Long-term creators** — writers, researchers, artists who want to preserve and evolve their thinking process
- **Knowledge workers** — anyone whose work depends on accumulated judgment and domain expertise
- **People who want a durable AI collaboration system** — not just chat, but a system that knows how you think
- **People who care about preserving their judgment, style, and thinking process over time**

This project is probably **not** for:

- Users looking for a one-shot prompt to copy-paste
- Users who do not want to maintain local files
- Users who want a fully automated memory system with zero manual input

## Architecture

```text
00_System_Overview      System overview and prompt collection
01_System_Kernel        Meta-cognition, meta-knowledge, core personality
02_Knowledge_Creation   External archive, skills, writing, notes
03_Material_Record      Monthly raw material records
04_Evolution            Monthly, quarterly, and annual review
```

## Quick start

1. Read `00_System_Overview/AI_Digital_Self_System.md`
2. Copy the structure to your local filesystem
3. Write your own system kernel files
4. Start recording material monthly
5. Run periodic evolution reviews (monthly / quarterly / annual)
6. Use the prompts in [Prompt Collection](00_System_Overview/Prompt_Collection.md) with your preferred AI model

## Public vs private boundary

This repository is a public framework and example — not the author's full private digital self.

**Do not put your real digital self directly into a public repository.**

Keep the following in your private system or private repository:

- Real monthly summaries
- Personal relationships
- Life logs
- Evidence indexes
- Unpublished works
- Sensitive personal materials
- API keys, tokens, account credentials

See `00_System_Overview/Privacy_Boundary.md` for details.

## License

MIT License — see [LICENSE](./LICENSE).

[Project log](LOG.md) · [Contributor instructions](AGENTS.md)
