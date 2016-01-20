Programming With ActionScript 3.0
=================================

One of the greatest motivation behind the Redtamarin project is to be able to write code in ActionScript 3.0 (AS3) and execute it in some area it was not meant to or considered impossible or even maybe useless.

We simply love AS3 :).

> I would describe it as a good balanced hybrid language  
> which can go from quick dirty scripts of few dozen lines  
> to full blown type-safe structured programs of thousands.  
> [@zwetan](https://twitter.com/zwetan)

But let's face it, no language or platform is perfect,
still here some great advantages of ActionScript 3.0
  - The language itself is open-source in that its [specification is offered free of charge](http://help.adobe.com/livedocs/specs/actionscript/3/wwhelp/wwhimpl/js/html/wwhelp.htm).
  - The language compilers (ASC, MXMLC) are open-source part of [Apache Flex](https://en.wikipedia.org/wiki/Apache_Flex).
  - The ActionScript Virtual Machine (AMV2) has been open-sourced,  
    see project [Tamarin](https://en.wikipedia.org/wiki/Tamarin_(software)), the very reason Redtamarin exists.
  - [Apache Flex SDK](http://flex.apache.org/) open-source
  - [Adobe AIR SDK](http://www.adobe.com/devnet/air/air-sdk-download.html) free
  - Developers have worked with the language for at least a decade (released in 2006).
  - Numerous commercial and open-source projects/libraries have been developed with AS3.
  - Numerous tools and other IDE support ActionScript 3.0 out of the box.

But to us the killer feature is the combination of **AS3 + AVM2**  
a great language that run in a great virtual machine.




History
-------

In the [ActionScript 3.0 overview]() by Gary Grossman and Emmy Huang, we can read the following

> ActionScript 3.0 is a powerful, object-oriented programming language that
> signifies an important step in the evolution of the capabilities of the
> Flash Player runtime. The motivation driving ActionScript 3.0 is to create
> a language ideally suited for rapidly building rich Internet applications,
> which have become an essential part of the web experience.
> 
> Earlier versions of ActionScript offered the power and flexibility required
> for creating truly engaging online experiences. ActionScript 3.0 now further
> advances the language, providing superb performance and ease of development
> to facilitate highly complex applications, large datasets, and object-oriented,
> reusable code bases. With ActionScript 3.0, developers can achieve excellent
> productivity and performance with content and applications that target Flash Player.
> 
> ActionScript 3.0 is based on ECMAScript, the international standardized
> programming language for scripting. ActionScript 3.0 is compliant with the
> ECMAScript Language Specification, Third Edition (ECMA-262). It also contains
> functionality based on ongoing work on ECMAScript Edition 4, occurring within
> the ECMA standards body.
> 
> ActionScript is executed by the ActionScript Virtual Machine (AVM) built into
> the Flash Player. AVM1, the virtual machine used to execute legacy ActionScript code,
> powers Flash Player today and makes possible a wide range of interactive media and
> rich Internet applications.
> 
> However, developers have started to push AVM1 to its limits; their project requirements
> now demand a major breakthrough. ActionScript 3.0 introduces a new highly optimized
> ActionScript Virtual Machine, AVM2, which dramatically exceeds the performance possible
> with AVM1. As a result, ActionScript 3.0 code executes up to 10 times faster than
> legacy ActionScript code.
> 
> The new AVM2 virtual machine is available in Flash Player 9, and will be the primary
> virtual machine for ActionScript execution going forward. The older AVM1 will continue
> to be supported by Flash Player for backwards compatibility with existing and legacy content.


Editors and Tools
-----------------

A list of known editors and other IDE supporting the ActionScript 3.0 language
  - [Adobe Flash Builder](http://www.adobe.com/products/flash-builder-family.html) (formerly "Flex Builder")  
    commercial  
    Windows / Mac OS X
  - [Adobe Flash Professional CS](https://helpx.adobe.com/x-productkb/policy-pricing/cs6-product-downloads.html) 3 / 4 / 5 / 6  
    commercial  
    Windows / Mac OS X
  - [Adobe Flash Professional CC](http://www.adobe.com/products/flash.html)  
    commercial  
    Windows / Mac OS X
  - [Flash Develop](http://www.flashdevelop.org/)  
    free / open-source  
    Windows
  - [FDT](http://fdt.powerflasher.com/) (based on Eclipse)  
    free / commercial  
    Windows / Mac OS X
  - [Intellij IDEA](https://www.jetbrains.com/idea/)  
    free / commercial  
    Windows / Mac OS X
  - [Sublime Text](http://www.sublimetext.com/)  
    [Sublime Text 2 Package for ActionScript 3 Development](https://packagecontrol.io/packages/ActionScript%203)  
    free (nagscreen( /commercial  
    Windows / Mac OS X / Linux
  - [Brackets](http://brackets.io/)  
    [bracket-as ActionScript Extension](http://brackets.dnbard.com/extension/helmutgranda.brackets-as)  
    free / open-source  
    Windows / Mac OS X / Linux
  - [Atom](https://atom.io/)  
    free / open-source  
    Windows / Mac OS X / Linux
  - [Visual Studio Code](https://www.visualstudio.com/products/code-vs.aspx)  
    [ActionScript 3.0 for Visual Code](http://www.yopsolo.fr/wp/2015/12/22/actionscript-3-for-visual-code/)  
    free / commercial  
    Windows / Mac OS X / Linux

But really any code editor would do as most of them support at least the ActionScript 3.0 syntax highlighting or can be customised to add it (or an extension/addon already exists), in fact we use often use [nano](http://www.nano-editor.org/) to edit [AS3 on the command-line](https://twitter.com/zwetan/status/586580395107418112).

Tools
  - [Adobe Scout CC](https://creative.adobe.com/products/scout)  
    free (if subscription)  
    Windows / Mac OS X
  - [hxScout](http://hxscout.com/)  
    free  
    Windows / Mac OS X / Linux
  - [Haxe Telemetry Generator for hxScout](https://github.com/jcward/hxtelemetry)  
    open-source  
    Windows / Mac OS X / Linux


Resources
---------

  - [ActionScript 3.0 Language Specification](http://help.adobe.com/livedocs/specs/actionscript/3/wwhelp/wwhimpl/js/html/wwhelp.htm)
  - [ActionScript 3.0 overview](http://www.adobe.com/devnet/actionscript/articles/actionscript3_overview.html)
  - [ActionScript Virtual Machine 2 (AVM2) Overview](https://www.adobe.com/content/dam/Adobe/en/devnet/actionscript/articles/avm2overview.pdf) (PDF)
  - [Tips for learning ActionScript 3.0](http://www.adobe.com/devnet/archive/actionscript/articles/actionscript_tips.html)
  - [AS3 language 101 for C/C++ coders](http://blogs.adobe.com/kiwi/2006/05/as3_language_101_for_cc_coders.html)
  - [AS3 programming 101 for C/C++ coders](http://blogs.adobe.com/kiwi/2006/05/as3_programming_101_for_cc_cod_1.html)
  - [What Tamarin means to developers](http://www.adobe.com/devnet/logged_in/ehuang_tamarin.html)