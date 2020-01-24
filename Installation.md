## Using `pip`

```bash
pip install drepr
```

## Building from source

To build from source, you need to have the following packages installed in your system.
1. [Rust](https://rust-lang.org)
2. [Anaconda 3](https://www.anaconda.com/distribution/#download-section) (python >= 3.7)

If your OS is linux, then you need to install the `gcc` that anaconda uses to compile python libraries by running `conda install gxx_linux-64`. Otherwise, you may encounter _"lto1 fatal error"_ (incompatible `gcc` version).

Inside `/pydrepr` folder, enter the following commands
```bash
python devel pylib-build -m release
python devel pylib-release -m release
```

The first command builds the engine library based on your current OS. Then, the second command copies the pre-compiled library to the folder `/pydrepr/drepr`.

Finally, install the library by running:
```bash
pip install .
```

## Setup development environment

Following the above steps to build the engine library first. Optionally, you can build the engine in debug mode  to save time:

```bash
python devel pylib-build -m debug
```

To setup the python environment, run the below commands in the `pydrepr` folder:

```bash
python -m venv <virtual_env_dir>  # create virtual environment
source <virtual_env_dir>/bin/activate  # activate the environment
pip install -e .  # install the dependencies from setup.py, which including the package itself in the editable mode (any modification to the code in the repository has immediate effect)
```

```