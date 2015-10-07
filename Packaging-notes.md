## Starting with Fedora package
Generally start with Fedora package:

<pre>
fedpkg clone %package%
cd %package%
fedpkg prep
</pre>

## Typical modifications.

* Added to top.  Change _cc_name as needed.

<pre>
# AltCCRPMS
%global shortname hdf5

%global _cc_name intel
%global _cc_name_suffix -%{_cc_name}

%global _prefix /opt/%{shortname}-%{_cc_name}/%{version}
%global _sysconfdir %{_prefix}/etc
%global _defaultdocdir %{_prefix}/share/doc
%global _infodir %{_prefix}/share/info
%global _mandir %{_prefix}/share/man

#We don't want to be beholden to the proprietary libraries
%global    _use_internal_dependency_generator 0
%global    __find_requires %{nil}

# Non gcc compilers don't generate build ids
%undefine _missing_build_ids_terminate_build
</pre>

* Add version and cc suffix to Name (cannot use %version due to rpm bug): 
    Name: %{shortname}-1.8.9%{?_cc_name_suffix}

* Drop BR on gcc-gfortan, add:

<pre>
# AltCCRPMS
Requires:       environment-modules
Provides:       %{shortname}%{?_cc_name_suffix} = %{version}-%{release}
Provides:       %{shortname}%{?_cc_name_suffix}%{?_isa} = %{version}-%{release}
</pre>

* Setup macro needs short name-version:
    %setup -q -n %{shortname}-%{version}

* Export new compiler and flags:

<pre>
export CC=icc
export CXX=icpc
export F9X=ifort
export CFLAGS="-g -O3 -axSSE2,SSE4.1,SSE4.2"
export CXXFLAGS="$CFLAGS"
export FFLAGS="$CFLAGS"
</pre>

NOTE - I've been moving to setting this in the compiler module

*New mpi load:
    module load mpi/$mpi%{?_cc_name_suffix}

* Do not use module purge, unload any loaded modules.

## Module Files
* Add source:

<pre>
Source2:    %{shortname}.module.in
Source3:    %{shortname}-mpi.module.in
</pre>

* In %install:

<pre>
# AltCCRPMS
# Make the environment-modules file
mkdir -p %{buildroot}/etc/modulefiles/%{shortname}/%{_cc_name}/%{version}
# Since we're doing our own substitution here, use our own definitions.
sed -e 's#@PREFIX@#'%{_prefix}'#' -e 's#@LIB@#%{_lib}#' -e 's#@ARCH@#%{_arch}#' -e 's#@CC@#%{_cc_name}#' \
    &lt; %SOURCE2 &gt; %{buildroot}/etc/modulefiles/%{shortname}/%{_cc_name}/%{version}/%{_arch}
for mpi in %{mpi_list}
do
  mkdir -p %{buildroot}/etc/modulefiles/%{shortname}/${mpi}-%{_cc_name}/%{version}
  sed -e 's#@PREFIX@#'%{_prefix}'#' -e 's#@LIB@#%{_lib}#' -e 's#@ARCH@#%{_arch}#' -e 's#@CC@#%{_cc_name}#'  -e 's#@MPI@#'$mpi'#' \
      &lt; %SOURCE3 &gt; %{buildroot}/etc/modulefiles/%{shortname}/${mpi}-%{_cc_name}/%{version}/%{_arch}
done
</pre>

* %files:

<pre>
%config(noreplace) /etc/modulefiles/%{shortname}/%{_cc_name}/
%config(noreplace) /etc/modulefiles/%{shortname}/mpich-%{_cc_name}/
%config(noreplace) /etc/modulefiles/%{shortname}/openmpi-%{_cc_name}/
</pre>