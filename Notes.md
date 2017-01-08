While waiting to have a nice blog hosted on redtamarin.com  
here some talks and notes about what's going on.

Some Posts
----------

  - [2017 Going Rogue](https://discuss.as3lang.org/t/2017-going-rogue/577)
  - [2016 A New Beginning](2016-02-07_2016_a_new_beginning)
  - [2015 Year in Review](2015-12-23_2015_year_in_review)


Current Plan
------------

Not really a Roadmap but a little idea of what's going on.

  - Since January 2016 we moved Redtamarin in **production**  
    this means we will now produce updates on a more regular basis,  
    we started with the release of the [redtamarin-sdk 0.4.1](https://github.com/Corsaair/redtamarin/releases/tag/0.4.1).
  - The ~~C/C++ sources code are not regularly updated~~ because  
    it was time to [Eat our own dog food](https://en.wikipedia.org/wiki/Eating_your_own_dog_food)
  - As described in the main page [status](https://github.com/Corsaair/redtamarin#status)  
    I'm building things with it, eg. I work on a subject, make a prototype,  
    reflect on it then iterate and implement stuff, rinse and repeat
  - The main focus has been put on server-side development  
    basically running as CGI under Apache  
    and building AS3 libraries for that purpose
  - Another focus is on command-line tools  
    and server-side administration/maintenance
  - Last focus is on building and documenting better  
    for a long time I was using Virtual Machines  
    now I'm moving to real hardware machines

**TODO:**
  - republish `redtamarin.com` etc.  
    with AS3 sources
  - ~~document hardware setup~~
    - ~~document Windows setup~~
    - ~~document Mac OS X setup~~
    - ~~document Linux Ubuntu setup~~
  - build `as3lang.org` community web site
    - focus on security
    - authentification / login -> SSL/TLS
    - user sessions server-side
    - news, blog, forum? etc.
    - let people publish their project, their news, etc.
  - build `as3distro` as a cli tool and REST API
  - ~~improve the SDK~~  
    ~~the file/directory structure need to change~~  
    ~~it will be similar to other lang distribution~~  
    ~~and follow the [Filesystem Hierarchy Standard (FHS)](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)~~  
    ~~under Windows: hard dependency on Cygwin ?~~  
    see [Redtamarin Packaging](RedtamarinPackaging)  
    and [Redtamarin Releases](RedtamarinReleases)  
    and [Install the Redtamarin SDK](InstallRedtamarinSDK)
  - how to build and distribute an executable
  - how to build daemon/service
    - need to be able to capture signals
    - need to test with upstart etc. under Linux
    - need to test with launchd under mac OS X
    - need to test services API under Windows
  - how to build socket server
    - strangely a socket loop is very similar to an event loop
    - need to be able to transfer AMF messages (eg. support types)