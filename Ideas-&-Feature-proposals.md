A list of ideas for new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/), a Python package for efficient, large-scale topic modeling.

Gensim streamed interface => large datasets (larger than RAM, potentially infinite streams of data). Means stringent requirements on online learning and top performance.

If you'd like to work on any of these, get in touch on the [gensim mailing list](https://groups.google.com/forum/#!forum/gensim).

---

## Integrate a fast k-NN library

**Background**: FIXME * maybe replace the compute-all-then-only-return-top10 algorithm with something more sophisticated... if it actually improves performance

**To do**: Integrate a fast k-NN library, to supplement the large scale similarity retrieval already in gensim.

Follow the Wikipedia retrieval benchmarks at http://radimrehurek.com/2014/01/performance-shootout-of-nearest-neighbours-querying/ .

Implement classes that follow the `Similarity` API, but use [NearPy](http://nearpy.io/), [kgraph](http://www.kgraph.org/) or [ANNoy](https://github.com/spotify/annoy).

Ideally this wraps an existing dedicated, fast, robust library; creating a **good** and scalable kNN library is a non-trivial task. Most academic implementations don't fit the bill; see the summary at http://radimrehurek.com/2013/12/performance-shootout-of-nearest-neighbours-contestants/#survivors

**Resources**: Developers of all the packages mentioned above are responsive, aware of gensim and open to improvements/feedback. Gensim contains a super fast, linear scan for similarity search, which serves as a baseline for any benchmarking and as API reference.

[Github ticket #51](https://github.com/piskvorky/gensim/issues/51) has some theoretical pointers; the benchmark on Wikipedia data has practical code and an ecosystem summary.

## Distributed computing

**Background**: Gensim contains distributed implementations of several algorithms. The implementation uses Pyro for network communication and is fairly low-level.

**To do**: Investigate + integrate one of the higher level frameworks for distributed computation, so that gensim can plug into them without reinventing the wheel. The solution **must support online computation** (data coming as a non-repeatable stream); batch processing is not enough.

**Resources**: FIXME

## Sanity checks

**Background**: Gensim newbs sometimes mistakenly pass documents where a whole corpus is assumed. Or pass strings where a list of tokens is assumed etc.

This results in runtime errors, which confuses novices. Even worse, where gensim expects a sequence (~list of tokens) and user passes a string, there is no error (string is also an iterable) but the individual string letters are silently treated whole tokens, leading to unexpected results...

**To do**: Collect/survey common newbie errors and then implement sanity checks that catch them early. This could be a method/set of methods that accept an object and check whether it's really a streamed corpus, whether it's empty, contains strange ids, ids in right order, strange feature weights... In case there's anything fishy, log a warning.

**Resources**: `utils.is_corpus()` checks whether the input is a corpus, without destroying the data, in case the content is streamed and non-repeatable. Can serve as a starting point template.


## Distributed similarity queries

**Background**: gensim implements fast routines for similarity retrieval ("give me documents similar to this one, using Latent Semantic Analysis"). The routines can make use of multiple cores (using BLAS), but not multiple machines. For large datasets, it is desirable to store the shard in a distributed manner, across a cluster of computers. During querying, collect and merge results from all shards.

**To do**: FIXME.

**Resources**: 

## Port to Python3

**Background**: Gensim was born as a Python2 package, using NumPy and SciPy for low-level computations. Both these libraries now support Python3, so there's no reason why gensim shouldn't work in Python3 too.

**To do**: Create a codebase that works in both Python2 and Python3, transparently. This must be implemented in a way that enables developers to make changes in a single place to affect both py2 and py3; editing two separate code bases simultaneously is not acceptable. Use Unicode internally, everywhere, including classes that expect utf8 on input right now for memory reasons.

**Resources** Lars Buitnick already started with the port, using the [six](https://pypi.python.org/pypi/six) library for dual-base compatibility. Finish the port, including tests.

There's a py3 port (but py3 only, no py2 compatibility) of gensim on github by Parikshit Samant: https://github.com/samantp/gensimPy3 . This port is "py3k only" and is already out of date.

Gensim github [ticket #122](https://github.com/piskvorky/gensim/issues/122)

## Visualization

TODO

* new visualization package; design interfaces based on a gensim user survey
  * pie charts for LDA topic visualization
  * document-document similarity visualizations etc.

## Online NNMF

TODO

##  Supervised LDA

TODO

##  Explicit Semantic Analysis

TODO
