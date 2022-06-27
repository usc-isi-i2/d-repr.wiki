## Using `pip`

```bash
pip install drepr
```

If you need to process netCDF or gdal related datasets: 

```bash
pip install drepr[fiona,netcdf]
```

## Building from source

To build from source, you need to have [Rust](https://rust-lang.org) installed in your system. D-REPR is being migrating from Rust-CPython to PyO3 in order to make the installation easier. For now, you can build it using [maturin](https://github.com/PyO3/maturin).

- First, install maturin: `pip install maturin`
- If you want to build a release version, run: `maturin build -r`. It will create a wheel file in the `target/wheels` folder (same level of the repository), which you can install using `pip install <wheel_file>`.
- If you want to build a development version (much faster), run: `maturin develop`. It will build and install drepr directly in the current activated virtual environment (maturin may complain if you don't active the virtual environment first).

You can create a virtual environment using the following command: `python -m venv .venv && source .venv/bin/activate`.

**Note:** If you want to use NetCDF and GDAL libraries with D-REPR, you must have them installed and have environment variables pointing to their headers correctly so that you can compile them (e.g., installing [`pip install fiona`](https://pypi.org/project/fiona) may require you to recompile, hence, requiring GDAL to preinstall and setup correctly).