Redtamarin Version
==================

Since the v0.4 branch we changed the way redtamarin is versioned, here all the details.

History
-------

Here, as an example, how you would version with subversion  
`version = major . minor . build . revision`
where `major.minor` is the version of your program  
`build` indicate a fix or patch  
and `revision` is the revision number of subversion

The above was not working for us for different reasons
  - `revision` works only with subversion, not others like `hg`, `git`, etc.
  - it's pretty hard to embed the "right" revision in the final executable
  - we needed to be able to iterate a lot (eg. produce a lot of versions)  
    without "exploding" the version number `major.minor`

So we decided to use **version tagging**  
`version = major . minor . (serie | cycle | build)`  
where `major.minor` is the version of the program  
followed by a tag eg. `(serie | cycle | build)`  
where `serie` is a single digit from `0` to `9`  
`cycle` a letter from `A` to `Z`  
and `build` is a triple digit from `000` to `999`

With that we had few releases
  - our old version was `0.3.2`  
    so we decided to start from `0.4`  
    and `R` for redtamarin as the `cycle`
  - `0.4.1R000`  
    900+ iterations
  - `0.4.1S540`  
    new cycle, 500+ iterations
  - `0.4.1T000`  
    new cycle
  - `0.4.1T174`  
    170+ iterations

This version tagging, inspired by [Apple iOS version build](https://en.wikipedia.org/wiki/IOS_version_history#Current_versions),
was working but we made a little mistake and now we need to correct it.

Now, we use a mix of [semantic versioning](http://semver.org/) and version tagging.

Semantic versioning works this way  
`version = major . minor . patch`  
with `major` version when you make incompatible API changes  
`minor` version when you add functionality in a backwards-compatible manner  
and `patch` version when you make backwards-compatible bug fixes

Our mistake was to forget to use a `patch` version, but not really to follow semantic versioning,
our problem is related to binary distribution.

We want to distribute debian packages eg. `.deb`  
this will not work `redtamarin-0.4.1T174.deb`  
we need something like `redtamarin-0.4.1.deb`


Our Version
-----------

Our versioning is now the following  
`version = major . minor . patch . (serie | cycle | build)`  
with `major . minor . patch` using the semantic versioning  
and `(serie | cycle | build)` using version tagging


But we will not completely follow semantic versioning
because our `major` version is `0` which means
we are still deciding on core design of the API
and other behaviours, and for that we still need to iterate a lot.

When redtamarin will reach **v1.0.0** we will then fully apply semantic versioning.


Codename
--------

Not a big formula yet
  - while our `major` version is `0`
  - each `minor` version
  - have a `codename`
  - `0.4` starts with letter `A`

| version | tag   | codename           | release date |
|---------|-------|--------------------|--------------|
| 0.1     | N/A   | N/A                | Aug 2008     |
| 0.2     | N/A   | N/A                | Jan 2009     |
| 0.2.5   | N/A   | N/A                | Jan 2009     |
| 0.2.6   | N/A   | N/A                | N/A          |
| 0.2.7   | N/A   | N/A                | N/A          |
| 0.2.8   | N/A   | N/A                | N/A          |
| 0.2.9   | N/A   | N/A                | N/A          |
| 0.3.0   | N/A   | Infectious Grooves | Feb 2011     |
| 0.3.1   | N/A   | N/A                | May 2011     |
| 0.3.2   | N/A   | N/A                | Oct 2011     |
| 0.4.0   | 1R000 | Akihabara          | N/A          |
| 0.4.0   | 1S540 | Akihabara          | N/A          |
| 0.4.0   | 1T000 | Akihabara          | N/A          |
| 0.4.0   | 1T174 | Akihabara          | Oct 2014     |
| 0.4.1   | 1T176 | Akihabara          | Jan 2016     |