This wiki page is for suggestions for Strange Loop 2015 "Unsessions". We work hard at Strange Loop to put on a great program but sometimes there are topics that just don't make it to the schedule. During the conference we'll have several rooms reserved for sessions planned by YOU.

* When: Friday Sept 25th, 7-10 pm (in 60 min slots)
* Where: Union Station DoubleTree
* Equipment: A projector and mic will be available in each of the provided rooms. You supply the brainssss.

### Title  (**TEMPLATE - copy this**)

* __Hosted by:__ name_or_twitterid
* __Description:__ description
* __Interest:__ name_or_twitterid, ...

## Unsession proposals

### Everything old is new again: Quoted Domain Specific Languages

* __Hosted by:__ Philip Wadler
* __Description:__ We describe a new approach to domain specific languages (DSLs), called Quoted DSLs (QDSLs), that resurrects two old ideas: quotation, from McCarthy's Lisp of 1960, and the subformula property, from Gentzen's natural deduction of 1935. Quoted terms allow the DSL to share the syntax and type system of the host language. Normalising quoted terms ensures the subformula property, which guarantees that one can use higher-order types in the source while guaranteeing first-order types in the target, and enables using types to guide fusion. We test our ideas by improving language-integrated query for F#, and by re-implementing the signal-processing language Feldspar in Haskell.
* Language-integrated query is receiving renewed attention, in part because of its support through Microsoft's LINQ framework. Our reimplementation supports abstraction over values and predicates, composition of queries, dynamic generation of queries, and queries with nested intermediate data. Higher-order features prove useful even for constructing first-order queries. We prove that normalisation always succeeds in translating any query of flat relation type to SQL. We present experimental results confirming our technique works, even in situations where Microsoft's LINQ framework either fails to produce an SQL query or, in one case, produces an avalanche of SQL queries.
* The talk is based on material in the two papers below. 1. [A practical theory of language-integrated query. ICFP 2013.](http://homepages.inf.ed.ac.uk/wadler/topics/recent.html#essence-of-linq)  2. [Everything old is new again. Draft paper.](http://homepages.inf.ed.ac.uk/wadler/topics/recent.html#qdsl)
* __Interest:__ @honkfestival @fogus @gigasquid @hby

### Inside Onyx: The Masterless Design

* __Hosted by:__ Michael Drogalis & Lucas Bradstreet
* __Description:__ [Onyx](https://github.com/onyx-platform/onyx) is a new high performance, fault tolerant, distributed data processing platform for Clojure - but there's a twist! Nearly unique in its area, Onyx sports a fully masterless architecture. In this unsession, we'll explain the underlying principles that allow Onyx to expose primitives for cluster broadcast, log subscription, failure detection, and load rebalancing. If time allows, we'll talk about how we leverage this design for its purity to easily generatively test much of the coordindation-related code.
* __Interest:__ @hby

### Q&A: Transitioning from JS to Elm in Production

* __Hosted by:__ [Richard Feldman](https://twitter.com/rtfeldman)
* __Description:__ We've been using [the Elm programming language](http://elm-lang.org/) in production for months at [NoRedInk](https://www.noredink.com). Students answer millions of questions per day on our site, and when we introduced Elm our team had only one experienced functional programmer, yet we managed to gently incorporate it to our code base and reap the benefits of its phenomenal design.

  If that sounds good to you, but you have questions about how your team could do the same, or if [the Saturday talk](http://www.thestrangeloop.com/2015/make-the-back-end-team-jealous-elm-in-production.html) piqued your interest and you'd like to know more, or even if you're just wondering what it's like to use a pure functional programming language with immutability everywhere, no side effects anywhere, and 100% type inference in a large-scale production setting...then by all means, please drop in!

  This unsession will be all about answering your specific questions in as much depth as possible.
* __Interest__: @robertjlooby @kai3x5 @seancorfield @NewDocument2

### Continuous Delivery and Dependency Management walk into a bar...

* __Hosted by:__ [@pslusarz](https://twitter.com/pslusarz)
* __Description:__ This talk comes from my personal frustration with [Continuous Delivery](http://continuousdelivery.com/) book's superficial treatment of dependency management and the fact that 5 years later no tool exists which would allow us to manage continuous integration (and delivery) of software dependencies. As soon as we allow modules (or services) into our architecture, they form dependency graphs, and propagating breaking and non-breaking changes in those graphs is a difficult problem. A few months ago I sat down to write a dependency integrator for my company's jars (Java's binary libraries), thinking I'd be done in a week. It did not happen, but I learned a few things. If your dependency graph looks like this, you may want to partake in this sharing of practical (and theoretical) advice on how to manage it.

![Real world dependencies](http://4.bp.blogspot.com/-BRc2-tCLy5o/VdDlyoX58VI/AAAAAAAAAIA/97772txbh7k/s580/dependencies-with-failures-compact.png)

Need more? Here's [some code](https://github.com/pslusarz/dependency-integrator) and a couple of blog posts: [1](http://10kftcode.blogspot.com/2015/08/advanced-dependency-management-part-1.html), [2](http://10kftcode.blogspot.com/2015/08/measuring-staleness-advanced-dependency.html).

* __Interest__: @MichaelDrogalis