This wiki page is for suggestions for Strange Loop 2015 "Unsessions". We work hard at Strange Loop to put on a great program but sometimes there are topics that just don't make it to the schedule. During the conference we'll have several rooms reserved for sessions planned by YOU.

* When: Friday Sept 25th, 7-10 pm (in 60 min slots)
* Where: Union Station DoubleTree
* Equipment: A projector will be available in each of the provided rooms. You supply the brainssss.

**Unsessions have been scheduled. If you would like to add an additional unsession, please add your proposal to the end of the page and contact info@thestrangeloop.com.**



## Unsession proposals

<a name="dsl"/>
### Everything old is new again: Quoted Domain Specific Languages

* __Scheduled:__ NY Central, 7 pm
* __Hosted by:__ Philip Wadler
* __Description:__ We describe a new approach to domain specific languages (DSLs), called Quoted DSLs (QDSLs), that resurrects two old ideas: quotation, from McCarthy's Lisp of 1960, and the subformula property, from Gentzen's natural deduction of 1935. Quoted terms allow the DSL to share the syntax and type system of the host language. Normalising quoted terms ensures the subformula property, which guarantees that one can use higher-order types in the source while guaranteeing first-order types in the target, and enables using types to guide fusion. We test our ideas by improving language-integrated query for F#, and by re-implementing the signal-processing language Feldspar in Haskell.
* Language-integrated query is receiving renewed attention, in part because of its support through Microsoft's LINQ framework. Our reimplementation supports abstraction over values and predicates, composition of queries, dynamic generation of queries, and queries with nested intermediate data. Higher-order features prove useful even for constructing first-order queries. We prove that normalisation always succeeds in translating any query of flat relation type to SQL. We present experimental results confirming our technique works, even in situations where Microsoft's LINQ framework either fails to produce an SQL query or, in one case, produces an avalanche of SQL queries.
* The talk is based on material in the two papers below. 1. [A practical theory of language-integrated query. ICFP 2013.](http://homepages.inf.ed.ac.uk/wadler/topics/recent.html#essence-of-linq)  2. [Everything old is new again. Draft paper.](http://homepages.inf.ed.ac.uk/wadler/topics/recent.html#qdsl)
* __Interest:__ @honkfestival @fogus @gigasquid @hby @rachelreese @dyokomizo @queertypes @ajhager @MikeMKH @DarrenN @silentbicycle @marcsaegesser @manderson202 @stephenpiment @coasting

<a name="elm"/>
### Q&A: Transitioning from JS to Elm in Production

* __Scheduled:__ IL Central, 7 pm
* __Hosted by:__ [Richard Feldman](https://twitter.com/rtfeldman)
* __Description:__ We've been using [the Elm programming language](http://elm-lang.org/) in production for months at [NoRedInk](https://www.noredink.com). Students answer millions of questions per day on our site, and when we introduced Elm our team had only one experienced functional programmer, yet we managed to gently incorporate it to our code base and reap the benefits of its phenomenal design.

  If that sounds good to you, but you have questions about how your team could do the same, or if [the Saturday talk](http://www.thestrangeloop.com/2015/make-the-back-end-team-jealous-elm-in-production.html) piqued your interest and you'd like to know more, or even if you're just wondering what it's like to use a pure functional programming language with immutability everywhere, no side effects anywhere, and 100% type inference in a large-scale production setting...then by all means, please drop in!

  This unsession will be all about answering your specific questions in as much depth as possible.
* __Interest__: @robertjlooby @kai3x5 @seancorfield @NewDocument2 @queertypes @ajhager @DarrenN @ggarnier @honkfestival @elowing

<a name="continuous"/>
### Continuous Delivery and Dependency Management walk into a bar...

* __Scheduled:__ IL Central, 8 pm
* __Hosted by:__ [@pslusarz](https://twitter.com/pslusarz)
* __Description:__ This talk comes from my personal frustration with [Continuous Delivery](http://continuousdelivery.com/) book's superficial treatment of dependency management and the fact that 5 years later no tool exists which would allow us to manage continuous integration (and delivery) of software dependencies. As soon as we allow modules (or services) into our architecture, they form dependency graphs, and propagating breaking and non-breaking changes in those graphs is a difficult problem. A few months ago I sat down to write a dependency integrator for my company's jars (Java's binary libraries), thinking I'd be done in a week. It did not happen, but I learned a few things. If your dependency graph looks like this, you may want to partake in this sharing of practical (and theoretical) advice on how to manage it.

![Real world dependencies](http://4.bp.blogspot.com/-BRc2-tCLy5o/VdDlyoX58VI/AAAAAAAAAIA/97772txbh7k/s580/dependencies-with-failures-compact.png)

Need more? Here's [some code](https://github.com/pslusarz/dependency-integrator) and a couple of blog posts: [1](http://10kftcode.blogspot.com/2015/08/advanced-dependency-management-part-1.html), [2](http://10kftcode.blogspot.com/2015/08/measuring-staleness-advanced-dependency.html).

* __Interest__: @MichaelDrogalis @glenjamin @benschumacher @ggarnier @manderson202 @rcasto @duncanmak @seancorfield @brentvukmer @elowing @coasting

<a name="types"/>
### History and Philosophy of Types

* __Scheduled:__ NY Central, 8 pm
* __Hosted by:__ Tomas Petricek ([@tomaspetricek](http://twitter.com/tomaspertricek))
* __Description:__ What are types? We can try to answer this question with a formal definition. But there are numerous incompatible definitions and they fail to capture important aspects of what types actually *are* - how are they used in practice, how we talk about them and how we think about them. Why we often cannot even find a common language when talking about types? 

  To think about these questions, we need to step outside of the neat world of mathematics. My proposal is to seek the bigger picture through history and philosophy of science. I'll introduce the history of types and explore how different people in different times thought about types over the last 100 years. Then, I'm going to discuss a number of theories from philosophy of science that explain some of the interesting historical developments, incompatibilities and changes in meaning. 

   Expect a (hopefully!) lively discussion involving the most famous works on types in mathematics and computer science (including Bertrand Russell's "Principia Mathematica" and Alonzo Church's simple theory of types), but also amazing ideas from philosophy (like Imre Lakatos's theory of research programmes and Paul Feyerabend's epistemological anarchism).

   Looking at philosophy of science also helps us understand why there are so many misunderstandings and why answering the question "what are types?" is difficult. It turns out that this is normal and even necessary thing in science. In fact, as historical evidence suggests, having a clear and precise formal definitions can _"hamper the growth of knowledge"_ (Lakatos) and _"deflect the course of investigation into narrow channels of things already understood"_ (Feyerabend).

   (This unsession proposal is partly based on my two essays - [Against the definition of 'type'](http://tomasp.net/blog/2015/against-types) and [What can programming language research learn from the philosophy of science?](http://tomasp.net/blog/2014/philosophy-pl/); I would like to share some my initial thoughts on the topic and leave plenty of time for discussion.)

* __Interest:__ @rachelreese @dyokomizo @queertypes @geoffjentry @MikeMKH @hypotext @marcsaegesser @honkfestival @chris_saunders @manderson202 @duncanmak @coasting @fogus @brentvukmer

<a name="go"/>
### Building Large Systems with Go

* __Scheduled:__ IL Central, 9 pm
* __Hosted by:__ [Mark Mandel](https://twitter.com/neurotic)
* __Description:__ Go has exploded in its usage across companies as well as open source projects. We’re seeing it being used actively by Docker, Dropbox, CoreOS, CloudFlare, SendGrid and of course Google.  It clearly has a place for building large scale, distributed systems.  

    That being said, it is such a relatively new language, that not many core best practices have managed to permeate the Go ecosystem and it can be challenging to work out the “best way” to develop your next large (or even small) scale application in Go.

    To get things started, we’ll spend part of the session discussing successful techniques for building large scale distributed Go applications that I’ve personally found successful as well as those that can be found in the wild.  The other part will be open to questions and discussion of approaches that other people wish to share with the room.

    Bring your experiences and opinions on what has worked for you, and what hasn’t, including:

    - Build Tools / Dependency Management (gb, wgo, godep, etc)
    - Communication mechanisms (json, protobuf, gob)
    - Application architectures (microservices vs monoliths)
    - Libs and Frameworks (Revel, Gorilla, Gin, Negroni, etc)
    - Hosting/Platforms (Cloud Platforms, Iaas vs Paas, Docker, etc)
    - Go core features (Interfaces, net.Context, net/http)
    - Code Organisation (few packages or many etc)

    Plenty of time for group deliberation and debate will be provided!

* __Interest:__ @ggarnier @seancorfield

<a name="livecoding"/>
### Live interactive coding Q & A

* __Scheduled:__ Jeffersonian, 8 pm
* __Hosted by:__ Bruce Hauman
* __Description:__ This session will be a follow up to my "Literate interactive coding: Devcards" session.

[Figwheel](https://github.com/bhauman/lein-figwheel) is a tool that I've written to eliminate the "reload" and "state manipulation" part of the "code", "reload", "manipulate state", and "verify" coding workflow that dominates web development today.

Hot reloading greatly increases feedback and flow while developing web UIs.  This is an absolutely necessary next step for developing in the browser. This can be done today and is being done by many ClojureScript developers who use [Figwheel](https://github.com/bhauman/lein-figwheel) and/or the ClojureScript REPL.  

But what comes next? There is still a glaring source of friction that hasn't been addressed.  **We all develop inside the environment of the main application.** This is amazingly constraining.  How likely are we to express our ideas when we are inside a house of cards?

The session will start with an example of live interactive coding and how it is done with [Figwheel](https://github.com/bhauman/lein-figwheel) and [Devcards](https://github.com/bhauman/devcards). After that I plan to open up to questions from the room.

* __Interest:__ @chance_russell_, @hby, @tcrawley, @duncanmak, @gigasquid, @brentvukmer, @nodename

<a name="substrates"/>
### Building Better Substrates for Computing

* __Scheduled:__ Jeffersonian, 7 pm
* __Hosted by:__ [Daniel Yokomizo](https://twitter.com/dyokomizo)

* __Description:__ A series of short presentations (5 min) and an open discussion on what are we thinking about when we ponder on how the current computing experience can be improved. Please add your presentation title/description below.
  * Programming the 2030 Computer, @dyokomizo
  * Information-Centric Computing, @briantrice (data management and analytics/viz background)
  * Programmable Notations, @briantrice (intro to @vito's [Atomy](http://vito.github.io/atomy/))
* __Interest:__ @duncanmak @briantrice

<a name="cap"/>
### CAP is broken, and it's time to replace it

* __Scheduled:__ NY Central, 9 pm
* __Hosted by:__ [Martin Kleppmann](https://twitter.com/martinkl)
* __Paper:__ “[A Critique of the CAP Theorem](http://arxiv.org/abs/1509.05393)”, [arXiv:1509.05393](http://arxiv.org/abs/1509.05393) [cs.DC]
* __Description:__ The CAP Theorem, as proposed by Brewer and formalized by Gilbert and Lynch, has been subject of much debate and confusion over the last few years. The confusion arises partly from the definitions of “consistency,” “availability” and “partition tolerance,” which are not as intuitive or precise as one might hope, and which are therefore prone to being misinterpreted. I will also argue that there are some formal problems with Gilbert and Lynch's proof which weaken the result. With so many problems, it is becoming doubtful whether CAP is still useful for reasoning about systems.
* The trade-off between consistency guarantees and tolerance of network faults is real, but we need better tools for reasoning about these trade-offs. In this session I will show some formal results from distributed systems theory that I have found useful: they focus the discussion on **latency** (which has been described as the “missing piece of the CAP theorem”). We'll then open up for discussion, and hopefully together we can work towards replacing CAP with something better: something more precise, more intuitive, and more relevant to practice.
* __Interest:__ @duncanmak @_utanapishtim @tyler_treat @seantallen @codeslinger @dyokomizo @gigasquid @tetriscode @mrallen1 @hpgrahsl @brentvukmer @stephenpiment @coasting @jaykreps


<a name="evolution"/>
### Artificial Evolution in Clojure

* __Scheduled:__ Jeffersonian, 9 pm
* __Hosted by:__ [Alan Shaw](https://twitter.com/nodename)
* __Description:__ Demonstration of the [Clevolution](https://github.com/nodename/clevolution) app and how it uses the underlying [Clisk](https://github.com/mikera/clisk) DSL, and how I've just scratched the surface of the principles that can be used to produce cool images.

The primary reference I use is Karl Sims' 1991 SIGGRAPH paper [Artificial Evolution for Computer Graphics](http://www.karlsims.com/papers/siggraph91.html), where he presents work on images, animations, etc., realized at Thinking Machines Corporation on the Connection Machine.

I would like to discuss directions for improving and extending the work. Hope to attract anyone who's done FP generative art.There are domains I'd love to explore, such as mathematical creatures, and who knows what else.

Also follow @tweegeemee on Twitter!

* __Interest:__ @cgore

<a name="common-lisp"/>
### The State of Modern Common Lisp

* __Scheduled:__ Frisco/Burlington, 7 pm
* __Hosted by:__ [Chris Carpenter](https://github.com/mordocai)
* __Description:__ Very informal discussion about the current state of the Common Lisp language and how it holds up against modern Lisps like Clojure and other modern languages such as Ruby, Python, Haskell, and Erlang.

I plan on this being very audience participation heavy as I am far from a Common Lisp expert, but I will be prepared with some statistics and my own perspective as someone currently learning the language.

I imagine a large part of this discussion will be the state of the community and hiring.

* __Interest:__ @kaarchie, @cgore, @briantrice, @statonjr

<a name="java8-lambdas" />
### An introduction to Java 8 Lambdas and Streams

* __Hosted by:__ Jeff Gardner
* __Description:__ An introduction to two new language features in Java 8, lambdas ands streams.  I will provide an overview of the new features along with some background on how you can leverage them as a developer.

The discussion will also examine some of the design decisions made to bring functional programming paradigms to the object-oriented Java language.

* __Interest:__