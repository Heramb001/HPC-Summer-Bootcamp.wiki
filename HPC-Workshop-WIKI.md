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

Python - is not suitable for multi threading. but can be used for multiprocessing. we can overcome this by writing a c code and integrate it with python. example : Numpy.

## Day 2 (June 4)

### Introduction to OpenACC

-> Multiple cores - pthreads, Using OpenMP, if we have a GPU attached with the system we can leverage the GPU performance by using OpenACC 
-> c and fortran are commonly used languages for scientific high performance computing, fortran has more high hand over C
-> openACC deals with GPUs, use CUDA to program in openACC for lowlevel
-> Advantages 
 - performance portable
 - incremental, as it is directive based.

-> OpenACC compilers - PGI, Cray, CAPS and GCC (PGI is a free compiler)
-> openACC directives
 - kernels(a parallel routine to run on the GPU)
   syntax : #pragma acc kernels -- starts executing the code below the instruction in parallel. 
-> issues to look for
 - Data dependencies in loop.
 - Data movement.
-> simply using kernel directive to parallelize the code will yield a solution that actually reduces the speedup.
-> by activating the profiler(export PGI_ACC_TIME = 1) we get to see that it takes more time in copyin and copyout transfers which is because of a PCI bus, the memory speeds actually decrease because of the bus. we can see that this transer happens 4 times in one iteration of the wild loop.

-> Data management is the Optimization solution for this situation.  
data constructs - helps us in data management.
 - we create data regions that actually gets copied to the GPU from HOST.
 - example : copy() - copies into GPU and at the end the data is copied back to CPU which overwrites any values that are previously stored.
 - data regions are different than compute regions.
 - we add data directives where it helps. 
    Think: when should I move data between host and GPU?  Think how you would do it by hand, then determine which data clauses will implement that plan.  
    Hint: you may find it helpful to ignore the output at first and just concentrate on getting  the solution to converge quickly (at 3372 steps).  Then worry about updating the printout.
 - Temperature is creating its data so we can create a temp variable in gpu 
   #pragma acc data copy(Temperature_last), create(temperatuure) 
 - temperature is needed for every iteration to host so we get that doe by below statement
   #pragma acc update host(temperature)
 - difference between updatehost and copyout : copyout will happen at end of the region, update allows us to copyout the value at anytime.


-> Latest happennings in Data Management
- Unified memory
  GPU and CPU have an extra memory that is specifically for data reducing the dependency
- NVlink 

-> General Principles : how to approach a code
  - Nested for/do loops are best for parallelization 
  - Iterations of loops must be independent of each other
  - Data regions should avoid wasted transfers 
  - Various other annoying things can interfere with accelerated regions 
->  


### Advance OpenACC

-> GPU uses 
-> Parallel Regions vs Kernels
 - in Kernals : 
 - in parallels : 
-> GPUs are not CPUs

-> Data affinity

   data 

## Day 3 (June 5)

### Intro to MPI
-> why not we use openMP, openACC to scale with different node??

   we cannot as they are not designed to support computing on other nodes.


-> why MPI??

   - portable, dominant, will be around a longtime.

   - lots of libraries, algorithms.

   - vey scalable (3,000,000+ cores right now).

   - works with hybrid models.

-> MPI - Message Passing Interface

   - library that allows us to do problems in parallel using message passing to communicate between processes

   - library that a native, standard, serial compiler(cc, CC, python, f90) uses.

   - this deals with processes(Resources are independent) rather than threading(where we share memory within the thread)

-> we need to able to Start Processes, send messagges, recieve messages, synchronize to get a parallel program working.


-> in c we include 'mpi.h' header file to use mpi capabilities. this offers us some soutines that actually 

-> rank is an id "each unique address to a node"

-> compiling 

   mpi system gives us the 
   for c codes:
   mpicc hello.c

-> what actually happens while running the code ?
 
Note : MPI starts 8 serial programs rather than 8 parallel threads. so there is no order or synchronization between them, to synchronize them we can add some more MPI routines. they run the same code independently

-> master slave paradigm is a common way of organizing the MPI code.

-> Routines in  MPI
   
   MPI_INIT - 

   MPI_COMM_RANK - tells each pe_num which process_number is the code working on

   MPI_Send - 

   MPI_Recv - blocking recieve until the right message shows up. we cannot say which will get the resources first.

   - Both MPI_Send and recieve are blocking, if the messages are big sends will also block.

   - Blocking MPI_Send assures data integrity

-> Synchronization

   - Example3 gives overview about how we can synchronization in MPI, in the code we have PE 0 send a number to another 3 PEs and perform some operations.

   - if we want to do in a order we would be using "BARRIER" to actually print them in order. 

   - Many systems like Buffer IO a lot, and can make ordering of output tricky, we can cheat by taking advantage(how to properly flush output) of the fact that stderr is usually unbuffered.

   - we can configure the MPI where we can pick always which system/node is mapped to PE-numbers.

   - MPI_Bcast() - Broadcast is useful when we want to communicate some common data to every PE. We use it here to let all of the nodes know how many intervals the user would like to employ for the approximation.

   - MPI_Reduce() - allows us to do this loop with one command.  However, it can be used for more than just adding numbers.  Other common operations are mins and maxes, but there are plenty more. 


### Applying MPI to Laplace problem

-> we use Domain decomposition where we take the whole data and break them into pieces.

-> donot copy the entire data to every processor.

-> domain decomposition can be done in different ways, here we discuss 3 ways and pro's and con's of each method.

 - Domain Decomposition 1

 - Domain Decomposition 2

 - Domain Decomposition 3 (HALO technique)

   - sending multiple elements

   - Array Ordering

## Day 4 (June 6) 

### Solving the Laplace solution using MPI

-> Things to look for
   
   -> Beware of deadlocks.
   
      - Cascade Messages

   -> running to convergence

      - Scaling off the node will typically be much better than scaling on the node for a well written problem of this type run at normal scale.

-> Data Decomposition

### Advanced MPI

-> user defined datatypes

-> Dynamic Memory

-> Collective Communication 
  
  - Scatter : 

  - Gather : 

  - Advanced Reduce : 

  - Neighborhood collectives : 

  - Basic Non-Blocking Routines : 

  - Parallel IO

    MPI IO - is not preferred to use, so please consider as it bottlenecks the performance while copying files. 


### Outro to Parallel Computing

-> weak scaling 

-> strong scaling

-> Amdahl's law

-> Message Passing - MPI in particular

   Pros

⚫ Has been around a longtime (~20 years inc. PVM) 
⚫ Dominant 
⚫ Will be around a longtime (on all new platforms/roadmaps) 
⚫ Lots of libraries 
⚫ Lots of algorithms 
⚫ Very scalable (100K+ cores right now) 
⚫ Portable 
⚫ Works with hybrid models 
⚫ We teach MPI in two days also 
⚫ This is the only route to massive scalability today!

Cons

⚫ Lower level means more detail for the coder 
⚫ Debugging requires more attention to detail 
⚫ Domain decomposition and memory management must be explicit 
⚫ Students leaving our MPI workshop may face months of work before they are able to actually run their production code ⚫ Development usually requires a “start from scratch” approach

### Parallel Tools

### Hybrid Computing
OpenMP + OpenACC + MPI

