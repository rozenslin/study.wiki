This is a case study for an interesting customer issue I got years ago.
# Background:
* We have a service/daemon running on customer's Unix machine, the Unix is HPUX PA-RISC
* Customer reported the daemon crashed on some use case
  * Customer shows only some basic operation that triggered the crash
  * They could not share us their data and log, all info sensitive (govt. maybe)
  * They would not like to try again with our new debug-version of daemon with debug-info builtin
  * The worst part is: **We cannot repro it locally any way.**
  * All we had are: 1. a core dump file without debuginfo 2. use case that triggered the issue

Now the question is: 
# How to do troubleshooting and find the root cause for such case?
Steps tried:
* Repro locally: no success
* Basic customer data: no clue
* gdb (actually the wdb on HPUX) check for the core dump file, backtrace shows only address, yet no info (func/file/line)

# Now the only answer is: **Disassemble the core dump file** 
Steps:
  * check the HPUX PA-RISC arch manual for the arch details and ASM, including 
    * memory structure of the stack and heap
    * calling convention of funcs/args, including the registers handling
    * ASM instructions and syntaxes
    * special wdb commands for such arch
  * now build exactly same code base for that crashed daemon with debuginfo
  * then run the wdb against the new binary with that core dump file again
  * still cannot locate anything, because of HPUX's bad/outdated gcc support
  

