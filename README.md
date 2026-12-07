<div align="center">

# C and C++ Learning Repository

**Progressive lessons, exercises, reusable algorithms, projects, and
benchmark methodology — built in phases, documented honestly.**

[![CI](https://github.com/GustavoArsenio/C-CPP/actions/workflows/ci.yml/badge.svg)](https://github.com/GustavoArsenio/C-CPP/actions/workflows/ci.yml)
![C17](https://img.shields.io/badge/C-C17-263B62?logo=c&logoColor=white)
![C++20](https://img.shields.io/badge/C%2B%2B-C%2B%2B20-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/build-CMake%203.20%2B-blue?logo=cmake&logoColor=white)
![Status](https://img.shields.io/badge/curriculum-in%20progress-orange)

[Start here](#start-here) ·
[Learning material](#learning-material) ·
[Repository layout](#repository-layout) ·
[Current status](#current-status) ·
[Contributing](#contributing)

*Portuguese version: [README.pt-BR.md](README.pt-BR.md)*

</div>

---

## Start here

**Requirements:** C and C++ compilers, CMake 3.20+, and Make.

```sh
# 1. Configure and build the portable examples
cmake -S . -B build
cmake --build build

# 2. Run automated checks
ctest --test-dir build --output-on-failure   # or: make test
```

> [!NOTE]
> The default build compiles the portable examples only. The POSIX TCP and
> OpenSSL examples are optional; see the
> [optional build guide](docs/getting-started/optional-examples.md).
> Catalog and output checks run through CTest when Python 3 is available.

---

## Learning material

| Resource | What you'll find |
| --- | --- |
| [C learning path](docs/learning-paths/c.md) | Progressive C curriculum |
| [C++ learning path](docs/learning-paths/cpp.md) | Progressive C++ curriculum |
| [Exercise catalog](exercises/catalog.json) | Single source of truth for status and counts |
| [Benchmark guide](benchmarks/README.md) | Methodology and local result |
| [Roadmap](docs/roadmap.md) | Planned and remaining work |

**Architecture and migration**

| Document | Purpose |
| --- | --- |
| [Target architecture](docs/architecture/target-architecture.md) | Canonical ownership of each directory |
| [Current-state audit](docs/architecture/current-state.md) | Audited baseline of the repository |
| [Migration map](docs/architecture/migration-map.md) | Historical paths and their destinations |
| [Preserved assignment PDFs](docs/references/assignments/README.md) | Original statements kept for reference |
| [License proposal and status](docs/architecture/licensing.md) | Licensing decisions |

---

## Repository layout

```text
tracks/c/            C lessons and exercise statements
tracks/cpp/          C++ lessons and exercise statements
algorithms/          Reusable algorithm implementations
data-structures/     Reusable data-structure implementations
projects/            Integrated examples and project-specific tests
comparisons/         Paired C vs C++ examples
benchmarks/          Methodology and benchmark drivers
tests/               Unit, integration, and regression tests
docs/                Architecture, learning, and reference docs
```

Historical assignment solutions and statements are mapped from the original
repository — see the [migration map](docs/architecture/migration-map.md) for
destinations and remaining gaps. The directory named `C++/` in the old
repository contained C programs and is not a C++ curriculum.

---

## Current status

- **C:** examples exist from introductory through advanced topics.
- **C++:** foundations, control flow, functions, classes, STL, exception-based
  parsing, RAII, and a function template; advanced topics remain.
- **Catalog:** the exercise catalog is the single source of truth for status
  and coverage counts; validate with
  `python3 tools/validation/catalog.py`.
- **Quality:** existing and historical examples are under review for
  correctness, portability, safety, and pedagogy.
- **CI:** GCC/Clang builds, catalog-driven checks, formatting, GCC's C
  analyzer, sanitizers, and optional examples. The linked-stack API has a
  unit test, and a local C/C++ sorting comparison is available under
  `benchmarks/`.

> [!IMPORTANT]
> Please do not treat an example as a verified reference solution until its
> exercise status and validation command say so.

---

## Contributing

See [AGENTS.md](AGENTS.md) for contribution rules and the exercise contract.

<div align="center">
<sub>Built as an open educational resource — migration and curriculum are
actively evolving.</sub>
</div>
