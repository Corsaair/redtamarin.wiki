Supported Operating System
==========================

In a general manner we support 3 Operating Systems
  - Windows
  - Mac OS X
  - Linux

For **Intel** CPU in either **32-bit** or **64-bit**.

That's what we call **supported** in the large.

In more details it is mainly
  - Windows 7 and Windows 8  
    on Intel 32-bit and 64-bit
  - Mac OS X 10.10 Yosemite  
    on Intel 32-bit and 64-bit
  - Linux Ubuntu 14.04 Trusty Tahr  
    on Intel 32-bit and 64-bit

Those are the OS where I compile and test redtamarin,
I consider them most current and most used.

But there is also the original Tamarin build which Redtamarin reuse.
That build was made in a such a way that many more targets can be supported:
Mac OS X on PPC, Linux with MIPS or SH4, Solaris with SPARC, etc.

This is what we call **Can build** but we do not build them by default
or write code for them by default.

Windows
-------

| Windows          | version | can build | supported | CPU   | Arch   |
|------------------|---------|-----------|-----------|-------|--------|
| 95               | 4.0     | no        | no        | intel | 32-bit |
| 98               | 4.1     | no        | no        | intel | 32-bit |
| ME               | 4.9     | no        | no        | intel | 32-bit |
| 2000             | NT 5.0  | yes       | no        | intel | 32-bit |
| XP               | NT 5.1  | yes       | no        | intel | 32-bit |
| XP               | NT 5.1  | yes       | no        | intel | 64-bit |
| Server 2003      | NT 5.2  | yes       | no        | intel | 32-bit |
| Server 2003      | NT 5.2  | yes       | no        | intel | 64-bit |
| Vista            | NT 6.0  | yes       | no        | intel | 32-bit |
| Vista            | NT 6.0  | yes       | no        | intel | 64-bit |
| Server 2008      | NT 6.0  | yes       | no        | intel | 32-bit |
| Server 2008      | NT 6.0  | yes       | no        | intel | 64-bit |
| Home Server      | NT 6.0  | yes       | no        | intel | 32-bit |
| Home Server      | NT 6.0  | yes       | no        | intel | 64-bit |
| 7                | NT 6.1  | yes       | yes       | intel | 32-bit |
| **7**            | **NT 6.1** | **yes** | **yes**  | **intel** | **64-bit** |
| Server 2008 R2   | NT 6.1  | yes       | yes       | intel | 32-bit |
| Server 2008 R2   | NT 6.1  | yes       | yes       | intel | 64-bit |
| Home Server 2011 | NT 6.1  | yes       | yes       | intel | 32-bit |
| Home Server 2011 | NT 6.1  | yes       | yes       | intel | 64-bit |
| 8                | NT 6.2  | yes       | yes       | intel | 32-bit |
| 8                | NT 6.2  | yes       | yes       | intel | 64-bit |
| RT               | NT 6.2  | no        | no        | ARM   | 32-bit |
| Server 2012      | NT 6.2  | yes       | yes       | intel | 32-bit |
| Server 2012      | NT 6.2  | yes       | yes       | intel | 64-bit |
| 8.1              | NT 6.3  | yes       | yes       | intel | 32-bit |
| 8.1              | NT 6.3  | yes       | yes       | intel | 64-bit |
| RT 8.1           | NT 6.3  | no        | no        | ARM   | 32-bit |
| 10               | NT 10   | yes?      | yes?      | intel | 32-bit |
| 10               | NT 10   | yes?      | yes?      | intel | 64-bit |


Mac OS X
--------

| Mac OS X | codename      | can build | supported | CPU   | Arch   |
|----------|---------------|-----------|-----------|-------|--------|
| 10.0     | Cheetah       | no        | no        | PPC   | 32-bit |
| 10.1     | Puma          | no        | no        | PPC   | 32-bit |
| 10.2     | Jaguar        | no        | no        | PPC   | 32-bit |
| 10.3     | Panther       | no        | no        | PPC   | 32-bit |
| 10.4     | Tiger         | yes?      | no        | PPC   | 32-bit |
| 10.4     | Tiger         | yes?      | no        | PPC   | 64-bit |
| 10.5     | Leopard       | yes       | no        | PPC   | 32-bit |
| 10.5     | Leopard       | yes       | no        | PPC   | 64-bit |
| 10.6     | Snow Leopard  | yes       | no        | Intel | 32-bit |
| 10.6     | Snow Leopard  | yes       | no        | Intel | 64-bit |
| 10.7     | Lion          | yes       | no        | Intel | 32-bit |
| 10.7     | Lion          | yes       | no        | Intel | 64-bit |
| 10.8     | Mountain Lion | yes       | yes       | Intel | 32-bit |
| 10.8     | Mountain Lion | yes       | yes       | Intel | 64-bit |
| 10.9     | Mavericks     | yes       | yes       | Intel | 32-bit |
| 10.9     | Mavericks     | yes       | yes       | Intel | 64-bit |
| 10.10    | Yosemite      | yes       | yes       | Intel | 32-bit |
| **10.10** | **Yosemite** | **yes**   | **yes**   | **Intel** | **64-bit** |
| 10.11    | El Capitan    | yes       | yes       | Intel | 32-bit |
| 10.11    | El Capitan    | yes       | yes       | Intel | 64-bit |

Linux
-----

| Linux            | version    | codename         | can build | supported | CPU   | Arch   |
|------------------|------------|------------------|-----------|-----------|-------|--------|
| Debian           | 5.0        | Lenny            | yes?      | no        | Intel | 32-bit |
| Debian           | 6.0        | Squeeze          | yes?      | no        | Intel | 32-bit |
| Debian           | 7.0        | Wheezy           | yes?      | no*       | Intel | 32-bit |
| Debian           | 7.0        | Wheezy           | yes?      | no*       | Intel | 64-bit |
| Debian           | 8.0        | Jessie           | yes?      | yes       | Intel | 32-bit |
| Debian           | 8.0        | Jessie           | yes?      | yes       | Intel | 64-bit |
| Ubuntu           |  8.04 LTS  | Hardy Heron      | yes       | no        | Intel | 32-bit |
| Ubuntu           |  8.10      | Intrepid Ibex    | yes       | no        | Intel | 32-bit |
| Ubuntu           |  9.04      | Jaunty Jackalope | yes       | no        | Intel | 32-bit |
| Ubuntu           |  9.10      | Karmic Koala     | yes       | no        | Intel | 32-bit |
| Ubuntu           | 10.04 LTS  | Lucid Lynx       | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 10.10      | Maverick Meerkat | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 11.04      | Natty Narwhal    | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 11.10      | Oneiric Ocelot   | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 12.04 LTS  | Precise Pangolin | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 12.10      | Quantal Quetzal  | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 13.04      | Raring Ringtail  | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 13.10      | Saucy Salamander | yes       | no        | Intel | 32-bit / 64-bit |
| Ubuntu           | 14.04 LTS  | Trusty Tahr      | yes       | yes       | Intel | 32-bit / 64-bit |
| **Ubuntu**       | **14.04 LTS** | **Trusty Tahr** | **yes** | **yes**   | **Intel** | **64-bit** |
| Ubuntu           | 14.10      | Utopic Unicorn   | yes       | yes       | Intel | 32-bit / 64-bit |
| Ubuntu           | 15.04      | Vivid Vervet     | yes?      | yes?      | Intel | 32-bit / 64-bit |
| Ubuntu           | 15.10      | Wily Werewolf    | yes?      | yes?      | Intel | 32-bit / 64-bit |
| Ubuntu           | 16.04 LTS  | Xenial Xerus     | yes?      | yes?      | Intel | 32-bit / 64-bit |
| RedHat           | x.y.z      | ???              | yes?      | yes?      | Intel | 32-bit / 64-bit |
| CentOS           | x.y.z      | ???              | yes?      | yes?      | Intel | 32-bit / 64-bit |
| Gentoo           | x.y.z      | ???              | ???       | no        | x     | x      |
| Slackware        | x.y.z      | ???              | ???       | no        | x     | x      |
| SuSE             | x.y.z      | ???              | ???       | no        | x     | x      |
| Arch             | x.y.z      | ???              | ???       | no        | x     | x      |