## Introduction

AltCCRPMS is an attempt to provide rpms based on the Fedora project that are compiled with alternate C/C++/Fortran compilers and are suitable for parallel installation on Enterprise Linux and Fedora based distributions.

## Repo Layout
Each package has it's own repository.  In general each package is branched from the main Fedora repository git://pkgs.fedoraproject.org/package.  Branches are named with %compiler%-%version%, like "intel-161".

I generally setup pushing the branch to the altccrpms repos with:

    git remote add altccrpms git@github.com:altccrpms/%package%.git
    git push -u altccrpms %branch%

## Package install layout

Packages are installed into the following layout:

    /opt/%package%-%compiler%/%version%/

## Module files
<pre>
%package%/%compiler%/%version%-%arch%
%pacakge%/%mpi%-%compiler%/%version%-%arch%
</pre>
[[Packaging Notes]]