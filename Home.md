## Introduction

AltCCRPMs is an attempt to provide rpms based on the Fedora project that are compiled with alternate C/C++/Fortran compilers and are suitable for parallel installation on Enterprise Linux and Fedora based distributions.

## SRPMs

A yum repository for the src.rpm files is at http://altccrpms.cora.nwra.com/SRPMS/

## Repo Layout
Each package has it's own repository.  In general each package is branched from the main Fedora repository git://pkgs.fedoraproject.org/package.  Branches are named with %compiler%-%version%, like "intel-161".

I generally setup pushing the branch to the altccrpms repos with:

    git remote add altccrpms git@github.com:altccrpms/%package%.git
    git push -u altccrpms %branch%

I'm currently doing initial development on the intel branch and then merging to the pgf branch.  Be careful you don't merge the change from one compiler to the other back to a different compiler branch.

## Package install layout

Packages are installed into the following directory structure:

    /opt/%package%-%compiler%/%version%/

## Module files
<pre>
%package%/%compiler%/%version%/%arch%
%pacakge%/%mpi%-%compiler%/%version%%arch%
</pre>

## Package naming issue with mpi

There's an unfortunate discrepancy between the module and package names for mpi versions of libraries.  The package name will be: 
> netcdf42-intel-openmpi

but the module name will be:
> netcdf/openmpi-intel

This is currently done to avoid having to use -n to specify the full name of sub-packages, but could be done in the future if desired.  I am following the "%mpi%-%compiler%" convention for the virtual provides and requires though (e.g. netcdf-openmpi-intel).

## [[Packaging Notes]]
Notes on changes need to spec files for AltCCRPMs.

## Building
We assume that the compiler environment is already set up.  You probably want the standard Fedora build environment by installing "fedora-packager". 
* You can checkout each repository:
<pre>
git checkout git://github.com/altccrpms/openmpi.git
</pre>
* Download the source with either:
<pre>
spectool -g *spec
</pre>
or edit the "Name:" filed of the spec file back to normal and do:
<pre>
fedpkg sources
</pre>
* Build with fedpkg and specifying the distro, e.g.:
<pre>
fedpkg --dist el6 build
</pre>