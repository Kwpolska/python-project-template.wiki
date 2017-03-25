Table of Contents/Directory Tree
================================

* [docs/](Components#docs)
  * [conf.py](Components#confpy)
  * [html/](Components#html)
  * [CHANGELOG.rst, CONTRIBUTING.rst, LICENSE.rst, README.rst, index.rst](Components#rest-files)
* [CHANGELOG.rst, CONTRIBUTING.rst, LICENSE{,.PyPT}, README{,.PyPT,rst}](Components#rest-files)
* [Python package](Components#python-package)
* [PKGBUILD{,-git}](Components#pkgbuild)
* [release](Components#release)
* [.pypt](Components#pypt)
  * [config](Components#config)
  * [hooks](Components#hooks)
  * [LICENSE.PyPT, README.rst](Components#licensepypt-readmerst)
  * [PYPT-UPDATE](Components#PYPT-UPDATE)
  * and [a few other scripts you should not care about](Components#a-few-other-scripts-you-should-not-care-about)
* [.travis.yml](Components#travisyml)
* [setup.py](Components#setuppy)
* [tests.py](Components#testspy)
* [pypt-extras/Qt](Components#pypt-extras-Qt)

docs/
=====

conf.py
-------

This is a configuration for Sphinx, which may or may not work for everyone.
html/
-----

A sample file to upload to the PyPI as your “project documentation” to
redirect to ReadTheDocs.

reST files
----------

Those are sample files, some of which are copyrighted, others are
PyPT-related.  Please make sure to read through all of them and decide
whether you need them or not!

Some of them are also in the repository root, in multiple copies.

Python package
==============

\_\_init\_\_.py
---------------

A sample \_\_init\_\_.py file with the license and a few additional headers.

template.py
-----------

A sample, almost-empty Python file.

PKGBUILD\*
==========

PKGBUILD files for Arch Linux users.  You can use them or delete them.  You may
need to change some names if you aren’t Chris Warrick.

release
=======

A sophisticated, automated script for releasing.

.pypt
=====

Configuration and data files for PyPT.

config
------

Config options for the entire template.  Options include:

* `$PROJECT` — human-friendly project name.
* `$PROJECTLC` — computer-friendly project name.
* `$GITUSER` — GitHub username.
* `$GITREPO` — git repository name.
* `$LOCALETYPE` — locale type.  One of `none`, `gettext`, `pyqt4`,
  `pyside`; accepts a `-tx` suffix for Transifex locale support.
* `$PYTHON2`, `$PYTHON3` — Python versions supported.

hooks/
------

Hooks that are run by the release scripts.

### pre-sdist.hook

Run right before creating tarballs.

### post-release.hook

Run after the release is complete.

LICENSE.PyPT, README.rst
------------------------

documentation.

PYPT-UPDATE
-----------

A script to update PyPT across all your repositories.  You must copy it
somewhere else and edit it accordingly.

A few other scripts you should not care about
---------------------------------------------

### .pypt/commitlog

A hacky script for creating **commit** messages and change**log** entries.
Does not work on its own, needs the release scripts.

### .pypt/localegen

A script for generating locales.

### .pypt/ghrel

A script for creating GitHub Releases.  Can also work standalone.

.travis.yml
===========

Configuration for Travis CI.

setup.py
========

A `setup.py` file that could be good enough for people, and that supports
`entry_points` (see <https://go.chriswarrick.com/entry_points>).

tests/
======

Tests.  Included are some *Is My Python Sane?* tests.  They are guaranteed to
pass.

Using `py.test`-style tests.

pypt-extras/Qt/
===============

A resource switcher for PyQt/PySide projects

pypt-extras/AUR/
================

A sample post-release hook for AUR package updates and automation for updating
AUR packages in a virtual machine. (See README for details!)
