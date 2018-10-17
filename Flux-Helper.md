# Personal Environment
Flux software is [managed by IT through the Lmod program](https://arc-ts.umich.edu/flux-user-guide/#document-13).  As bioinformatics software continues to be released at a monumental rate it's useful (potentially imperative) to be able to manage your own software as 1) IT sometimes can't install software with too complicated of dependencies and 2) it takes away from research time waiting for something to be installed.

Fortunately, bioinformatics developers have joined together to help by creating automated build routines in a [channel (called Bioconda)](https://bioconda.github.io/) for the package manager [Anaconda](https://www.anaconda.com/).  Software that isn't currently packaged in this channel can be added by you, or you can always add new executables to a local Anaconda environment bin directory of your choice!

I (Jordan Gumm) personally use an Anaconda environment as my default environment.  I also use these environments to encapsulate dependencies for each tool I create.  I have come to find that modularity is key when building and maintaining a large array of software and associated dependencies.  It's never fun when you accidentally end up with conflicting dependencies!

To install Anaconda (update this version periodically on [Anaconda's main site](https://repo.continuum.io/archive/)) and have it load in each session you launch in Flux, run the following commands in a login node and make sure to specify that you want the path added to your .bashrc file:

```
$ wget https://repo.anaconda.com/archive/Anaconda3-5.3.0-Linux-x86_64.sh
$ chmod +x Anaconda3-5.3.0-Linux-x86_64.sh
$ ./Anaconda3-5.3.0-Linux-x86_64.sh
$ source ~/.bashrc
```

# Flux Info

### Flux Account Types
[Flux Account Documentation](https://arc-ts.umich.edu/flux-user-guide/)
* flux
* fluxm
* fluxod

# Flux Command Quick Reference

### list user-accessible Flux allocations
`$ mdiag -u <username>`

### list user jobs
`$ qstat -u <username>`
