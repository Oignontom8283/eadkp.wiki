# Welcome to the Eadkp wiki!

Eadkp, for *Epsilon Application Development Kit Plus*, is a set of tools designed to make it easier to develop external applications for NumWorks calculators.

First of all, it is important to distinguish Eadkp / EADKP from `eadkp`.
Eadkp with a capital "E" (or EADKP) refers to the whole set of tools,
while `eadkp` with a lowercase "e" is the name of the Rust library that is the core of this ecosystem.

Just like React (the framework) and `react` (the JavaScript library), there is Eadkp (the set of tools / framework) and `eadkp` (the Rust library).

This documentation covers the whole Eadkp toolset, not just the `eadkp` library.
However, documentation for `eadkp` is also included, and the two are closely related.


## Getting Started

Start a project and learn how to use Eadkp by following these guides:

- [Quick Start](./Quick-Start)
- [Export & Compilation](./Compilation)
- [Simulator](./Simulator)
- [Install on your calculator](https://yaya-cout.github.io/Nwagyu/guide/help/how-to-install.html)

## eadkp

`eadkp` is the Rust library at the heart of Eadkp. This is where most of the logic resides.

It interacts directly with the [Epsilon](Glossary-Epsilon) ABI and provides abstractions to make development easier, such as:

* wrappers for ABI types
* functions to interact with the file system
* functions to handle user input events (already present, but improved)
* an image system and image formats (using images was originally complex with the Epsilon ABI)
* access to battery data
* build scripts (especially needed for images)
* and much more

The simulator and export are features belonging to Eadkp (more precisely to the CLI, so to the template).

For more documentation on `eadkp`, see the [repository README](https://github.com/Oignontom8283/eadkp).

> [!NOTE]
> Items related to the `eadkp` documentation (contributing, technologies, etc.) are intended to be moved here.
> I therefore advise against writing any content containing a link to that documentation to avoid dead links.


## Template

The [template](https://github.com/Oignontom8283/eadkp_template) is the second major element of Eadkp.

It is a GitHub template repository that provides an upgradable base for creating NEAs with Eadkp.

It includes:

* a preconfigured Cargo project to use `eadkp`
* a CLI to simplify export commands to [NWA](Glossary-NWA), launching the simulator, etc.
* the ability to test your application directly in the official NumWorks simulator
* a dockerized development environment including many required dependencies (notably for the simulator 😮‍💨)
* scripts to simplify the use of Docker and the simulator
* compatibility with cargo-generate
* a remote project creation script (works similarly to `npx create-react-app`, and close to cargo-generate, but with extra features)
* a system for updating scripts, the CLI, the docker-compose base, etc., to avoid having to update files manually when new features are added

It is used by the [Quick Start guide](./Quick-Start) to simplify project creation and the use of Eadkp.

It is also possible to start a project without using the remote script, for example via cargo-generate, the "Use this template" button on GitHub, or even by cloning the repository directly.
**Whichever method you use (except the remote script and cargo-generate), you will need to run the `bootstrap.sh` script to initialize the project.**


## Glossary

- [Epsilon](Glossary-Epsilon)
- [eadk](Glossary-eadk)
- [NEA](Glossary-NEA)
- [NWA](Glossary-NWA)