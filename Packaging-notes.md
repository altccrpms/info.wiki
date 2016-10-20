## altcc-rpm-macros
We use the [altcc-rpm-macros](https://github.com/altccrpms/altcc-rpm-macros) package to ease the task of configuring the spec files.

## Starting with Fedora package
Generally start with Fedora package:

<pre>
fedpkg clone %package%
cd %package%
fedpkg prep
</pre>

## Typical modifications.

* Added to top:
<pre>
%global shortname hdf5
%global ver 1.8.17
%?altcc_init
</pre>
If you do not use "shortname" and "ver" for your macro names, you can set them explicitly with the -n and -v options, e.g.:
<pre>
%{?altcc_init:%altcc_init -n %{shortname} -v %{ver}}
</pre>
This initializes the altcc macros and attempts to allow for a single spec to be used for both normal compilation and altcc builds.
* Add %{?altcc_pkg_suffix} to Name, and use %{ver} for Version:
<pre>
Name:    %{shortname}%{?altcc_pkg_suffix}
Version: %{ver}
</pre>
* Add %{?altcc_dep_suffix} to any BuildRequires/Requires for other altcc package names, e.g.:
<pre>
BuildRequires:  hdf5%{?altcc_dep_suffix}-devel
</pre>
* Drop BR on gcc-* for non-altcc builds, if desired:
<pre>
%{!?altcc:BuildRequires: gcc-gfortran}
</pre>
* To the main package that contains the environment modules, add:
<pre>
%?altcc_reqmodules
%?altcc_provide
</pre>
* To each sub-package, add:
<pre>
%package devel
%{?altcc:%altcc_provide devel}
</pre>
If the package name is given with -n, use:
<pre>
%package -n WRF%{?altcc_pkg_suffix}
%{?altcc:%altcc_provide -n WRF}
</pre>
* Setup macro needs shortname-version:
<pre>
%setup -q -n %{shortname}-%{version}
</pre>
As does any other use of %{name} during the %prep/%build/%install/%files sections.
* Do not use module purge, unload any loaded modules.  You'll need to load the modules of any dependent altcc packages:
<pre>
%{?altcc:module load hdf5}
</pre>

## Module Files
* Add source:
<pre>
Source2:    %{shortname}.module.in
</pre>

* In %install:
<pre>
%{?altcc:%altcc_writemodule %SOURCE2}
</pre>

* %files:
<pre>
%{?altcc:%altcc_files %{_bindir} %{_libdir} %{_mandir}/man1}
</pre>
We add an item for each different leaf directory installed into.  Parent directories are automatically owned as well.  Add a "-m" option to the package that contains the module file.  This is generally the main package unless there is a -libs sub-package.
* To handle %doc, add -d to %altcc_files and add %?altcc_doc to %install
* To handle %license, add -l to %altcc_files and add %?altcc_license to %install

# MPI Implementations
When packaging an MPI implementation you need to pass -m option to %altcc_init:
%{?altcc:%altcc_init -m}

# MPI Packages
The big change from Fedora is with MPI packages.  Fedora uses its own module layout for parallel building and install of MPI packages.  Instead we use a system where we either build a serial or a parallel package depending on what module files are loaded.  So we strip out all of the mpi conditionals and instead have sections like:

<pre>
%if %{?altcc_with_mpi}
# Serial build
%configure --enable-extra-example-tests
%else
# MPI builds
export CC=mpicc
export F77=mpif90
export FC=mpif90
%configure \
  --enable-parallel \
  --enable-parallel-tests
%endif
</pre>