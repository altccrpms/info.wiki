## Introduction

AltCCRPMs is an attempt to provide rpms (loosely) based on the Fedora project that are compiled with alternate C/C++/Fortran compilers and are suitable for parallel installation on Enterprise Linux and Fedora based distributions.

These rpms make use of environment modules in a hierarchy as described [here](https://www.tacc.utexas.edu/research-development/tacc-projects/lmod/system-administrators-guide/module-hierarchies), except that these install directly into /opt rather than /opt/apps.

## Repo Layout
Each package has it's own repository.  In general each package is branched from the main Fedora repository git://pkgs.fedoraproject.org/package.  Branches are named by the version of the software, like "1.10.1".

I generally setup pushing the branch to the altccrpms repos with:

    git remote add altccrpms git@github.com:altccrpms/%package%.git
    git push -u altccrpms altcc-%version%:%version%

## Package install layout

Packages are installed into the following directory structure:

    /opt/%compiler%-%compiler-version%/%package%-%version%

## Module files
<pre>
%package%/%version%
</pre>

## Environment Variables
The following environment variables are expected to be set when compiler and MPI modules are loaded:
<pre>
COMPILER_NAME
COMPILER_VERSION
MPI_NAME
MPI_VERSION
</pre>

## [[Packaging Notes]]
Notes on changes needed to spec files for AltCCRPMs.

## Building
We assume that the compiler environment is already set up.  See [[Mock Configuration]] for some details on how to do this with mock.  You probably want the standard Fedora build environment by installing "fedora-packager".  We also use [rpm-opt-hooks](https://github.com/altccrpms/rpm-opt-hooks) to automatically generate the proper provides/requires for these packages during build.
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
* Load the compiler/mpi environment you want, e.g.:
<pre>
module load intel openmpi
</pre>
* Build with fedpkg and specifying the distro, e.g.:
<pre>
fedpkg --dist el6 build
</pre>