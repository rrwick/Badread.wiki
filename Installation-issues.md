## Pip issues

In the [Badread installation instructions](https://github.com/rrwick/Badread#installation), I used the `pip3` command to ensure that the installation is done with Python 3 (as many systems will have both Python 2 and 3 installed). However, depending on how you've installed your copy of Python 3, you may not have `pip3` and could get an error like `Command 'pip3' not found`. If this happens to you, read on.


### Use `pip`

It may be that you simply have to use `pip` instead of `pip3`. But do make sure that your `pip` is for Python 3 and not Python 2 by running `pip --version`. Its output should end with something like `(python 3.6)`.

Your installation command would then look like this:
```
pip install git+https://github.com/rrwick/Badread.git
```


### Use `python3 -m pip`

If you don't have `pip3` and you can't use `pip` (because your `pip` is for Python 2), then you try using the slightly more verbose `python3 -m pip` instead.

Your installation command would then look like this:
```
python3 -m pip install git+https://github.com/rrwick/Badread.git
```


### Installing pip

If none of the above work for you, you probably don't have pip installed at all. Check out this page for instructions on installing it: [pip.pypa.io/en/stable/installing/](https://pip.pypa.io/en/stable/installing/).