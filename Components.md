Table of Contents/Directory Tree
================================

* [bin/tEmplate](Components#bintemplate)
* [docs/](Components#docs)
  * [conf.py](Components#confpy)
  * [html/](Components#html)
  * [CHANGELOG.rst, CONTRIBUTING.rst, LICENSE.rst, README.rst, index.rst](Components#rst-files)
* [CHANGELOG.rst, CONTRIBUTING.rst, LICENSE{,.PyPT}, README{,.PyPT,rst}](Components#rst-files)
* [QT-ADDONS/resources.py](Components#QT-ADDONSresourcespy)
* [tEmplate/](Components#template)
* [PKGBUILD{,-git,-2,-2-git}](Components#pkgbuild)
* [release](Components#release)
* [.pypt](Components#pypt)
  * [config](Components#config)
  * [hooks](Components#hooks)
  * [LICENSE.PyPT, README.rst](Components#licensepypt-readmerst)
  * and [a few other scripts you should not care about](Components#a-few-other-scripts-you-should-not-care-about)
* [.travis.yml](Components#travisyml)
* [setup.py](Components#setuppy)
* [tests.py](Components#testspy)

bin/tEmplate
============

A sample file used for running an app.

docs/
=====

conf.py
-------

This is a configuration for Sphinx, which may or may not work for everyone.
html/
-----

A sample file to upload to the PyPI as your “project documentation” to
redirect to ReadTheDocs.

RST files
---------

Those are sample files, some of which are copyrighted, others are
PyPT-related.  Please make sure to read through all of them and decide
whether you need them or not!

Some of them are also in the repository root, in multiple copies.

QT-ADDONS/resources.py
======================

A resources-switcher for PyQt4/PySide projects.

tEmplate/
=========

\_\_init\_\_.py
---------------

A sample \_\_init\_\_.py file with the license and a few additional headers.

template.py
-----------

A sample, almost-empty Python file.

PKGBUILD\*
==========

PKGBUILD files for Arch Linux users.  There are a few ways in which you
could use them:

 * remove altogether if you do not want to upload them to the AUR and set
   `$AURTYPE` in [.pypt/config](Components#config) to `none` (and the
   [release](Components#release) script automates that);
 * remove those with -2- if you set `$AURTYPE` in
   [.pypt/config](Components#config) to `app`;
 * use all if `$AURTYPE` in [.pypt/config](Components#config) is `python`.

In any case, you may need to change some names if you aren’t Chris
“Kwpolska” Warrick.

release
=======

A sophisticated, automated script for releasing.

Note that currently it does not handle GitHub releases.  This is a planned
features, though.  As soon as this will be possible (i.e. it gets API
support), I will do it!

.pypt
=====

Configuration and data files for PyPT.

config
------

Config options for the entire template.  Options include:

* `$PROJECT` — human-friendly project name.
* `$PROJECTLC` — computer-friendly project name.
* `$GITREPO` — git repository name.
* `$LOCALETYPE` — locale type.  One of `none`, `gettext`, `pyqt4`,
  `pyside`
* `$PYTHON2`, `$PYTHON3` — Python versions supported.
* `$AURTYPE` — type of AUR packages to create.  One of `none`, `python`,
  `app`.
* `$AURNAME` — name for the AUR package.  Used only for `$AURTYPE == app`,
  moreover it **does not affect PKGBUILDs.**

hooks/
------

Hooks that are run by the release scripts.

### pre-sdist.hook

Running right before creating tarballs.

LICENSE.PyPT, README.rst
------------------------

documentation.

A few other scripts you should not care about
---------------------------------------------

### aursend

A script for uploading packages to the AUR.

### commitlog

A hacky script for creating **commit** messages and change**log** entries.
Does not work on its own, needs the release scripts.

### localegen

A script for generating locales.

.travis.yml
===========

Configuration for Travis CI.

setup.py
========

A bare-bones `setup.py` file.

tests.py
========

Tests.  Included are some *Is My Python Sane?* tests.  Failure to pass
them should result in bugs report to whoever created your Python
implementation, and (optionally) ranty blog posts.

Also, there is NO WAY those tests could actually fail due to hardware
problems.
