# NWA

The NWA package format, for **N**um**W**orks **A**pplication, is the application format used by NumWorks calculators.

It is a binary file format containing all the linked and compiled resources of an application, ready to be installed on a NumWorks calculator.

It is obtained from the build of the application (hardware target), which must be provided to [nwlink](https://www.npmjs.com/package/nwlink?activeTab=readme), the official linking tool provided by NumWorks. Although it is not an open source tool, it remains essential for distributing an application.

To install an application on your calculator, you will need the file in NWA format (e.g.: `my_cool_game.nwa`), then follow this community guide: [How to install](https://yaya-cout.github.io/Nwagyu/guide/help/how-to-install.html).

> [!NOTE]
> For the simulator, you must use the raw build (`.so`, `.dll`, `.dylib`, etc.) and not the NWA file, because the NWA is compiled for the calculator's architecture and not for your computer's architecture.