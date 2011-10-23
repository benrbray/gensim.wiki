##Add your useful code snippets and recipes here. You can also post a short question -- please only ask questions that can be fully answered in a sentence or two. No open-ended questions or discussions here.

###Q: How many times does a feature with id `123` appear in a corpus?
A: `total_sum = sum(dict(doc).get(123, 0) for doc in corpus)`

---

###Q: How do you calculate the vector length of a term?
A: You mentioned 'gensim.matutils.veclen' and 'gensim.matutils.unitvec'. Can you use the tutorials as the example?

---

###Q: How do you calculate the vector V in LSI space?
A: With the singular value decomposition of your corpus `X` being `X=U*S*V^T`, doing `lsi[X]` computes `U^-1*X`, which equals `V*S` (basic linear algebra). So if you want `V`, divide `lsi[X]` by `S`: 

  `V = gensim.matutils.corpus2dense(lsi[training_corpus], len(lsi.projection.s)).T / lsi.projection.s`, to get `V` as a 2d numpy array.
