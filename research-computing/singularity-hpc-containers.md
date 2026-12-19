[singularity-hpc-containers.md](https://github.com/user-attachments/files/36586308/singularity-hpc-containers.md)
# What Is Singularity? A Beginner's Guide to Containers and HPC

*UnfoldQL — Research Computing Foundations*

**Learning path:** Story → Intuition → Mathematics → Experiment → Code

Have you ever written a Python program that works perfectly on your laptop, only to discover that it fails on another computer?

This is not necessarily a problem with your code. It may be a problem with the environment that runs your code.

In this lesson, we will discover why research computing uses containers, what Singularity is, how it works with high-performance computing (HPC), and how it can make scientific experiments easier to reproduce.

## 1. Story — The travelling laboratory

Imagine a scientist who develops an experiment in a laboratory.

Everything works: the instruments are calibrated, the software is installed, and the required materials are available. The scientist now sends the experiment instructions to a laboratory in another country.

However, the second laboratory has different instruments, different software, and perhaps different versions of the same equipment. Following the same instructions does not necessarily lead to the same result.

What if, instead of sending only the instructions, the scientist could send a portable laboratory containing the essential instruments and their configurations?

That is the idea behind a **software container**.

Now imagine a researcher developing a quantum machine learning program that uses Python, Qiskit, PyTorch and several specialised numerical libraries. The program works locally, but the HPC environment has different library versions. The researcher could spend hours reproducing the environment, or package the required software into a container and move it to a compatible HPC system.

Singularity was developed to make this second approach practical for scientific computing.

## 2. Intuition — What is inside a container?

A container packages an application's software environment.

Think of a container as a portable laboratory:

| In a laboratory | In a software container |
| --- | --- |
| Experimental instructions | Python source code |
| Instruments and equipment | Software libraries and runtimes |
| Instrument calibration | Library versions and configuration |
| Laboratory building | Host computer and operating system |
| Electricity and physical resources | Allocated CPU, GPU, RAM and storage |

A container is **not** a complete computer. It does not contain its own physical processor or memory. A Linux container uses the underlying Linux host's kernel and the computing resources available to it. Its software environment can differ from the host's user-space software.

### Figure 1. Moving code alone versus moving an environment

```mermaid
flowchart TD
    A["A working Python experiment"] --> B["Move code alone"]
    A --> C["Package code and dependencies"]
    B --> D["Different Python or library versions"]
    D --> E["Possible compatibility errors"]
    C --> F["Run the container on a compatible host"]
    F --> G["More consistent software environment"]
```

Singularity is a container platform developed with scientific and HPC workloads in mind. It often stores a container image in a single **Singularity Image Format (SIF)** file.

A SIF image may include Python, numerical libraries, the application's dependencies, and Linux user-space files. Data and source code can also be supplied from project storage at runtime rather than copied into the image.

### Figure 2. Where the container fits

```mermaid
flowchart TD
    subgraph IMG["Singularity container image (.sif)"]
        A["Application or scientific toolkit"]
        B["Python runtime and libraries"]
        C["Linux user-space files"]
        A --> B --> C
    end
    C --> D["Host Linux kernel"]
    D --> E["Allocated CPU, GPU, memory and storage"]
```

Notice the distinction: Singularity carries the software environment, whereas the HPC provides the hardware.

### Is Singularity the same as Docker or a virtual machine?

Not exactly. All three help run software in controlled environments, but they solve different problems.

| Technology | What it provides | Typical use |
| --- | --- | --- |
| Virtual machine | A virtual computer with a guest operating system and its own kernel | Running a complete server or another operating system |
| Docker | Container tooling for packaging and running applications, typically using an engine | Web services, application deployment and development |
| Singularity | Container tooling designed for scientific workloads and shared computing systems | HPC jobs, data science and research experiments |
| Slurm | Scheduling and allocation of compute resources | Managing queues and running HPC jobs |

Docker and Singularity can both run Linux container images; neither is inherently a separate virtual machine. Their execution, privilege and networking models differ. For instance, a normal Singularity job typically executes with the submitting user's privileges.

You may also encounter **Apptainer**, the Linux Foundation project that originated from Singularity, and **SingularityCE**, a related container implementation. Check which command and version your HPC provides; the names are not interchangeable in every situation.

## 3. Mathematics — Why reproducing code is not enough

An experimental result depends on more than the algorithm.

We can express this idea conceptually as

$$
R = f(C, D, E, H, S),
$$

where:

- $R$ is the experimental result.
- $C$ is the source code and algorithm.
- $D$ is the input data.
- $E$ is the software environment.
- $H$ represents the hardware and execution configuration.
- $S$ represents experimental settings, such as random seeds.

This is a conceptual model, not a universal mathematical law. It reminds us that changing one of these inputs can change the result, even when the algorithm remains unchanged.

For example, if two researchers use the same code and dataset but different numerical library versions, the experiments may produce different results or one may fail entirely.

Containers help control **one important variable: the software environment $E$**.

They do not guarantee identical results by themselves. GPU drivers, hardware, external dependencies, data preprocessing, randomness and nondeterministic operations can still introduce variation.

### A tiny example

Suppose a detection system calculates the mean of three prediction scores: $0.2$, $0.8$ and $0.6$.

$$
\bar{p} = \frac{0.2+0.8+0.6}{3} \approx 0.5333.
$$

This simple calculation makes a useful test of a container: we know the expected answer before we run the code. A small, deterministic experiment is a good first step before attempting a large machine learning workload.

## 4. Experiment — Can an HPC run a portable Python environment?

**Goal:** Download a container containing Python, execute a tiny experiment inside it, and verify the result.

This is a learning exercise, not a quantum machine learning benchmark.

### Step 1 — Identify the container runtime

On a Linux HPC terminal, run:

```bash
command -v singularity
singularity --version
```

If the system uses Apptainer instead, try:

```bash
command -v apptainer
apptainer --version
```

If neither command is available, check the HPC module system or ask the administrators. Do not install privileged container software on a shared cluster without authorisation.

### Step 2 — Create a small Python program

Save the following as `experiment.py` inside your project directory.

```python
scores = [0.2, 0.8, 0.6]
mean_score = sum(scores) / len(scores)

print(f"Number of scores: {len(scores)}")
print(f"Mean score: {mean_score:.4f}")
```

Expected output:

```text
Number of scores: 3
Mean score: 0.5333
```

Try to predict the output before running the program.

## 5. Code — Run the experiment inside Singularity

### Download the image

From an administrator-approved location for container downloads or an allocated compute job, run:

```bash
singularity pull python_312.sif docker://python:3.12-slim
```

This command retrieves a Docker-origin image and converts it into a SIF container that Singularity can execute.

A versioned tag such as `3.12-slim` is more informative than `latest`, but tags can still change over time. For stronger reproducibility, record an immutable source image digest when available and save the checksum of the resulting SIF.

### Verify the environment

```bash
singularity exec --cleanenv python_312.sif python --version
sha256sum python_312.sif
```

The first command should report a Python 3.12 release. The second computes the image's checksum, which you can record in your research documentation.

### Execute the experiment

From the directory containing both `experiment.py` and `python_312.sif`:

```bash
singularity exec --cleanenv --bind "$PWD:/work" \
    python_312.sif python /work/experiment.py
```

The bind mount makes the project directory visible inside the container. The command executes the Python program with the container's Python runtime.

The expected result is still `0.5333`.

If your HPC does not permit a particular bind mount, network download, or container operation, ask the administrator for the supported workflow. These example commands depend on the cluster configuration and have not been run on your specific HPC.

### How does Slurm fit into this?

Slurm and Singularity are complementary:

- **Slurm** schedules the job and allocates hardware resources.
- **Singularity** supplies the software environment.
- **Python** executes the scientific code.

```mermaid
flowchart LR
    A["Submit a Slurm job"] --> B["HPC allocates resources"]
    B --> C["Singularity runs the image"]
    C --> D["Python executes the experiment"]
    D --> E["Results and logs"]
```

Save this illustrative job script as `run_experiment.sh` in the same project directory:

```bash
#!/bin/bash
#SBATCH --job-name=container_demo
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=2G
#SBATCH --time=00:05:00
#SBATCH --output=container_demo_%j.log

set -e

# The image must already be available.
singularity exec --cleanenv --bind "$PWD:/work" \
    python_312.sif python /work/experiment.py
```

Submit and monitor it:

```bash
sbatch run_experiment.sh
squeue -u "$USER"
```

The results will be written to the corresponding `container_demo_<job-id>.log` file. Some HPC clusters require a partition, account or module declaration; use the settings specified by your own institution.

## 6. From learning to research — Quantum machine learning and cybersecurity

Consider a real research challenge: integrating a quantum machine learning-based intrusion detection system with Wazuh, an open-source security information and event management (SIEM) platform.

The model can run in an HPC research environment and produce predictions about held-out network events. An integration adapter can then turn these predictions into structured security logs that a Wazuh deployment receives and evaluates.

Rather than installing every component directly into a shared HPC operating system, researchers can explore containerised deployment for the parts compatible with the available infrastructure.

```mermaid
flowchart TD
    A["Held-out network traffic dataset"] --> B["Quantum ML intrusion detection model"]
    B --> C["Structured prediction events"]
    C --> D["SIEM integration and replay adapter"]
    D --> E["Authorised Wazuh test deployment"]
    E --> F["Alert or finding verification"]
    E --> G["Ingestion and processing metrics"]
```

A full Wazuh deployment contains cooperating services for event management, indexing and the dashboard. Although Singularity can execute Docker-origin images, translating a multi-service Docker deployment is not automatically a working installation. The researcher must verify service startup, writable storage, host kernel requirements, network access, version compatibility and resource allocation.

The diagram therefore describes a **proposed research workflow**, not a claim that the Wazuh stack has already been successfully deployed with Singularity.

The larger research lesson is that containerisation helps preserve the software environment while the scientific evaluation remains independent. Validation must still use held-out data, defined experiments and measurable outcomes.

## 7. Check your understanding

1. If a Python program works on your laptop but fails on HPC, is the code necessarily incorrect?
2. Does Singularity provide its own physical RAM and CPU?
3. What is the difference between Slurm and Singularity?
4. Does a container guarantee identical experimental results?
5. Why should a researcher record the container version and checksum?

**Answers:** (1) No; the software environment may differ. (2) No; resources come from the host and its scheduler. (3) Slurm allocates resources, while Singularity supplies and runs the container environment. (4) No; other experimental variables still matter. (5) They help identify the specific environment used in the experiment.

## Key takeaway

Singularity helps move scientific software environments between compatible computers, reducing the need to reinstall and reconfigure every dependency for each experiment.

The important distinction is:

> Slurm decides where and when the experiment runs; Singularity provides the software environment in which it runs.

Understanding this distinction is a useful foundation for reproducible machine learning, quantum computing and cybersecurity research.

## Further reading

- [Singularity 3.6: Introduction](https://docs.sylabs.io/guides/3.6/user-guide/introduction.html)
- [Singularity 3.6: Pulling container images](https://docs.sylabs.io/guides/3.6/user-guide/cli/singularity_pull.html)
- [Singularity 3.6: Executing commands](https://docs.sylabs.io/guides/3.6/user-guide/cli/singularity_exec.html)
- [Singularity 3.6: Security and user privileges](https://docs.sylabs.io/guides/3.6/user-guide/security.html)
- [SingularityCE documentation (current)](https://docs.sylabs.io/guides/latest/user-guide/)
- [Apptainer project](https://apptainer.org/)
- [Slurm Quick Start User Guide](https://slurm.schedmd.com/quickstart.html)
- [Wazuh Docker deployment documentation](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html)
- [Wazuh Proof of Concept guide](https://documentation.wazuh.com/current/proof-of-concept-guide/index.html)

---

*UnfoldQL — Learning through stories, intuition, mathematics, experiments and code.*
