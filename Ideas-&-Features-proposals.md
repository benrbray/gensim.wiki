An unorganized heap of ideas and remarks. I'd like this to supercede `TODO.txt`.

* add word-word similarities (in addition to the document-document already in gensim)
* add GUI (web browser-based) to distributed computing -- manage active nodes, status, node load, failures, etc.
  * or better yet, integrate some **sane** higher-level framework for distrib. comp., **don't re-invent the wheel**
* more extensive unit testing
  * cover the fact that feature order shouldn't matter (e.g. svmlight corpus is broken at the moment and no test catches it)
* distributed similarity queries
* distributed dictionary, tfidf object, matrix index building.
* clean up Unicode vs. bytestring logic in `gensim`
  * probably use Unicode everywhere by default internally, and explicitly convert to byte where memory matters (Dictionary)
  * also check the `parsing` module by Stephan
* <strike>`mmap` similarity index files (or all disk-based matrices!), to facilitate distributing algos at process level on the same machine </strike> DONE
* maybe replace the compute-all-then-only-return-top10 algorithm with something more sophisticated... if it actually improves performance
  * see also issue #5 https://github.com/piskvorky/gensim/issues#issue/5
* new visualization package; design interfaces based on a gensim user survey
  * pie charts for LDA topic visualization
  * document-document similarity visualizations etc.
* remove `len()` calls from `(Sparse)MatrixSimilarity`, so that the corpus to be indexed can be a generator (once-only stream of documents)
* add chunking to transformations (same way it's now in similarity queries) = process more than one document per transformation, to speed things up.
* storage improvements:
  * consider [[http://www.pytables.org]] for storing large arrays (suggested by Matt Goodman) 
  * support for serializing to gzip/bz2 with `MmCorpus` (in addition to reading from gzip/bz2, which is already there)