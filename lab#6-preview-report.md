# Topic
1. Root file system build tools (do not limited to Linux or Yocto)

# Introduce Root file system build tools

## Introduction
1. Yocto project

  The Yocto Project is an open source collaboration project that provides templates, tools and methods to help you create custom Linux-based systems for embedded products regardless of the hardware architecture. It was founded in 2010 as a collaboration among many hardware manufacturers, open-source operating systems vendors, and electronics companies to bring some order to the chaos of embedded Linux development.

2. BitBake 

  BitBake is a make-like build tool with the special focus of distributions and packages for embedded Linux cross compilation although it is not limited to that. It is inspired by Portage, which is the package management system used by the Gentoo Linux distribution. BitBake existed for some time in the OpenEmbedded project until it was separated out into a standalone, maintained, distribution-independent tool. BitBake is co-maintained by the Yocto Project and the OpenEmbedded project.

# Related parts of our lab
We can use Yocto to help use build the new rootfs and by usibg **bitbake** to “Build an image” and it can save some data in your host. If you want to do the same thing next time, it will be fastet to complete this progress. After we complete this progress, we can use the new roofts.

# Question to our lab or topic
why we choose Yocto rather than another one? What is the strongest advantage?