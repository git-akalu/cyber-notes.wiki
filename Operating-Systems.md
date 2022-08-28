# This note is taken from the Operating Systems Concepts book.

## 1.2.3 I/O Structure

Devices exchange data utilizing bus by interrupt mechanism if it's small data. Otherwise they use direct memory access (DMA). The device controller transfers an entire block of data directly to or from the device and memory without CPU intervention. Only one interrupt per block vs per byte which frees CPU for other work. New high-end systems use switch instead of bus. 

# 1.3 Computer System Architecture

## 1.3.1 Single Processer Systems
.
.
.
.

### Fork()

The fork subroutine creates a new process. The new process (child process) is an almost exact copy of the calling process (parent process). The child process inherits the following attributes from the parent process:

Return Values
Upon successful completion, the fork subroutine returns a value of 0 to the child process and returns the process ID of the child process to the parent process. Otherwise, a value of -1 is returned to the parent process, no child process is created, and the errno global variable is set to indicate the error.


#include <sys/types.h>

#include <stdio.h>

#include <unistd.h>

#include <sys/wait.h>


int main()

{

/* pid_t is just a data type defined in both unistd.h and sys/types.h see https://github.com/git-akalu/cyber-notes/wiki/Linux-Include-header-files */

        pid_t pid;    

        printf("PID, %d\n", getpid());
        /* fork a child process */
        pid = fork();

        printf("pid, %d\n", pid);

        sleep(10000000); //added just to see the process IDs in the 'ps -e" output 

        if (pid < 0) { /* error occurred */
                fprintf(stderr, "Fork Failed");
                return 1        ;
        }
        else if (pid == 0) { /* child process */
        execlp("/bin/ls","ls",NULL);

        }
        else { /* parent process */
                /* parent will wait for the child to complete */
                wait(NULL);
                printf("Child Complete\n");
        }


        return 0;

}
//the above code is taken and modified from Operating System Concepts book by Abraham

akalu@akalu-vm:~/c-TestPrograms$ ./a.out 

PID, 21750

pid, 21751

pid, 0

As you can see from the output, fork() returns two values: The first pid is the actual process ID of the child process, which is returned to the parent, and the other value is 0, which is returned to the child, indicating successful creation of the child process.      