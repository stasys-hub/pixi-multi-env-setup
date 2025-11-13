

# Multi-Environment Pixi Setup for Cooltools and HiCExplorer

This project demonstrates how to use Pixi's multi-environment feature to manage conflicting dependencies between `cooltools` and `hicexplorer` in a single workspace.

I created it because I did not find ressources on this exact problem I had. So this is documentation for me and maybe useful to someone with similar problems. Dependecy problems are pretty common in python, but even more annoying in the bioinformatics ecosystem, because a lot of code comes with a publication and has to 'publication ready' and not production ready. So best practices in SE are not the focus of such project - also they tend to be badly maintained. There is noone to blame for this, but anyhow this leads quite often to cryptic dependecy problems which are then resolved by installing a quadrillion conda envs that somehow also do not work most of the time. This repo just demonstrates a quite straight forward way on how solve to such dependecy conflicts for packages in a single project without having to create a plethora of conda envs. Cooltools and HicExplorer are not compatible and therefore will always lead to a dependecy conflict. You can try to setup a project with boith of them, if tou are interested in the details. Pixi offers a nice way to solve this. 

## Problem Overview

`cooltools` and `hicexplorer` are bioinformatics tools with incompatible dependency requirements:
- **cooltools**: Requires Python ≥ 3.11
- **hicexplorer**: Requires Python ≥ 3.6 but < 3.12

Additionally, they have conflicting dependencies on various libraries. Traditional approaches would require separate projects (Looking at you CONDA), but Pixi's multi-environment feature allows us to manage both tools within a single workspace. 

## Solution Architecture

Our solution uses Pixi's **features** and **environments** to create isolated spaces for each tool while sharing common dependencies:

```
multi-tool-project/
├── pyproject.toml      # Configuration file
├── pixi.lock           # Lock file with exact versions
├── .pixi/              # Pixi environments directory
│   ├── cooltools-env/  # Environment for cooltools
│   ├── hicexplorer-env/ # Environment for hicexplorer
│   └── default/        # Default environment with shared deps
└── README.md           # This file
```

## Key Concepts

### Features
Features are reusable sets of dependencies and configurations that can be combined into environments. In our setup:
- `cooltools` feature: Contains cooltools and its specific dependencies
- `hicexplorer` feature: Contains hicexplorer and its specific dependencies

### Environments
Environments are concrete combinations of features that create isolated dependency spaces:
- `cooltools-env`: Combines `cooltools` feature with shared dependencies
- `hicexplorer-env`: Combines `hicexplorer` feature with shared dependencies
- `default`: Contains only shared dependencies

### Solve Groups
Solve groups ensure that shared dependencies are consistent across environments. All our environments use the `"shared"` solve group, which means:
- `cooler` and other shared dependencies will have the same version across all environments
- This prevents conflicts while still allowing tool-specific dependencies

## Usage Instructions

### 1. Installation
```bash
# Clone or create the project directory
cd multi-tool-project

# Install all environments
pixi install
```

### 2. Running Commands
```bash
# Run cooltools in its environment
pixi run --environment cooltools-env run-cooltools

# Run hicexplorer in its environment
pixi run --environment hicexplorer-env run-hicexplorer

# Or activate a shell in a specific environment
pixi shell --environment cooltools-env
pixi shell --environment hicexplorer-env
```

### 3. Adding New Dependencies
```bash
# Add to cooltools feature
pixi add --feature cooltools new-package

# Add to hicexplorer feature
pixi add --feature hicexplorer new-package

# Add to shared dependencies
pixi add new-shared-package
```

## Environment Details

### Cooltools Environment
- **Python**: ≥ 3.11
- **Key Dependencies**: cooltools, cooler
- **Purpose**: Running cooltools analyses

### HiCExplorer Environment
- **Python**: ≥ 3.6, < 3.12
- **Key Dependencies**: hicexplorer, cooler
- **Purpose**: Running HiCExplorer analyses

### Default Environment
- **Purpose**: Shared dependencies and workspace management
- **Key Dependencies**: cooler (shared between both tools)


## Dependency Management

### Lock File
The `pixi.lock` file contains exact versions of all dependencies for each environment and platform. This ensures:
- **Reproducibility**: Same versions across different machines
- **Consistency**: No unexpected dependency updates
- **Traceability**: Complete dependency tree visibility

### Updating Dependencies
```bash
# Update specific dependency
pixi update cooltools

# Update all dependencies
pixi update
```

## Environment Comparison

| Feature | Cooltools Env | HiCExplorer Env | Default Env |
|---------|---------------|------------------|-------------|
| Python Version | ≥ 3.11 | ≥ 3.6, < 3.12 | Flexible |
| Cooltools | Yes | No | No |
| HiCExplorer | No | Yes | No |
| Cooler | Yes | Yes | Yes |
| Matplotlib | No | Yes | No |
| Seaborn | No | Yes | No |


- [Pixi Documentation](https://pixi.sh)
- [Multi-Environment Tutorial](https://prefix-dev.github.io/pixi/dev/tutorials/multi_environment)
- [Feature Documentation](https://prefix-dev.github.io/pixi/dev/workspace/multi_environment)

---

This setup provides a clean, maintainable solution for managing conflicting dependencies while keeping all tools within a single workspace. Because I just personally hate conda so much ... The modular nature of features and environments makes it easy to extend this setup for additional (scientific/bioinformatics) tools.
