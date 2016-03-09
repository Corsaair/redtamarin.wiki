How To Contribute
=================

You don't need to be an expert dev to contribute, here a list of tasks where you could contribute and help us tremendously.


Testing
-------

For example, just downloading and installing one of the [deb packages in our releases](https://github.com/Corsaair/redtamarin/releases), and let us know it works (or doesn't).

It's very easy, you just need a bit of time and open an issue to tell us for example
"hey I tested the the install of `redtamarin-sdk_0.4.1_win32.deb` on My Windows 7 32-bit and it worked"

Ideally, the more you can tell us about the system: OS version, CPU speed, amount of RAM, etc. the better.

TODO (post a small script to test and diagnostic an install)


Documenting
-----------

TODO


More Stuf
---------

TODO

### Working on Improving AVM2 itself

Please consult [Mozilla Bugzilla for Tamarin](https://bugzilla.mozilla.org/describecomponents.cgi?product=Tamarin).

Even if we are working with the AVM2 code base, we are mainly adding native API.

Our goal is to stay compatible with Flash Player and AIR and ActionScript 3.0 in general.

Some of the Bugzilla Tamarin bugs could have been already patched privately by Adobe,
in order to stay compatible with their closed source runtimes (Flash Player and AIR)
we may need to go into those reported bugs in Bugzilla and apply our own fixes and patches.

Here some examples:  
[Bug 475438 - flash.utils.getQualifiedClassName is missing](https://bugzilla.mozilla.org/show_bug.cgi?id=475438)  
we already implemented this in [getQualifiedClassName.as](https://github.com/Corsaair/redtamarin/blob/master/src/as3/flash/utils/getQualifiedClassName.as)

good to note is one comment
> anything in the flash.* namespace doesn't belong in the avmplus/core area

for that Redtamarin have a different opinion and direction

[Bug 775260 - debug condition/mutex calls are too verbose, should disable DEBUG_CONDITION_MUTEX](https://bugzilla.mozilla.org/show_bug.cgi?id=775260)  
this is also a "bug" or something we would like to change for Redtamarin


In any cases, the general approach would be

  - first, confirm the bug  
    is it still valid/applicable in Redtamarin code base?
  - second, replicate the bug  
    essential for testing and fixing
  - Create an issue  
    refer to the bugzilla bug number and link  
    provide comments/plans/explanations/etc.
  - after discussion  
    either provide a pull request or patch

Reporting Errors
----------------

No project is perfect, bugs happen.

But the classic "it does not work" comment is kind of useless to us, we do need more details.

### Which compiler did you use?

Is it ASC, MXMLC ? something else ?

and if so, from which SDK ? the redtamarin-sdk? the Flex SDK? which version?

We need to know this kind of details to be able to replicate the bug.

### Which source code?

If you try to execute some AS3 and it dos not work, we also need the code.

You don't have to provide the whole source code of your program but you will have to at least isolate and show us the part that is generating the error.

Again, we need to be able to replicate the bug in the same condition you experienced it.

### Give us as much details as possible

Your operating system, the version, the architecture, etc.

Did it happen while running `as3shebang`, `redtamarin`, a projector, or one of the `redshell` ?


Pull Requests
-------------

or Submitting Patches.

Our main repository is under Subversion, and we use Github as a mirror.

But we made it in such a way that we can take in Github pull requests.

If you can not submit a pull request we will also accept a diff file submitted as an attachment of an issue.

There are small and big patches, in all cases we need to be able to test them before integrating them.

If you did not communicate with us, if your patch is too big and coming out of the blue, it is unlikely we will integrate it.

If you don't communicate, you may spend a lot of time working on a patch that will be rejected because it does not align with what is planed for Redtamarin.

For example:  
you may find it cool to do GUI rendering under OpenGL and so submit a patch to do that.  
We will not be able to accept such patch as it is not Redtamarin goal to do GUI rendering.

If your patch is too big, meaning you worked on it in isolation and ended up adding/updating/deleting a lot of files from Redtamarin.

Even if your patch could be a great contribution, if you drop it on us out of the blue we could simply reject it as it is way too big to review.

For example:  
you may want to add support for another platform like Solaris.  
And so you work on porting all the VMPI during the next 6 months without communicating with us about your plans.  
If you do that, it is almost guaranteed your big patch will be rejected.

Please do favour communication and as much as possible small iterations.