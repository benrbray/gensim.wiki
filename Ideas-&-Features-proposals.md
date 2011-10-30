An unorganized heap of ideas and remarks. I'd like this to supercede `TODO.txt`.

* add word-word similarities (in addition to the document-document already in gensim)
* add GUI (web browser-based) to distributed computing -- manage active nodes, status, node load, failures, etc.
  * or better yet, integrate some **sane** higher-level framework for distrib. comp., **don't re-invent the wheel**
  * Twitter released Storm: https://github.com/nathanmarz/storm/wiki/Rationale a distributed system for "painless" real-time computing. See how difficult it is to setup&use and how it fits gensim's bill.
* more extensive unit testing
  * cover the fact that feature order shouldn't matter (e.g. svmlight corpus is broken at the moment and no test catches it)
* distributed similarity queries
* distributed dictionary, tfidf object, matrix index building.
* clean up Unicode vs. bytestring logic in `gensim`
  * probably use Unicode everywhere by default internally, and explicitly convert to byte where memory matters (Dictionary)
  * also check the `parsing` module by Stephan
* maybe replace the compute-all-then-only-return-top10 algorithm with something more sophisticated... if it actually improves performance
  * see also issue #5 https://github.com/piskvorky/gensim/issues#issue/5
* new visualization package; design interfaces based on a gensim user survey
  * pie charts for LDA topic visualization
  * document-document similarity visualizations etc.
* remove `len()` calls from `(Sparse)MatrixSimilarity`, so that the corpus to be indexed can be a generator (once-only stream of documents)
* storage improvements:
  * consider [[http://www.pytables.org]] for storing large arrays (suggested by Matt Goodman) 
  * support for serializing to gzip/bz2 with `MmCorpus` (in addition to reading from gzip/bz2, which is already there)
* try if using `matutils.sparse2full` instead of fancy indexing in `LdaModel.inference` speeds things up
* add the hashing trick, to allow dynamic vacabulary (dictionary) updates
* test asymmetric alpha for LDA -- it's already there in code, but gain intuition about it and check robustness. And maybe set asymmetric as the default, I guess a skewed distribution is more natural than flat (ala zipf).
