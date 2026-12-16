# Stephen Quinlan

Software engineer with more than 25 years of experience in embedded systems, application development, industrial automation and automotive HMI.

I write software for machines. I've also spent a good part of my career building the applications people use to operate them, the frameworks used to test them and the tools other engineers use to develop them.

Much of my recent work involves figuring out how to incorporate AI into engineering workflows while retaining deterministic control over what actually happens. An assistant can propose a design. A compiler can check it. An operator can review and approve exactly what will run.

**[Engineering portfolio](https://qprime.github.io/)** · [Projects](https://qprime.github.io/#projects) · [Technical expertise](https://qprime.github.io/#expertise)

Each project includes a working demonstration or example, engineering decisions, and links to the relevant source code and tests.

## Projects

### CNC design and manufacturing

Four projects that work together to take a design through compilation, review and machine execution. [See how they fit together.](https://qprime.github.io/#cnc)

- **[Mill UI](https://qprime.github.io/mill_ui/)** — A declarative CAM compiler. One assembly description produces individual panels, sheet layouts, dimensioned blueprints and G-code. Python, C++20, pybind11.
- **[Sentinel Live](https://qprime.github.io/sentinel-live/)** — Checks a proposed job against stock, fixtures and machine travel. Operator approval is tied to the specific program and blueprint reviewed.
- **[SentinelSender](https://qprime.github.io/SentinelSender/)** — A Raspberry Pi service that streams G-code to GRBL and records checkpoints for recovery after an interruption. C++, Boost.Asio.
- **[Sentinel Live View](https://qprime.github.io/sentinel-live-view/)** — A shop-floor blueprint display that distinguishes a lost connection from an intentional request to clear the screen.

### Industrial automation and controls

- **[Relay](https://qprime.github.io/relay/)** — Compiles controller specifications into IEC 61131-3 Structured Text and verifies their behavior across simulated and real-time execution environments. C++23, Python, Structured Text.

### Applied machine learning

- **[Penumbra](https://qprime.github.io/penumbra/)** — Estimates the portion of a log a sawmill scanner cannot see. Compares geometric and learned models, then examines whether improved reconstruction translates into greater lumber yield.

### Software engineering tools

- **[C++ Policy Compiler](https://qprime.github.io/cpp-policy-compiler/)** — Compiles attributed C++ engineering policies into separate development and review guides for coding agents. The compilation process is deterministic and requires no model calls.

## Engineering decisions and techniques

Some of the subjects covered across these projects include:

[Modern C++ and RAII](https://qprime.github.io/#cpp) · [Concurrency and multithreading](https://qprime.github.io/#concurrency) · [Architecture and design patterns](https://qprime.github.io/#architecture) · [Algorithms and data structures](https://qprime.github.io/#algorithms) · [Reliability and recovery](https://qprime.github.io/#reliability) · [AI-assisted engineering](https://qprime.github.io/#ai)

## Background

I've designed embedded user interfaces, developed test automation frameworks coordinating hardware and web services, and led engineering teams responsible for production automotive software.

At Elektrobit, I served as HMI Development Lead and Systems Team Lead for Ford SYNC 3, and later as Senior Expert.

Today I work independently through QPrime Systems and TenneCNC LLC, developing software and manufacturing CNC cabinet doors.

Based near Chattanooga, Tennessee. Open to remote work.

[Résumé (PDF)](https://qprime.github.io/Stephen-Quinlan-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/quinlanstephen/) · [squinlan@gmail.com](mailto:squinlan@gmail.com)
