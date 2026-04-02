# Simulator

We will see how to run the NumWorks calculator simulator locally, so you can test your application without transferring it to your calculator.

## Prerequisites
- [Quick Start](./Quick-Start)

## Launching the simulator

> [!IMPORTANT]
> You must use your OS terminal (not an IDE terminal)

Make sure you are inside the Docker container.

```bash
chmod +x ./shell.sh
```

```bash
./shell.sh
```

Then start the simulator with the following command:

```bash
just sim
```

> [!NOTE]
> On first use, the script will download the official NumWorks simulator and compile it. This can take a long time, so please be patient.
> 
> Add a number of CPU cores to the build process to speed it up :
> ```bash
> just sim 8 # replace 8 with the number of CPU cores you want to use
> ```

A window should open with the NumWorks calculator simulator. You can now test your application in the simulator.

It should look like this:
![illustration](./assets/Simulator_final.png)
