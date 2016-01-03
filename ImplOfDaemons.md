Implementation Of Daemons
=========================

TODO

Windows
-------

TODO

see
  - [Wikipedia - Windows service](https://en.wikipedia.org/wiki/Windows_service)
  - [A basic Windows service in C++](https://code.msdn.microsoft.com/windowsdesktop/CppWindowsService-cacf4948)


Mac OS X
--------

TODO

see
  - [launchd.info](http://launchd.info/)
  - [Wikipedia - LaunchD](https://en.wikipedia.org/wiki/Launchd)
  - [Open Source Apple - LaunchD](http://opensource.apple.com/source/launchd/)
  - [Launchd: One Program to Rule them All](https://www.youtube.com/watch?v=cD_s6Fjdri8) (YouTube Video)


Linux
-----

TODO
Example of Linux Daemon with `daemonize `
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>

#define EXIT_SUCCESS 0
#define EXIT_FAILURE 1

static void daemonize(void)
{
    pid_t pid, sid;

    /* already a daemon */
    if ( getppid() == 1 ) return;

    /* Fork off the parent process */
    pid = fork();
    if (pid < 0) {
        exit(EXIT_FAILURE);
    }
    /* If we got a good PID, then we can exit the parent process. */
    if (pid > 0) {
        exit(EXIT_SUCCESS);
    }

    /* At this point we are executing as the child process */

    /* Change the file mode mask */
    umask(0);

    /* Create a new SID for the child process */
    sid = setsid();
    if (sid < 0) {
        exit(EXIT_FAILURE);
    }

    /* Change the current working directory.  This prevents the current
       directory from being locked; hence not being able to remove it. */
    if ((chdir("/")) < 0) {
        exit(EXIT_FAILURE);
    }

    /* Redirect standard files to /dev/null */
    freopen( "/dev/null", "r", stdin);
    freopen( "/dev/null", "w", stdout);
    freopen( "/dev/null", "w", stderr);
}

int main( int argc, char *argv[] ) {
    daemonize();

    /* Now we are a daemon -- do the work for which we were paid */


    return 0;
}
```


see
  - [Wikipedia - Daemon](https://en.wikipedia.org/wiki/Daemon_(computing))
  - [How to Daemonize in Linux](http://www.ics.uzh.ch/~dpotter/howto/daemonize)
  - [Wikipedia - init](https://en.wikipedia.org/wiki/Init)
  - [Wikipedia - Inetd](https://en.wikipedia.org/wiki/Inetd)
  - [Wikipedia - Xinetd](https://en.wikipedia.org/wiki/Xinetd)
  - [Wikipedia - Cron](https://en.wikipedia.org/wiki/Cron)
  - [Wikipedia - at (Unix)](https://en.wikipedia.org/wiki/At_(Unix))
  - [Wikipedia - Upstart](https://en.wikipedia.org/wiki/Upstart)
  - [Ubuntu Bootup Howto](https://help.ubuntu.com/community/UbuntuBootupHowto)
  - [Wikipedia - Watchdog timer](https://en.wikipedia.org/wiki/Watchdog_timer)