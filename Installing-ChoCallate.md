ChoCallate is tested on Linux. macOS and Windows are not currently tested.

## Requirements

- Conda (Miniconda/Anaconda) or Mamba
- Git

## Installation on Linux using conda

To install the latest ChoCallate version, follow these steps.

**Clone the repository**
```bash
git clone --depth 1 https://github.com/alermol/ChoCallate.git
```

**Create and activate the environment**
```bash
cd ChoCallate
conda env create -y -f environment.yaml
conda activate ChoCallate
```

**Verify the installation (optional)**
```bash
cd test_run
bash run_test.sh
```

**Clean up test output (optional)**
```bash
bash cleanup.sh
```

## Use the Docker container

Coming soon