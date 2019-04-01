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




## GCC issues

Badread requires the [Edlib](https://github.com/Martinsos/edlib/tree/master/bindings/python) package, which will be installed by pip when you install Badread. This process involves compiling C++ code, so your computer will need to have [GCC](https://gcc.gnu.org/) or an equivalent compiler. If you are seeing an error like `error: command 'gcc' failed with exit status 1`, then read on.


### Installing GCC on Linux

If you are using Ubuntu (or a closely related distribution), then you can use the [apt package manager](https://wiki.debian.org/Apt) to get things set up:
```
sudo apt install build-essential
```

If you are using CentOS (or a closely related distribution), then this command should do the trick:
```
sudo yum group install "Development Tools"
```


### Installing GCC on MacOS

If you are using a Mac, then the standard way to get your compiler up and running is to install [Xcode](https://developer.apple.com/xcode/features/) and its [command line tools](https://stackoverflow.com/questions/9329243/xcode-install-command-line-tools). This should give you a working `gcc` command.