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
* __Interest:__ @honkfestival @fogus @gigasquid

### Inside Onyx: The Masterless Design

* __Hosted by:__ Michael Drogalis & Lucas Bradstreet
* __Description:__ [Onyx](https://github.com/onyx-platform/onyx) is a new high performance, fault tolerant, distributed data processing platform for Clojure - but there's a twist! Nearly unique in its area, Onyx sports a fully masterless architecture. In this unsession, we'll explain the underlying principles that allow Onyx to expose primitives for cluster broadcast, log subscription, failure detection, and load rebalancing. If time allows, we'll talk about how we leverage this design for its purity to easily generatively test much of the coordindation-related code.
* __Interest:__ 

### Q&A: Transitioning from JS to Elm in Production

* __Hosted by:__ [Richard Feldman](https://twitter.com/rtfeldman)
* __Description:__ We've been using [the Elm programming language](http://elm-lang.org/) in production for months at [NoRedInk](https://www.noredink.com). Students answer millions of questions per day on our site, and when we introduced Elm our team had only one experienced functional programmer, yet we managed to gently incorporate it to our code base and reap the benefits of its phenomenal design.

  If that sounds good to you, but you have questions about how your team could do the same, or if [the Saturday talk](http://www.thestrangeloop.com/2015/make-the-back-end-team-jealous-elm-in-production.html) piqued your interest and you'd like to know more, or even if you're just wondering what it's like to use a pure functional programming language with immutability everywhere, no side effects anywhere, and 100% type inference in a large-scale production setting...then by all means, please drop in!

  This unsession will be all about answering your specific questions in as much depth as possible.
* __Interest__: @robertjlooby @kai3x5 @seancorfield
