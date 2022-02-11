Aho-Corasick is a special algorithm for the problem like this:
* given a list of patterns (P1, P2, ... Pk), with total length = **n**
* now search and list all matches of patterns in the input string T which has length = **m**, with small timecost
For example:
``` shell 
given patterns: in, no, tin, tina, tino, sting,
input text: stinoin
then the match result will be like:
pattern : in occurs at: 3, 6, (of text)
pattern : no occurs at: 4,
pattern : tin occurs at: 3,
pattern : tino occurs at: 4,
```