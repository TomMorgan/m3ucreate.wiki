Welcome to the m3ucreate wiki! 

m3ucreate is a utility that creates m3u files from tracks supplied as arguments, wildcards, and other m3u files. It can append to existing m3ufiles, and join any combination of tracks, wildcards, and existing m3u files into a new m3u.

m3ucreate is written in C and compiles using gcc. It has been tested on Ubuntu v16.04, but should compile and run on any POSIX compatible environment, and some that are not. Calls to system commands have not been used to maintain portability. Other pains have been taken to write portable code as well, and memory usage has been kept to a minimum, in case it needs to run on say, a Linux based MP3 player with memory constraints in the future or another similarly constrained environment.

A #define in the source code allows it to be compiled for applications where the commandline interface is present, such as using it on the bash shell, or optimized for applications where there is no CLI present and thus code that writes strings to stdout or stderr as well as the strings themselves have been removed.