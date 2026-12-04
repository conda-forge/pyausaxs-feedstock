About pyausaxs-feedstock
========================

Feedstock license: [BSD-3-Clause](https://github.com/conda-forge/pyausaxs-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/AUSAXS/pyAUSAXS

Package license: LGPL-3.0-or-later

Summary: Python interface to the AUSAXS small-angle X-ray scattering calculator

Development: https://github.com/AUSAXS/pyAUSAXS

Documentation: https://github.com/AUSAXS/AUSAXS/wiki

pyAUSAXS is the Python interface to AUSAXS, an efficient small-angle X-ray scattering
(SAXS) calculator built on the Debye equation. It computes scattering profiles from
atomic models, fits them against experimental data with an explicit-solvent hydration
shell and grid-based excluded-volume model, validates electron-microscopy maps, and
drives rigid-body optimization of multi-body assemblies.

The C++ backend is provided by the `libausaxs` package. Plotting helpers additionally
need `matplotlib` and `scipy`; the optional Tk GUI additionally needs `tkinterdnd2`,
which is only available from PyPI.

Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/conda-forge/pyausaxs-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/conda-forge/pyausaxs-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-pyausaxs-green.svg)](https://anaconda.org/conda-forge/pyausaxs) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/pyausaxs.svg)](https://anaconda.org/conda-forge/pyausaxs) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/pyausaxs.svg)](https://anaconda.org/conda-forge/pyausaxs) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/pyausaxs.svg)](https://anaconda.org/conda-forge/pyausaxs) |

Installing pyausaxs
===================

Installing `pyausaxs` from the `conda-forge` channel can be achieved by adding `conda-forge` to your channels with:

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install pyausaxs
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install pyausaxs
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add pyausaxs
# for installing globally
pixi global install pyausaxs
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `pyausaxs` available on your platform:

<details>
<summary>With conda</summary>

```
conda search pyausaxs --channel conda-forge
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search pyausaxs --channel conda-forge
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search pyausaxs --channel conda-forge
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search pyausaxs --channel conda-forge

# List packages depending on `pyausaxs`:
mamba repoquery whoneeds pyausaxs --channel conda-forge

# List dependencies of `pyausaxs`:
mamba repoquery depends pyausaxs --channel conda-forge
```

</details>



About conda-forge
=================

[![Powered by
NumFOCUS](https://img.shields.io/badge/powered%20by-NumFOCUS-orange.svg?style=flat&colorA=E1523D&colorB=007D8A)](https://numfocus.org)

conda-forge is a community-led conda channel of installable packages.
In order to provide high-quality builds, the process has been automated into the
conda-forge GitHub organization. The conda-forge organization contains one repository
for each of the installable packages. Such a repository is known as a *feedstock*.

A feedstock is made up of a conda recipe (the instructions on what and how to build
the package) and the necessary configurations for automatic building using freely
available continuous integration services. Thanks to the awesome service provided by
[Azure](https://azure.microsoft.com/en-us/services/devops/) and [GitHub](https://github.com/)
it is possible to build and upload installable packages to the
[conda-forge](https://anaconda.org/conda-forge) [anaconda.org](https://anaconda.org/)
channel for Linux, Windows and OSX respectively.

To manage the continuous integration and simplify feedstock maintenance,
[conda-smithy](https://github.com/conda-forge/conda-smithy) has been developed.
Using the ``conda-forge.yml`` within this repository, it is possible to re-render all of
this feedstock's supporting files (e.g. the CI configuration files) with ``conda smithy rerender``.

For more information, please check the [conda-forge documentation](https://conda-forge.org/docs/).

Terminology
===========

**feedstock** - the conda recipe (raw material), supporting scripts and CI configuration.

**conda-smithy** - the tool which helps orchestrate the feedstock.
                   Its primary use is in the construction of the CI ``.yml`` files
                   and simplify the management of *many* feedstocks.

**conda-forge** - the place where the feedstock and smithy live and work to
                  produce the finished article (built conda distributions)


Updating pyausaxs-feedstock
===========================

If you would like to improve the pyausaxs recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`conda-forge` channel, whereupon the built conda packages will be available for
everybody to install and use from the `conda-forge` channel.
Note that all branches in the conda-forge/pyausaxs-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@backmari](https://github.com/backmari/)
* [@klytje](https://github.com/klytje/)

