_Here you will find more detailed instructions for end-users_

## Installation

1. Download a [Python][PYTHON] [AppImage][APPIMAGE] from the [release][RELEASE]
   area, E.g [python3-x86_64.AppImage][PYTHON_APP].

2. Make the image executable, E.g:
   ```
   chmod u+x python3-x86_64.AppImage
   ```

Note that here is no `3`. The [AppImage][APPIMAGE] can be readily used as so,
as a _standard_ `python` binary. For, example to start a session:

```
> ./python3-x86_64.AppImage
Python 3.7.3 (default, Jun  7 2019, 19:11:26) 
[GCC 4.8.4] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```

## Usage

There are several schemes (workflows) that you can follow using the
[Python][PYTHON] [AppImage][APPIMAGE].


### The `--user` scheme (_novice_)

Any [Python][PYTHON] _executable_ package installed inside the
[AppImage][APPIMAGE] is accessible using the classical `-m` option, E.g.:
```
./python3-x86_64.AppImage -m pip install pip --user --upgrade
```
Note that since the [AppImage][APPIMAGE] is read-only, extra packages or
upgrades must be installed following the `--user` scheme, i.e. to your `$HOME`.
If you follow this workflow you'd probably create wrappers or aliases for common
commands, E.g. `pip`.


### The _virtual env_ scheme (_medium_)

Using a [Python 3][PYTHON] [AppImage][APPIMAGE] you can create a _virtual env_
from the downloaded image, E.g. as:
```
./python3-x86_64.AppImage -m venv ENV
```
Then, one can follow the usual workflow with a _virtual env_. Note that there
are two caveats though:

- Only `venv` is supported, limiting this functionality to [Python 3][PYTHON].
  The design of `virtualenv` makes it difficult to run from an
  [AppImage][APPIMAGE].

- `venv` does not manage to install `pip` when creating the _virtual
  environment_. This can however be done afterwards, from **within** the env as:
  ```
  [ENV] > python -m ensurepip
  ```


### The embeded scheme (_expert_)

The [AppImage][APPIMAGE] can be used as an engine in order to power a
[Python][PYTHON] based project, a framework or simply a clean workspace. One can
get a relocatable and isolated higher level application by using the following
layout:

```
Application/
  - bin/
    - pythonX.AppImage
  - lib/pythonX.Y/site-packages/
  - user/
    - bin
    - lib/pythonX.Y/site-packages/
```

By following this layout, [Python][PYTHON] will search and install any extra
packages in the created `site-packages` directories. Executable scripts will
be installed to the `bin/` directories, which must be added to your `$PATH`.

Note that the `user/` directory is optional. There can be several as well, E.g.
grouped in a `home/` directory below `Application/`. By providing a `user/` and
starting `python` with `HOME=/path/to/user` one creates an isolated user space,
E.g. for installing separated packages with the `--user` scheme.

The whole `Application` directory can be relocated (distributed), provided that
the site packages are relocatable. There is one extra _caveat_: the _shebangs_
(`#!`) created by [Python][PYTHON], when installing a script, are absolute.
This can however easily be fixed by substititing them, E.g. with a `setup.sh`
script that would also configure the environment (`$PATH`, `$HOME`, ...). 


[APPIMAGE]: https://appimage.org
[PYTHON]: https://www.python.org
[PYTHON_APP]: https://github.com/niess/linuxdeploy-plugin-python/releases/continuous/python3-x86_64.AppImage
[RELEASE]: https://github.com/niess/linuxdeploy-plugin-python/releases
