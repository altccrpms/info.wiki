## Starting with Fedora package
Generally start with Fedora package:

<pre>
fedpkg clone %package%
cd %package%
fedpkg prep
</pre>

## Typical modifications.

* Added to top.  _mpi variables not needed for non-mpi code.
<pre>
# AltCCRPMS
%global _cc_name %{getenv:COMPILER_NAME}
%global _cc_version %{getenv:COMPILER_VERSION}
%global _cc_name_ver %{_cc_name}-%{_cc_version}
%global _mpi_name %{getenv:MPI_NAME}
%if "%{_mpi_name}" == ""
%global _with_mpi 0
%else
%global _with_mpi 1
%endif
%if 0%{?_with_mpi}
%global _mpi_version %{getenv:MPI_VERSION}
%global _mpi_name_ver %{_mpi_name}-%{_mpi_version}
%global _name_suffix -%{_cc_name}-%{_mpi_name}
%global _name_ver_suffix -%{_cc_name_ver}-%{_mpi_name_ver}
%global _prefix /opt/%{_cc_name_ver}/%{_mpi_name_ver}/%{shortname}-%{version}
%global _modulefiledir /opt/modulefiles/MPI/%{_cc_name}/%{_cc_version}/%{_mpi_name}/%{_mpi_version}/%{shortname}
%else
%global _name_suffix -%{_cc_name}
%global _name_ver_suffix -%{_cc_name_ver}
%global _prefix /opt/%{_cc_name_ver}/%{shortname}-%{version}
%global _modulefiledir /opt/modulefiles/Compiler/%{_cc_name}/%{_cc_version}/%{shortname}
%endif
%global _sysconfdir %{_prefix}/etc

# We don't want to be beholden to the proprietary libraries
%global    _use_internal_dependency_generator 0
%global    __find_requires %{nil}

# Non gcc compilers don't generate build ids
%undefine _missing_build_ids_terminate_build

%global shortname hdf5
</pre>

* Add version and %{_name_ver_suffix} to Name (cannot use %version due to rpm bug): 
    Name: %{shortname}-1.8.9%{_name_ver_suffix}

* Drop BR on gcc-*, add:

<pre>
# AltCCRPMS
Requires:       environment(modules)
%if 0%{?_with_mpi}
Requires:       %{_mpi_name}-%{_cc_name}%{?_isa}
%endif
Provides:       %{shortname}%{_name_suffix} = %{version}-%{release}
Provides:       %{shortname}%{_name_suffix}%{?_isa} = %{version}-%{release}
</pre>

* Setup macro needs short name-version:
    %setup -q -n %{shortname}-%{version}

* Do not use module purge, unload any loaded modules.

## Module Files
* Add source:

<pre>
Source2:    %{shortname}.module.in
</pre>

* In %install:

<pre>
# AltCCRPMS
# Make the environment-modules file
mkdir -p %{buildroot}%{_modulefiledir}
# Since we're doing our own substitution here, use our own definitions.
sed -e 's#@PREFIX@#'%{_prefix}'#' -e 's#@LIB@#%{_lib}#' < %SOURCE3 > %{buildroot}%{_modulefiledir}/%{version}
</pre>

* %files:

<pre>
# Own all directory paths
%dir %{_prefix}
%dir %{_bindir}
%dir %{_libdir}
%dir %{_mandir}
%dir %{_mandir}/man1
%{_modulefiledir}
</pre>

# MPI Packages
The big change from Fedora is with MPI packages.  Fedora uses its own module layout for parallel building and install of MPI packages.  Instead we use a system where we either build a serial or a parallel package depending on what module files are loaded.  So we strip out all of the mpi conditionals and instead have sections like:

<pre>
%if !0%{?_with_mpi}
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
