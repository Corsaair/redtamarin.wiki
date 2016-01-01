Implementation Of HardwareInformation
=====================================

TODO

System Memory
-------------

physical memory size
> Physical memory is the RAM installed on a system.  
> The size of physical memory is a hard upper bound on the size of a process  
> before parts of it have to be paged to disk or SSD.  
> In practice, some of physical memory is permanently allocated to the kernel  
> and other services that have to stay resident in memory.  
> The remainder of physical memory is managed by the OS and shared  
> among all running processes. No one process will ever get all of physical memory.

physical memory use
> The "Resident set size" ("Working set size" on Windows)  
> is the amount of physical memory (RAM) used by a process's code and data.  
> Monitoring size changes is an important way to find memory leaks and improve performance

see
  - [How to get the physical memory size of a system](http://nadeausoftware.com/articles/2012/09/c_c_tip_how_get_physical_memory_size_system)
  - [How to get the process resident set size (physical memory use)](http://nadeausoftware.com/articles/2012/07/c_c_tip_how_get_process_resident_set_size_physical_memory_use)