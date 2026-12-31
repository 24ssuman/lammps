.. index:: pair_style mbx

pair_style mbx command
======================

Syntax
""""""

.. code-block:: LAMMPS

    pair_style mbx cutoff

* cutoff = real-space cutoff for MBX in Angstroms


Examples
""""""""

.. code-block:: LAMMPS

    pair_style      mbx 9.0
    pair_coeff      * * 1 h2o 1 2 2 json mbx.json
    compute         mbx all pair mbx

    # For a system involving ch4 (atom types C=1, H=2) and
    # water (atom types O=3, H=4)
    pair_style      mbx 9.0
    pair_coeff      * * 2 ch4 1 2 2 2 2 h2o 3 4 4 json mbx.json
    compute         mbx all pair mbx

    # For a system involving water (atom types O=12, H=13) in a hybrid simulation
    pair_style      hybrid/overlay mbx 9.0 lj/cut 9.0 coul/exclude 9.0
    pair_coeff      * * mbx 2 dp1 1*11 h2o 12 13 13 json mbx.json
    pair_coeff      1*11 1*11 coul/exclude
    compute         mbx all pair mbx

    # For a system involving water (atom types O=12, H=13) in a hybrid simulation
    # with special_bonds and coul/exclude to exclude 1-2, 1-3, and 1-4 electrostatics
    # for the charmm framework
    special_bonds   charmm
    pair_style      hybrid/overlay mbx 9.0 lj/cut 9.0 coul/exclude 9.0
    pair_coeff      * * mbx 2 dp1 1*11 h2o 12 13 13 json mbx.json
    pair_coeff      1*11 1*11 coul/exclude
    compute         mbx all pair mbx

See ``examples/PACKAGES/mbx`` for full examples of how to use MBX in LAMMPS.


Description
"""""""""""

.. versionadded:: 11Feb2026

The MBX (Many-Body eXpansion) software is a C++ library that provides
access to many-body energy (MB-nrg) potential energy functions, such as
the MB-pol water model.  Developed over the past decade, these potential
energy functions integrate physics-based and machine-learned many-body
terms trained on electronic structure data calculated at the "gold
standard" coupled-cluster level of theory. :ref:`(Gupta) <Gupta3>`

This pair_style instructs LAMMPS to call the
`MBX library <https://mbxsimulations.com>`_ in order to simulate
MB-nrg models such as MB-pol. The MBX library source code is available at
`https://github.com/paesanilab/MBX <https://github.com/paesanilab/MBX>`_.
MBX is heavily OpenMP parallelized (OMP), and the OMP_NUM_THREADS
environment variable should be properly set to the number of threads desired.
A detailed discussion of the code structure can be found in the
manuscript :ref:`(Riera) <Riera>`, while a detailed description of the
performance scaling can be found in the manuscript :ref:`(Gupta) <Gupta3>`.

The *cutoff* argument specifies the real-space cutoff for MBX in
Angstroms. This real-space cutoff is used for the dispersion interactions of the
MB-nrg monomers, as well as for the electrostatics of the **entire** system.
For periodic systems, a safe value for the real-space cutoff is **9.0 Angstroms**,
and all classical interactions beyond this cutoff will then be handled via particle-mesh
Ewald (PME) within MBX. For non-periodic systems, the cutoff can be set to a
large value, such as 100.0 Angstroms, to ensure that all interactions are
captured in the real-space.

.. warning::

    MBX must currently be used with :doc:`processors <processors>` mapping style `xyz`. If you
    do not, MBX will throw the error:

    .. code-block:: LAMMPS

        [MBX] Inconsistent proc mapping: 'processors * * * map xyz' required for PME solver

For hybrid simulations involving MB-nrg and non-MB-nrg molecules in the
same simulation, one can use :doc:`pair_style hybrid/overlay
<pair_hybrid>` to combine the MB-nrg molecules with other pair styles,
such as :doc:`lj/cut <pair_lj>`. This has been used to simulate
MB-pol water within host frameworks such as metal-organic
frameworks (MOFs) and carbon nanotubes (CNTs).
If using MBX in a hybrid simulation involving :doc:`special_bonds <special_bonds>`,
(such as when using the CHARMM, Amber, OPLS, or ClayFF force fields etc.),
please see the warning below for more details about
using `special_bonds` with MBX `dp1`. See ``examples/PACKAGES/mbx`` for
a complete hybrid example.


If you have questions not answered by this documentation, please
reference the MBX website
`mbxsimulations.com <https://mbxsimulations.com>`_ or reach out to the MBX team at
`https://groups.google.com/g/mbx-users <https://groups.google.com/g/mbx-users>`_


Pair coeff syntax
"""""""""""""""""

MBX is many-body method, and only a single pair_coeff command is needed
to specify the mapping of LAMMPS atom IDs to MBX monomers. The syntax is as follows:

.. code-block:: LAMMPS

    pair_coeff * * num_mon_types mon_name atom_mapping <mon_name2> <atom_mapping2> ... json mbx.json print/settings gpu value

* num_mon_types = number of monomer types in the system
* mon_name = name of the monomer type (e.g. h2o, ch4, etc)
* atom mapping = list of LAMMPS atom IDs that correspond to the atoms in the monomer
* *json* arg = specifies the name of the MBX json configuration file, such as mbx.json
* print/settings = optionally print MBX settings to logfile
* gpu value = *auto* or *on* or *off* (optional, default *off*), see "Use of a GPU" below


The *num_mon_types* argument specifies the number of different MB-nrg
monomer types in the system.

For each monomer type, the *mon_name* argument specifies the name of
the monomer, such as `h2o` for water or `ch4` for methane. The *atom
mapping* argument specifies then the mapping of LAMMPS atom IDs to
the atoms in the monomer, such as `1 2 2` for water (O=1, H=2).
For hybrid simulations, the `dp1` (drude particle) monomer
should be used to represent the non-MB-nrg molecules. `dp1` is a
special monomer in MBX in that its *atom_mapping* can be a range of
LAMMPS atom IDs, such as `1*11` to represent atom types 1 through 11.
For a complete list of available monomers in MBX, please see the
`MBX documentation <https://mbxsimulations.com/tutorials/pefs-implemented-and-how-to-cite>`_.

.. warning::

    When using MBX, **all electrostatics are handled internally by MBX.**
    This is important since MB-nrg models such as MB-pol are polarizable
    models that may also use geometrically dependent charges, such as
    the Partridge and Schwenke charges used in MB-pol water.

    Therefore, one should **never** use a coulombic pair style in LAMMPS
    such as `coul/cut` or `coul/long` when also using MBX. This
    would result in double counting of electrostatic interactions.

    When performing a hybrid simulation using dp1,
    note that many frameworks (Amber, CHARMM, OPLS, ClayFF etc.) require the usage of
    special_bonds to exclude some bonded coulomb interactions (1-2, 1-3, and/or 1-4).
    Since MBX is handling all electrostatics, this should therefore be accounted for
    using the :doc:`coul/exclude <pair_coul>` command.

    .. code-block:: LAMMPS

        # For a system involving water (atom types O=12, H=13) in a hybrid simulation
        # with special_bonds and coul/exclude to exclude 1-2, 1-3, and 1-4 electrostatics
        # for the charmm framework
        processors      * * * map xyz
        special_bonds   charmm
        pair_style      hybrid/overlay mbx 9.0 lj/cut 9.0 coul/exclude 9.0
        pair_coeff      * * mbx 2 dp1 1*11 h2o 12 13 13 json mbx.json
        pair_coeff      1*11 1*11 coul/exclude
        compute         mbx all pair mbx

The *json* argument specifies the name of the MBX JSON configuration
file to use, such as `mbx.json`.  If this file is not provided, the pair
style will attempt to use a default configuration. See the `mbx.json
documentation <https://mbxsimulations.com/tutorials/json-file>`_ for
more details on how to create this file.

The *print/settings* argument optionally will print the MBX settings to the LAMMPS
logfile at the start of the simulation. This is optionally used for debugging and
ensuring that the settings are being correctly applied.


Use of a GPU
""""""""""""

.. versionadded:: TBD

If the MBX library was built for NVIDIA GPUs (MBX-GPU, configured with
``--enable-cuda --enable-mpi``), this pair style computes the energy, the
forces and the virial on the GPU.  No other LAMMPS package or command
line flag is needed; the time integration stays on the CPU.

Without the keyword *gpu* the pair style runs on the CPU. With *gpu on* it
runs on the GPU, if all of the following is true:

* LAMMPS runs with **one MPI rank**. MBX then computes the complete box in
  one call, without ghost atoms. For water ``OMP_NUM_THREADS=1`` is enough,
  because all terms are computed on the GPU.
* a periodic box is at least twice the cutoff wide in each direction. The
  run stops if the box becomes narrower.
* the MBX library has GPU code for the monomers and the settings of the run.
  There is none for classical force field monomers (`ff_mons` in the JSON
  file), the 4-body term, Buckingham and Lennard-Jones pairs and
  ``"dipole_method" : "aspc"``. External charges (`dp1`) need a recent
  version of MBX-GPU; with an older one the run stops with a message.

The *gpu* keyword of the pair_coeff command chooses what happens:

* *off* = run on the CPU (default)
* *on* = use the GPU, stop with an error if that is not possible
* *auto* = use the GPU if MBX can compute the whole box in one call, that is
  for water (`h2o` or `h2o_pifs`), else run on the CPU. A warning gives the
  reason.

.. code-block:: LAMMPS

    pair_coeff      * * 1 h2o 1 2 2 json mbx.json gpu on

Systems with other monomers than water run with *gpu on*, but MBX
computes most of their polynomials on the CPU. Give such a run all cores
through ``OMP_NUM_THREADS`` and compare its speed with that of several MPI
ranks on the CPU.

The grids of the particle-mesh Ewald sums can change the speed. By default
MBX derives them from the box length and ``grid_density_elec`` and
``grid_density_disp`` in the JSON file, so a grid length may contain a
factor of 7, 11 or 13, which is slow on a GPU, and it may change during a
run at constant pressure. The keys ``grid_fftdim_elec`` and
``grid_fftdim_disp`` fix the grids instead. A good choice is the next
length above grid density times box length that has no other factors than
2, 3 and 5. For a cubic box of 31.1 Angstrom and a grid density of 2.5
this is 80:

.. code-block:: json

    "grid_fftdim_elec" : [80, 80, 80],
    "grid_fftdim_disp" : [80, 80, 80]

This helps most at constant pressure with an MBX library in double
precision. If the default length has only small factors already, or if the
MBX library was built in mixed precision, a larger grid can also be slower,
so compare the speed with and without these keys in a short run. A fixed
grid does not follow the box: if the box can grow during the run, choose
the grid for the largest box that you expect.

Several replicas can share one GPU, for example the beads of a
path-integral simulation with :doc:`fix pimd/langevin <fix_pimd>`. Start
LAMMPS with one MPI rank for each replica through the :ref:`-partition
<partition>` command-line switch and use *gpu on*:

.. code-block:: bash

    mpirun -np 8 lmp -partition 8x1 -in in.pimd

Each replica holds its own copy of the system on the GPU (about 270 MB for
256 water molecules in double precision). The replicas take turns on the
GPU, so the time for a step grows at least in proportion to their number.
Give each replica a CPU core of its own.

The line ``[MBX] Running on the GPU`` in the logfile confirms the use of
the GPU. All simulations of one LAMMPS process that exist at the same time
must use the same device. After a :doc:`clear <clear>` command, or with a
new pair_coeff command, the choice is free again.


Restrictions
""""""""""""

This pair_style is part of the MBX package.  A pair style is only
enabled if LAMMPS was built with its corresponding package.
See the :doc:`Build package <Build_package>` page for more info.

MBX requires the FFTW3 library to be installed. This is needed
as part of the internal PME solver used for long-range electrostatics.

All electrostatic interactions are calculated internally in MBX.
Therefore one should never calculate coulombic interactions in
LAMMPS such as using `coul/cut` or `coul/long` when also using MBX.
See the warning above for more details.

MBX currently only supports :doc:`processors <processors>` mapping style `xyz`.

MBX is primarily tested to work with `units real` and `atom_style full`. If you encounter
issues with other unit or atom styles, please contact the MBX developers.

Related commands
""""""""""""""""

:doc:`pair hybrid/overlay <pair_hybrid>`,
:doc:`pair coul/exclude <pair_coul>`

-----------

.. _Riera:

**(Riera)** M. Riera, C. Knight, E. Bull-Vulpe, X. Zhu, H. Agnew, D. Smith, A. Simmonett, F. Paesani, J. Chem. Phys. 159, 054802 (2023)

.. _Gupta3:

**(Gupta)** S. Gupta, E. Bull-Vulpe, H. Agnew, S. Iyer, X. Zhu, R. Zhou, C. Knight, F. Paesani, J. Chem. Theory Comput. 21, 1938 (2025)

