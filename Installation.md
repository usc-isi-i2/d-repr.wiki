## Using `pip`

## Building from source

To build from source, you need to have the following packages installed in your system.
1. [Rust](https://rust-lang.org)
2. [Anaconda 3](https://www.anaconda.com/distribution/#download-section) (python >= 3.7)

If your OS is not window, then you need to install the `gcc` that anaconda uses to compile python libraries by running `conda install gxx_linux-64`. Otherwise, you may encounter _"lto1 fatal error"_ (incompatible `gcc` version).

Inside `/pydrepr` folder, enter the following commands
```python
python devel pylib-build -m release
python devel pylib-release -m release
```

The first command builds the engine library based on your current OS. Then, the second command copies the pre-compiled library to the folder `/pydrepr/drepr`.

Finally, install the library by running:
```bash
pip install .
```