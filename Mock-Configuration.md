## Overview

We use different mock chroots for building different parts of the hierarchy, one for each compiler/MPI combination.

For example:
~~~~~
config_opts['root'] = 'epel-7-x86_64-altcc-intel'
config_opts['target_arch'] = 'x86_64'
config_opts['legal_host_arches'] = ('x86_64',)
config_opts['chroot_setup_cmd'] = 'install @buildsys-build altcc-rpm-macros rpm-opt-hooks altcc-compiler-intel'
config_opts['dist'] = 'el7'  # only useful for --resultdir variable subst
config_opts['releasever'] = '7'
config_opts['nosync'] = True
# Load compiler
config_opts['files']['/etc/profile.d/zz-altcc.sh'] = """
export MODULEPATH=/opt/modulefiles/Core:$MODULEPATH
module load intel
"""
~~~~~
We install altcc-rpm-macros, rpm-opt-hooks, and the compiler (altcc-compiler-intel) directly, and configure it to load the intel compiler module automatically.

For MPI, we change:
~~~~~
config_opts['root'] = 'epel-7-x86_64-altcc-intel-openmpi'
config_opts['chroot_setup_cmd'] = 'install @buildsys-build altcc-rpm-macros rpm-opt-hooks altcc-compiler-intel openmpi-intel-devel'
config_opts['files']['/etc/profile.d/zz-altcc.sh'] = """
export MODULEPATH=/opt/modulefiles/Core:$MODULEPATH
module load intel openmpi
"""
~~~~~
So we also install the Intel openmpi development package and load that module.

We also have a special netcdf chroot for building netcdf-fortran/netcdf-cxx4 that are tied to the underlying netcdf package:
~~~~~
config_opts['root'] = 'epel-7-x86_64-altcc-intel-netcdf'
config_opts['chroot_setup_cmd'] = 'install @buildsys-build altcc-rpm-macros rpm-opt-hooks altcc-compiler-intel netcdf-intel-devel'
config_opts['files']['/etc/profile.d/zz-altcc.sh'] = """
export MODULEPATH=/opt/modulefiles/Core:$MODULEPATH
module load intel netcdf
"""
~~~~~