This is a case study for an interesting customer issue I got years ago. With sensitive info removed.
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

# Had to do the hard way to 'guess' the function from the current register/args:
  * now we have:
``` shell
    Program received signal SIGSEGV, Segmentation fault
      si_code: 2 - SEGV_ACCERR - Invalid Permissions for object.
    0x200000007ec8e5b0:1 in __crypt_r+0x61 () from /usr/lib/hpux32/libc.so.1
    (wdb) bt
    #0  0x200000007ec8e5b0:1 in __crypt_r+0x61 () from /usr/lib/hpux32/libc.so.1
    #1  0x200000007ec8c2a0:0 in crypt+0x9f0 () from /usr/lib/hpux32/libc.so.1
    #2  0x200000007eaed170:0 in pwd_crypt+0x1b0 ()
    #3  0x200000007ead3c60:0 in <unknown_procedure> + 0xc0 ()
    #4  0x200000007ead3750:0 in pam_sm_authenticate+0x1290 ()
    #5  0x200000007eb38750:0
    #6  0x200000007eb69400:0
    #7  0x200000007eb68770:0
    #8  0x200000007eb6bfa0:0
    #9  0x200000007eb7c4d0:0 (argc=Error accessing memory address 0x0: Invalid argument.)
    #10 0x4015d30:0
    (wdb)
```
  * now dig into the crash point:
``` shell
    (wdb) disas __crypt_r
    ...  br.call.dptk.few rp=0x200000007ead3ba0;;
    0x200000007ead3750:0 <pam_sm_authenticate+0x1290>:
    0x200000007ec8e5b0:1 <__crypt_r+0x61>: ld1 ret0=[r35]
    (gdb) info reg r35
    gr35: 0

```
  * here we found it tries to call the func from gr35, which is addr:0, nil ptr, thus crashed.
  * now go up the backtrace since layer 5~ 8 must include our binary function, the ways is same as prev:
    * disas the function, 
    * check the args/registers to know how many args each function has, and their possible type
    * also check their return value type according to the arch convention
## Luck comes!
  * with the basic info of the frames, check our code for **'where possibly we may call into #4 and have the same frames like #5~#8?**
  * now comes the luck! **We found, the #8 may possibly have the arg list as well as return value as**
``` C
    ptr func(int, int, ptr, int, ptr, ptr);
```
   * luckily, we found our code exactly have such function in a possible calling stack that matches it, as
``` C
    ptr InitCache(int, bool, ptr, int, ptr, ptr);
```
   * then we try locally for the possible case of such calling stack for such InitCache() function with the similar args value as found from such backtrace, then EUREKA! **It crashed at same place!**, and we got backtrace with exactly same layers and #8 as InitCache().

This is the point we finally locate the root cause, repro locally thus fixed it at once.