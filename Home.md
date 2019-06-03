Welcome to the HPC-Summer-Bootcamp- wiki!


June 3-6, 2019
XSEDE, along with the Pittsburgh Supercomputing Center will be presenting a Hybrid Computing workshop.
This 4 day event will include MPI, OpenMP, OpenACC and accelerators and run June 3-6.

## Day 1 (June 3)

FLOP - Floating point operations - measured by a clock cycle

Note : compilers that we use, pgcc for C, pgf90 foo fortran

### Intro to Parallel Computing
-> as the years pass, with the advent of multicores, the performance has decreased compared to what it was predicted to be.
-> main reason is reduced in the clock rate of the computers/processors remain same. the heat dissipation by the processor is equal to a 100 W bulb or more. so due to heat they get to a point where we cannot get past the performance.
-> so instead of 1 big core, they are split into 4 smaller core and with the same power, we can get same performance.
-> this lead to the concept of parallel computing that utilizes multicore to give more performance
-> how to take advantage of all these cores. ??
   we can use frameworks like OpenMP, Open ACC

-> practical parallel computing.
OpenMP - Shared memory 
OpenACC - Accelerator 
MPI - Distributed Memory

if we have a workstation with multiple cores we code in OpenMP, if we plugin GPU we use OpenACC to program that, if we need more than that, another computer, then we use MPI


Message passing - MPI
Data Parallel - 


Many levels and types of parallelism.
Dealed with compiler (gnerally programmer does not deal with it)
- Vector(SIMD)
- Instruction Level (ILP)

OpenMP
- multicore 
- SMP/ multi socket

openACC
- Accelertors: GPU & MIC(Many Integrated Core) (GPUS give us multiple cores which can be accessed)

MPI 
- Clusters
- MPPs (Massively Parallel proscessors)

Also Important
ASIC/FPGA/DSP
RAID/IO


if one uses the bandwidth more then other nodes fall short as there ends up being bottle necked

So we use complete connectivity (not practical but gives most performance as any node can communicate with each other)

cross bar

binary tree
- end up having bottle neck at start node of the tree.

Fat Tree
- we add more routers to the nodes, used in MPI 

3-D torus

3D - electronics : transisters are stacked vertical rather than using square area.
SiPh - silicon photonics


OpenMP

Python - is not suitable for multi threading. but can be used for multiprocessing.

