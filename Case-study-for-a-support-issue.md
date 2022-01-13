This is a case study for an interesting customer issue I got years ago.
# Background:
* We have a service/daemon running on customer's Unix machine, the Unix is HPUX PA-RISC
* Customer reported the daemon crashed on some use case
  * Customer shows only some basic operation that triggered the crash
  * They could not share us their data and log, all info sensitive (govt. maybe)
  * They would not like to try again with our new debug-version of daemon with debug-info builtin
  * The worst part is: **We cannot repro it locally any way.**

Now the question is: 
# How to do troubleshooting and find the root cause for such case?

