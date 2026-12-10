# ISVV-Workshop

**Independent Software Verification and Validation (ISVV)** Code Analysis Review (CAR) tools for space-grade software training and static analysis.

---

### File Contents
```text
isvv-workshop/
├── docker/
│   └── isvv-workshop:24.04.tar                # Docker image for workshop
├── docs/
│   ├── Coding Rules for ISVV Workshop.pdf     # Coding rules the reviewed code must comply with
│   ├── TDOC Detailed Design Document.pdf      # Design document for the reviewed code
│   ├── ISVV Workshop Presentation.pdf         # Today's presentation
│   ├── TDOC ISVV CAR Report.docx              # 
│   └── ESA ISVV Guide Rev. 2.pdf              # The official ISVV guide by ESA
└── README.md                                  # This document (can be opened in VS Code with Ctrl+K V)
```

### Getting Started
#### Downloading the files
1. Make sure you have **[Git](https://git-scm.com/)** and **[Git LFS](https://git-lfs.com/)** installed on your machine.
2. Open a Git Bash terminal, navigate to the desired location, initialize Git LFS, and clone the repository:
```bash
git lfs install
git clone [https://github.com/IustinianSerban/isvv-workshop.git](https://github.com/IustinianSerban/isvv-workshop.git)
```

#### Preparing the environment 
1. **Install WSL** on your machine by running the following command in an administrator terminal: 
```bash
wsl --install
```
2. **Install [Docker Desktop](https://www.docker.com/products/docker-desktop/)** and confirm the Docker engine is running (with the [WSL 2 backend](https://docs.docker.com/desktop/features/wsl/) enabled).
3. **Open Docker Desktop** and wait for the engine to finish starting.
4. **Open a Terminal** in the ``isvv-workshop/docker/`` folder and import the docker image:
```bash
docker load -i ./isvv-workshop-24.04.tar
```

#### Interacting with source code
1. **Install [Visual Studio Code](https://code.visualstudio.com/)**.
2. Open the **Extensions** view (``Ctrl + Shift + X``) and **Install [Container Tools](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers)**.
3. Open the **Containers** sidebar view, expand **Images**, locate ``isvv-workshop`` with tag ``24.04``, right-click it, and select **Run**.
4. In the **Containers** section, find the running ``isvv-workshop:24.04`` container.
5. Right-click the container and select **Attach Shell** to open a terminal inside the environment.
6. Expand the container's **Files** section and browse to ``/workspace/code`` folder.
7. Right-click any source file and select **Open** to view or edit it in VS Code.
8. Don't forget to save your progress with `Ctrl + S` after editing any file so your changes are applied inside the container.

> **IMPORTANT:** **Do not remove or delete** the `isvv-workshop:24.04` container or image as your work inside `/workspace` will be erased. When resuming work after closing VS Code, **do not click Run on the image again** (this creates a fresh container); instead, start and attach to your existing container under Containers.

### Docker Contents
* **Name**: ``isvv-workshop:24.04``
* **Base OS & Environment:** [Ubuntu 24.04 LTS](https://releases.ubuntu.com/24.04/)
* **Folder Tree:**
```text
/workspace/
├── scripts/
    ├── verify-tools-installed.sh  # Verifies if required dependencies are installed
    ├── run-code-analysis.sh       # Runs the code-review tools
    ├── misra_c_2023__headlines_for_cppcheck.txt   # Supplies MISRA C:2023 rule headlines in the format required by Cppcheck’s MISRA addon
    └── isvv_car.mk                # Makefile for CAR build, metrics, and static analysis tasks
    └── out/                       # Output folder for code review scripts
└── code/                          # Folder containing the source code under review
```

### Step-by-Step Tutorial

#### I. Verification of Source Code Consistency With Documentation
1. IVE.CA.T1.S3 - Verify source code external consistency with ``TDOC Detailed Design Document.pdf``
2. IVE.CA.T1.S6 - Verify the source code readability, maintainability and conformance with the ``Coding Rules For ISVV Workshop.pdf``
3. IVE.CA.T1.S9 - Identify test areas and items for Independent Validation


#### II. Run Scripts 
1. In ``/workspace/scripts/isvv_car.mk``, set ``MAX_FUNCTIONS_IN_MODULE`` to the maximum function limit specified in ``Coding Rules For ISVV Workshop.pdf``.
1. Open the container's **Shell terminal** (from step 5 in [Interacting with source code](#interacting-with-source-code))
2. **Run tool verification** and wait for the script to finish checking the environment:
```bash
/workspace/scripts/verify-tools-installed.sh
```

3. **Run the CAR ISVV analysis workflow**:
```bash
/workspace/scripts/run-code-analysis.sh /workspace/code
```

4. Review the generated log files in `/workspace/scripts/out/`, filter warnings by criticality, and document their impact in `TDOC-ISVV CAR Report.docx` (provided with the workshop materials).

#### III. Outputs
All script outputs are located in ``/workspace/scripts/out/`` folder:
- ``buildlog.txt`` - Full compilation and linking output from arm-none-eabi-gcc (build-gcc), including compiler warnings
- ``code.elf`` - Linked ARM Cortex-R5 ELF binary built by arm-none-eabi-gcc from all project C and assembly object files.
- ``compile_commands_clang.json`` - Clang compilation database captured via bear, recording exact compiler flags and include paths for each unit.
- ``codechecker.txt`` - - Static analysis log and summary generated by CodeChecker (Clang Static Analyzer / Clang-Tidy) using ``compile_commands_clang.json``.
- ``codeckecker-report-2023-2026-12-09`` - MISRA C compliance report
- ``gcc_analyzer.txt`` - Interprocedural static analysis report generated by arm-none-eabi-gcc with -fanalyzer enabled.
- ``goto_malloc_count.txt`` - Log listing all occurrences of goto, malloc, calloc, and free across .c and .h files
- ``inline_count.txt`` - Log listing all occurrences of the inline keyword across .c and .h files.
- ``lines_in_project`` - Source, comment, and blank line counts across all C and header files
- ``metrics_funtion_per_file.txt`` - Count of defined functions per object file, flagging modules exceeding the function limit.
- ``metrics_sw_compiled_size.txt`` - Section headers and .text/.data/.bss memory footprint of code.elf.
- ``modules_in_project.txt`` - File count summary listing total source files, .h headers, and .c files.
- ``source_checksums_md5.txt`` - Sorted MD5 checksums of all .c, .h for baseline configuration management
- ``source_checksums_sha1.txt`` - Sorted SHA-1 checksums of all .c, .h for baseline configuration management
- ``source_metrics_1.txt`` - Code complexity report generated by lizard, flagging functions exceeding NLOC or cyclomatic complexity limits.
- ``tool_versions.txt`` - Markdown table documenting the exact versions of all build, metrics, and static analysis tools installed in the environment.

---

## Reference Standards & ISVV Resources
* ``ESA ISVV Guide Rev. 2.pdf``
* [ECSS-E-ST-40C — Space Engineering: Software](https://ecss.nl/standard/ecss-e-st-40c-software-general-requirements/)
* [ECSS-Q-ST-80C — Space Product Assurance: Software Product Assurance](https://ecss.nl/standard/ecss-q-st-80c-rev-1-software-product-assurance-15-february-2017/)
* [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)