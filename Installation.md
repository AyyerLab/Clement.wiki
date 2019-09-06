The easiest and recommended way to install the program is via the python package index (PyPi). Create a `python3` environment using `conda` or `virtualenv` and run the following command inside it:
```
$ pip install clement
```

## Installation from source
Here are the instructions to install the program from source using Anaconda to resolve the dependencies.

 * Download [Miniconda](https://docs.conda.io/en/latest/miniconda.html) if you do not already have it.
 * Clone this repository
 ```
 $ git clone https://github.com/kartikayyer/Clement.git
 $ cd Clement
 ```
 * Create a conda environment using the environment.yml file provided:
 ```
 $ conda env create -f environment.yml
 $ conda activate clement-dev
 ```
 * You can now run the program directly by running `./run_local`
 * Alternately, you can add the current snapshot to your environment using
   ```
   $ pip install -e .
   ```
   The executable `clement` will then be available in your path.
 * In order to compile to an executable, run
    ```
    $ pyinstaller install.spec
    ```
   This will create a single file executable in the `dist/` folder which you can use directly and on other computers with compatible platforms.