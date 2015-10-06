# Welcome to the Petascale Institute Workshop!

This repository was created with the intention of sharing to 
the public my experience at the Petascale Institute at the 
National Center for Supercomputing Applications at University
of Illinois at Urbana-Champaign. 

Petascale institute is a two-week introduction to Blue Water 
Supercomputer. Blue waters is one of the most powerful supercomputers
in the world, and is consider the fastest supercomputing on a university
campus. Scientist and engineers across the country use the computing
and data power of Blue Waters to tackle a wide range of challenging problems.
If you are interested in learning more about Blue Waters please go to
https://bluewaters.ncsa.illinois.edu/.

During the first week I learned how to submit a job to Blue Water and how to convert a serial program into a  parallel program by utilizing OpenMP and MPI. 

If you want to learn more please visit the following websites:
For OpenMP go to http://bisqwit.iki.fi/story/howto/openmp/.
For MPI go to https://computing.llnl.gov/tutorials/mpi/. 

When submitting a job on a supercomputer you need to specify if it is an interactive session, the number of 
nodes you need as well as the wall-time, which is the amount of time you want to use the supercomputer.  

Below is a guide produced in collaboration with Eric Peterson, a partner at Petascale Institute.  

# A Very Basic Blue Waters Workflow Guide

### First, SSH into Blue Waters (steps are different depending on type of account, either training or regular account):

    ` $ssh [your username]@bwbay.ncsa.illinois.edu  	or`
     `$ssh [your username]@bw.ncsa.illinois.edu`

  * Password: [enter your password here]

### 2. Use basic commands to change directories, display directories/files, move and copy files and directories, edit files (use basic CLI tutorial by Mubeen)

### 3. Requesting resources on Blue Waters, either XE or XK nodes:

a.There are two different ways to request resources:
   * Interactively (allows you to submit jobs and see output immediately):

     `$ qsub –I [resource list]`

   * ii. Batch:

   ` $qsub [batch script file].pbs`

b.	Resource lists:
   * i.	This is where you request the number of nodes, type of nodes, number of processors, amount of time required, and more. One example for an interactive mode:

    `$qsub -I –l nodes=1:ppn=[32 / 16]:[xk / xe] \`
			 `-l walltime=1:00:00`

   * ii. For batch files:

  `  #PBS  -l [resource list]`

c.Batch files: (Allows you to request resources that will run without direct intervention and waste less of your computing time)
* i. Basic structure of a PBS file:

   ` #!/bin/bash`
    `cd $PBS_O_WORKDIR`
    `#PBS -l [resource list]`
    `#PBS -o [pathname of output file]`
    `#PBS -e [pathname of error file]`

    `aprun ./[name of program]		`


### 4.	Running your job:
 a.On an interactive session:

`    $aprun  –n [number of processes] ./[name of program]`

b. In a batch file:
`aprun  –n [number of processes] ./[name of program]`

### 5.	After the job has been submitted, you will see the job ID of your job appear at the command line. Example of a job submission (through batch):

Job submitted to account: jt4
1817863.nid11293

### 6.	Checking the status of your jobs will be critical (It also allows you to check what job ID you received):

   ` $qstat -u [your username]			or`
    `$qstat -u `whoami`				(if you don’t know your username) `

### 7.	When your job has finished (Q in stat indicates a queued job, R indicates a running job, and C indicates a completed job):

a. In batch:
You will receive files (hopefully in the same directory as the program) with the name : [program name].pbs.[e / o][job ID], unless you chose different names for the output and error files.

b. In Interactive mode:
You will see your results through standard output (the screen) unless re-directed.

### 8. Compiling your programs:
a. Compiling your programs may depend on if you are using CUDA, MPI, openMP, openACC, or none of those, but the basics are as follows:

* i.	Once you have finished editing your .c file, use the CRAY C compiler to compile your program with the following flags:

  `  $cc -o [program name] [program name].c –l[libraries]`

* ii.	This will create a file named [program name]. 

b.	If you are using openACC, you may need to add:

 `  $Module load craype-accel-nvidia35 `
   `–h pragma=acc  	`			(add this to compiler line before -o flag)

c.	When using openMP, remember to set the number of threads:
  ` export OMP_NUM_THREADS=[number of threads]`

d.	If you are using CUDA, you may need to compile your CUDA section separately, then link the CUDA to your main program

`   $nvcc -o [program name].o -c [program name].cu`
   `$CC -o [program name] [program name].o [program name].c`

### 9.	Makefiles:
a. Makefiles are a way of automating the compilation process, and ensuring that all dependencies and flags are set properly every time you compile.
b. Basic structure of a makefile: (example):

`    all:`
	    `make`
                  `[program name]: [program name].c`
	          `CC –o  [program name] [program name].c`
    `clean:`
	           `rm –rf [program name]`

### 10. Performance Testing:
a. This guide will talk briefly about the GNU Profiler (gprof). First swap the environment to the GNU programming environment:

    ` $module swap PrgEnv-cray PrgEnv-gnu`

b. Compile a program with the –pg and –g options enabled: (this enables profiling)

   ` $gcc –pg –g –o [program name] [program name].c`

c. Now we actually run our program to generate the profiling info:

`    $ ./[program name]`

d. This generates a file called “gmon.out”. Now we use gprof to visualize the profiling data, additionally providing it another run of the program to give it more data:

`    $gprof ./[program name] gmon.out > profiling_data`

e. Then, we can see the final data by using less:

`   $less profiling_data`

### 11.	Editing a file using a text editor (vi):
a. vi is a simple text editor that is available on blue waters and all Unix-based systems. It can invoked simple by typing:

`    $vi			or`
    `$vi [file name]`

b. vi has two basic modes:
* i. Command mode, keyboard presses will be executed as commands. The default mode that vi starts in. To enter command mode, press ESC.

* ii.	Insert mode, keyboard presses will be insert or edit text in the file. To enter insert mode, press ‘i’ on the keyboard.

c.	In command mode, you can use the direction keys to move through the file, or use:
* i.	Ctrl-f to move up one screen through the file.
* ii.	Ctrl-b to move down one screen through the file.
* iii.	‘gg’ to move to the top of the file.
	

d.	In command mode, you can use keyboard presses to edit:
* i.	‘dd’ will remove an entire line
* ii.	‘yy’ will yank a line, and p will place the yanked line where your cursor is located.
* iii.	‘u’ will undo the last change you made 

e.	In command mode, to close and save files:
* i.	‘:w’ will write the file to disk but not quit
* ii.	‘:wq’ will write the file to disk and quit
* iii.	‘:q!’ will quit without saving  (useful if you made unwanted edits)

f. In command mode, you can navigate to a line by pressing 

    ‘:[line to navigate to]’

g. In command mode, searching for a pattern is relatively painless:

    ‘/[pattern to search for]’







``