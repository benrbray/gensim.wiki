##Add your useful code snippets and recipes here. You can also post a short question -- please only ask questions that can be fully answered in a sentence or two. No open-ended questions or discussions here.

###Q1: How many times does a feature with id `123` appear in a corpus?
A: `total_sum = sum(dict(doc).get(123, 0) for doc in corpus)`

---

###Q2: How do you calculate the vector length of a term?
A: (note that "vector length" only makes sense for non-zero vectors): 

1. If the input vector `vec` is in gensim sparse format (a list of 2-tuples) : `length = math.sqrt(sum(val**2 for _, val in vec))`, or use `length = gensim.matutils.veclen(vec)`.
2. If the input vector is a numpy array: `length = gensim.matutils.blas_nrm2(vec)`
3. If the input vector is in a `scipy.sparse` format: `length = numpy.sqrt(numpy.sum(vec.tocsr().data**2))`

Also note that if you want the length just to normalize a vector to unit length, you might as well call `gensim.matutils.unitvec(vec)`, which accepts any of these three formats as input.

---

###Q3: How do you calculate the vector V in LSI space?
A: Given a model `lsi = LsiModel(X, ...)`, with the truncated singular value decomposition of your corpus `X` being `X=U*S*V^T`, doing `lsi[X]` computes `U^-1*X`, which equals `V*S` (basic linear algebra). So if you want `V`, divide `lsi[X]` by `S`: 

  `V = gensim.matutils.corpus2dense(lsi[X], len(lsi.projection.s)).T / lsi.projection.s`, to get `V` as a 2d numpy array.

###Q4: How do you output the U, S, V^T matrices of LSI?
A: After creating the LSI model `lsi = models.LsiModel(corpus, ...)`, the U and S matrices are in `lsi.projection.u` and `lsi.projection.s`. The V (or V^T) matrix is not stored explicitly -- if you need it, you can compute it with an extra pass over `corpus` (see Q3 above).
