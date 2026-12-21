# Jiacheng Xu / Stardust0831

Ph.D. Candidate at Westlake University working on computational chemistry and
materials-science software. My current interests include hybrid-functional and
GPU/HPC acceleration, electronic-structure post-processing, molecular dynamics,
and scientific visualization. I am also a member of the
[CP2K developers team](https://github.com/orgs/cp2k).

## Current Projects

- [SAI HPC Software](https://github.com/AI4SAI/sai-hpc-software) - Uses GitHub
  Actions as the control plane to automate native builds of scientific software
  across HPC cluster partitions, with Slurm scheduling, Apptainer packaging,
  and scientific validation.
- [SSH MountMate](https://github.com/Stardust0831/ssh-mountmate) - A Rust desktop
  app for mounting Linux servers as local drives over SSH/SFTP, with OpenSSH
  config import, rclone integration, and native packages for Windows, macOS,
  and Linux.
- [Multiwfn Cross-Platform Build](https://github.com/Stardust0831/Multiwfn) -
  Reproducible cross-platform builds, CI, release packaging, numerical checks,
  and an experimental MatterViz-based GUI around the official Multiwfn source.
- [multiwfn2vesta](https://github.com/Stardust0831/multiwfn2vesta) - Python
  workflows connecting Multiwfn, VESTA, and electronic-structure outputs for
  real-space analysis and visualization.
- [gau_xtb](https://github.com/Stardust0831/gau_xtb) - A cross-platform,
  standard-library-only Python interface coupling Gaussian to xTB through the
  Gaussian `External` keyword.

## Open-Source Contributions

Merged upstream contributions across electronic-structure codes, GPU
linear-algebra libraries, and scientific visualization tools. Expand any
section below for selected PRs.

### [ABACUS](https://github.com/deepmodeling/abacus-develop)

- **Hybrid-functional (EXX/RI) speed & memory** — CPU/CUDA RI radial-table
  batching (~8.4× speedup on one V100 and ~4.2× on four CPU cores for a
  five-atom CsPbI₃ HSE benchmark including forces and stress), node-shared
  radial tables, CUDA memory-pool retention, and RI/Bessel/Gaunt peak-memory
  reductions.
- **GPU solvers, RT-TDDFT & Libxc offload** — Libxc CUDA grid-potential
  offload, CUDA-aware MPI synchronization in PGemm, cuSOLVERMp and distributed
  GPU context reuse across SCF/RT-TDDFT, and fixed-ion EXX geometry reuse.
- **INPUT architecture & numerical robustness** — Unified INPUT parameter/dependency
  validation, staged default resolution, truncated pseudo-inverse Broyden
  mixing, and SCAN0 meta-GGA fixes.
- **Post-processing & GPU CI** — Molden/Multiwfn interface, spinor Wannier90
  output, NumPy DOS/PDOS export, and Slurm/cuSOLVERMp multi-GPU regression CI.

<details>
<summary>Selected merged PRs</summary>

- **Hybrid functionals (EXX/RI) & memory**
  - [#8255](https://github.com/deepmodeling/abacus-develop/pull/8255), [#8256](https://github.com/deepmodeling/abacus-develop/pull/8256), [#8257](https://github.com/deepmodeling/abacus-develop/pull/8257), [#8279](https://github.com/deepmodeling/abacus-develop/pull/8279) — CPU/CUDA RI radial-table batching, shared magnetic-term reuse, and Libxc OpenMP scheduling.
  - [#8421](https://github.com/deepmodeling/abacus-develop/pull/8421), [#8437](https://github.com/deepmodeling/abacus-develop/pull/8437), [#8443](https://github.com/deepmodeling/abacus-develop/pull/8443), [#8444](https://github.com/deepmodeling/abacus-develop/pull/8444) — Release RI/Bessel caches, trim Gaunt tables, and share RI radial tables within each node.
  - [#8519](https://github.com/deepmodeling/abacus-develop/pull/8519), [#8568](https://github.com/deepmodeling/abacus-develop/pull/8568) — Retain CUDA memory pools across LCAO EXX iterations; reuse EXX geometry tensors in RT-TDDFT.
- **GPU solvers, XC & CI**
  - [#8364](https://github.com/deepmodeling/abacus-develop/pull/8364) — Offload Libxc grid potentials to CUDA.
  - [#7688](https://github.com/deepmodeling/abacus-develop/pull/7688), [#8538](https://github.com/deepmodeling/abacus-develop/pull/8538), [#8569](https://github.com/deepmodeling/abacus-develop/pull/8569) — CUDA-aware MPI PGemm sync; reuse cuSOLVERMp and distributed GPU contexts across solves.
  - [#7665](https://github.com/deepmodeling/abacus-develop/pull/7665) — Slurm GPU regression CI and multinode cuSolverMp validation.
- **INPUT architecture, solvers & interfaces**
  - [#8192](https://github.com/deepmodeling/abacus-develop/pull/8192), [#8573](https://github.com/deepmodeling/abacus-develop/pull/8573) — Unified INPUT value/dependency validation and staged default resolution.
  - [#7968](https://github.com/deepmodeling/abacus-develop/pull/7968), [#8388](https://github.com/deepmodeling/abacus-develop/pull/8388) — Truncated pseudo-inverse Broyden mixing; SCAN0 meta-GGA kinetic energy density fix.
  - [#7421](https://github.com/deepmodeling/abacus-develop/pull/7421), [#7424](https://github.com/deepmodeling/abacus-develop/pull/7424), [#8331](https://github.com/deepmodeling/abacus-develop/pull/8331), [#8332](https://github.com/deepmodeling/abacus-develop/pull/8332) — Molden/Multiwfn interface, spinor Wannier90 spin matrices, and NumPy DOS/PDOS export.

[View all merged PRs in deepmodeling/abacus-develop ↗](https://github.com/deepmodeling/abacus-develop/pulls?q=is%3Apr+author%3AStardust0831+is%3Amerged)

</details>

### [CP2K](https://github.com/cp2k/cp2k)

- **RI-RS k-point hybrid functionals (GPU & memory)** — Streamed projected grid
  panels with reused device buffers, single-rank cuSOLVER for local k/q
  matrices, 64-bit packed pair indices, and peak-memory blocking for analytic
  k-point forces and stress.
- **cuSOLVERMp multi-GPU diagonalization** — BLACS execution-resource reuse,
  partial eigenpair downloads, reduced complex input uploads, automatic
  distributed generalized solves, and real OT `FULL_SINGLE` support.
- **Physics, MPI & diagnostics** — Analytical stress for UKS ADMMS/ADMMP,
  batched MPI k-point density transforms, precomputed BLACS routes, ELPA
  redistribution validation, and FIST full-neighbor fixes.
- **Build system & multi-GPU testing** — cuSOLVERMp 0.7+ build/Spack
  integration and Open-SAI multi-GPU dashboard testing.

<details>
<summary>Selected merged PRs</summary>

- **RI-RS k-point hybrid functionals**
  - [#7110](https://github.com/cp2k/cp2k/pull/7110), [#7059](https://github.com/cp2k/cp2k/pull/7059), [#7111](https://github.com/cp2k/cp2k/pull/7111) — Stream projected grid panels and reuse `D_llp` GPU buffers; single-rank cuSOLVER for k/q matrices; `gemm_square` dense products.
  - [#7183](https://github.com/cp2k/cp2k/pull/7183), [#7200](https://github.com/cp2k/cp2k/pull/7200), [#7044](https://github.com/cp2k/cp2k/pull/7044), [#7080](https://github.com/cp2k/cp2k/pull/7080) — Reduce peak memory in analytic k-point forces/stress and block the lattice adjoint by RI columns; 64-bit packed pair indices.
- **cuSOLVERMp & distributed diagonalization**
  - [#6465](https://github.com/cp2k/cp2k/pull/6465), [#6466](https://github.com/cp2k/cp2k/pull/6466), [#6701](https://github.com/cp2k/cp2k/pull/6701) — Reuse BLACS cuSOLVERMp resources, download only requested eigenpairs, and reduce complex uploads.
  - [#7087](https://github.com/cp2k/cp2k/pull/7087), [#7108](https://github.com/cp2k/cp2k/pull/7108), [#7109](https://github.com/cp2k/cp2k/pull/7109) — Automatic distributed generalized cuSOLVER solves, real OT `FULL_SINGLE` support, and lower k-point host memory peaks.
- **Physics, MPI, build & testing**
  - [#7075](https://github.com/cp2k/cp2k/pull/7075), [#7139](https://github.com/cp2k/cp2k/pull/7139), [#7147](https://github.com/cp2k/cp2k/pull/7147), [#6338](https://github.com/cp2k/cp2k/pull/6338) — UKS ADMMS/ADMMP analytical stress; batched MPI k-point density transforms; precomputed BLACS routes; ELPA redistribution checks.
  - [#5618](https://github.com/cp2k/cp2k/pull/5618), [#5624](https://github.com/cp2k/cp2k/pull/5624), [#6456](https://github.com/cp2k/cp2k/pull/6456) — cuSOLVERMp 0.7+ build/Spack integration and Open-SAI multi-GPU dashboard tester.

[View all merged PRs in cp2k/cp2k ↗](https://github.com/cp2k/cp2k/pulls?q=is%3Apr+author%3AStardust0831+is%3Amerged)

</details>

### [MatterViz](https://github.com/janosh/matterviz)

- **Volumetric & isosurface rendering** — Physical surface finishes, two-lobe
  transparency ordering, depth cues, ambient occlusion, supersampled PNG
  export, and periodic supercell coordinate fixes.
- **Remote visualization & export scalability** — Remote isosurface and 2D
  slice streaming in structure viewers, compressed interactive HTML widget
  exports, and broad parser/plot/table performance and bug fixes.

<details>
<summary>Selected merged PRs</summary>

- [#552](https://github.com/janosh/matterviz/pull/552) — Compress large widget payloads in interactive HTML exports.
- [#546](https://github.com/janosh/matterviz/pull/546) — Support remote isosurfaces and 2D slices in structure viewers.
- [#519](https://github.com/janosh/matterviz/pull/519) — Isosurface finishes, lobe ordering, depth cue, ambient occlusion, and supersampled export.
- [#506](https://github.com/janosh/matterviz/pull/506), [#507](https://github.com/janosh/matterviz/pull/507) — Bug-fix and performance passes across structure, plot, trajectory, export, and tables.
- [#377](https://github.com/janosh/matterviz/pull/377), [#414](https://github.com/janosh/matterviz/pull/414) — Periodic isosurface coordinates for integer supercells and typed-array scalar grids in marching cubes.

[View all merged PRs in janosh/matterviz ↗](https://github.com/janosh/matterviz/pulls?q=is%3Apr+author%3AStardust0831+is%3Amerged)

</details>

### HPC Linear-Algebra & Tensor Libraries — [LibRI](https://github.com/abacusmodeling/LibRI) & [LibDDLA](https://github.com/userchba/LibDDLA)

- **LibRI (GPU tensor contraction)** — Bounded GPU temporary workspace via safe
  tensor segmentation, real-space symmetry filtering and accumulator aliasing
  fixes, and DDLA GPU build fixes.
- **LibDDLA (distributed GPU eigensolver)** — Eliminated redundant host-staged
  broadcast device copies, NCCL communicator reuse, CPU/HIP bug fixes, and
  automated V100 CUDA CI.

<details>
<summary>Selected merged PRs</summary>

- **LibRI**: [#25](https://github.com/abacusmodeling/LibRI/pull/25) (safe GPU workspace segmentation), [#16](https://github.com/abacusmodeling/LibRI/pull/16) (real-space symmetry filtering), [#15](https://github.com/abacusmodeling/LibRI/pull/15) (accumulator aliasing), [#14](https://github.com/abacusmodeling/LibRI/pull/14) (DDLA GPU build).
- **LibDDLA**: [#20](https://github.com/userchba/LibDDLA/pull/20) (skip redundant broadcast copy), [#30](https://github.com/userchba/LibDDLA/pull/30) (reuse NCCL communicators), [#8](https://github.com/userchba/LibDDLA/pull/8) / [#7](https://github.com/userchba/LibDDLA/pull/7) (CPU/HIP fixes), [#11](https://github.com/userchba/LibDDLA/pull/11) (SAI V100 CUDA CI).

[View merged PRs in LibRI ↗](https://github.com/abacusmodeling/LibRI/pulls?q=is%3Apr+author%3AStardust0831+is%3Amerged) · [View merged PRs in LibDDLA ↗](https://github.com/userchba/LibDDLA/pulls?q=is%3Apr+author%3AStardust0831+is%3Amerged)

</details>

### Other Upstream Contributions

- **Libxc** ([!864](https://gitlab.com/libxc/libxc/-/merge_requests/864), [!865](https://gitlab.com/libxc/libxc/-/merge_requests/865)) — Faster HSE exchange evaluation and improved meta-GGA exchange numerical stability near the iso-orbital limit.
- **LAMMPS** ([#5029](https://github.com/lammps/lammps/pull/5029), [#5356](https://github.com/lammps/lammps/pull/5356)) — Fixed Kokkos `eam/fs/kk` full-neighbor pressure bug and clean i-PI `EXIT` handling.
- **Spack** ([#5647](https://github.com/spack/spack-packages/pull/5647), [#7891](https://github.com/spack/spack-packages/pull/7891)) — Added LibRI 0.3 + LibDDLA CUDA packaging and cuSOLVERMp metadata.
- **GPU4PySCF, WaveCraft, dpeva & rclone** — Explicit `omega` in `SCF.get_j` ([gpu4pyscf#1090](https://github.com/pyscf/gpu4pyscf/pull/1090)), ESP slice polarity and atom color fidelity ([WaveCraft#1](https://github.com/yangdw2024/WaveCraft/pull/1)), DPA4C descriptor extraction ([dpeva#9](https://github.com/QuantumMisaka/dpeva/pull/9)), and JSON `size` source output ([rclone#9733](https://github.com/rclone/rclone/pull/9733)).

## Tools

`Python` `Rust` `Fortran` `C++` `CUDA` `Kokkos` `MPI` `cuSOLVERMp` `CMake`
`Spack` `TypeScript` `GitHub Actions` `Slurm` `Apptainer` `CP2K` `ABACUS`
`LAMMPS` `Multiwfn` `VESTA`
