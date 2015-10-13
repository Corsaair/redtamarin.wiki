How to organise a Redtamarin project
====================================

When you work on Flash or AIR projects you can have many different workflow, many ways of doing things.

Here I present and explain one workflow that "works for me".

**Warning**
> If you approach a Redtamarin project as something where you just need to click on a button inside an IDE, so everything is done automatically for you, you will probably get frustrated to not say enter a "world of hurt".

Prerequisites
- know how to set environment variables on your operating system  
  see [Wikipedia Environment variable](https://en.wikipedia.org/wiki/Environment_variable)
- be familiar with the command-line on your operating system  
  eg. know how to open a prompt / console/ terminal and enter commands into it  
  see [Wikipedia System console](https://en.wikipedia.org/wiki/System_console)  
  see [Wikipedia Command-line interface](https://en.wikipedia.org/wiki/Command-line_interface)  
- have the Redtamarin SDK installed


Project Structure
-----------------

```bash
[root] of your project
   |_ build.as3
   |_ redbean.cfg
   |_ src
       |_ myprogram.as
       |_ includes.as
       |_ MyMainApp.as
       |_ test
            |_ MyClass.as
            |_ OtherClass.as
```

TODO