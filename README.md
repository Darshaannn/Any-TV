# Any-TV

Multi-platform native TV client repository, forked from `cloudstream-webos-native`.

## Platforms

| Directory | Platform | Status |
| --- | --- | --- |
| [`webos/`](webos/) | LG webOS (C++ / SDL2 / OpenGL ES / ART plugin runtime) | **Implemented** (v1.3.3, preserved from upstream) — see [webos/README.md](webos/README.md) |
| [`android/`](android/) | Android TV (initially targeting Mi TV L32M5-AL, 1 GB RAM) | Planned — not started |
| [`tvos/`](tvos/) | Apple tvOS | Planned — later phase |

Each platform lives in its own directory with an independent build system.

## Development

- Repository-wide agent rules live in [AGENTS.md](AGENTS.md) (Ponytail principles).
- CI workflows live in `.github/workflows/`.
- Original LG webOS build instructions, licensing notices, and docs are in [webos/README.md](webos/README.md).
