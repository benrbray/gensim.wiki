------

How many times does a feature with id `123` appear in a corpus?

  `total_sum = sum(dict(doc).get(123, 0) for doc in corpus)`

How do you calculate the vector length of a term?
   You mentioned 'gensim.matutils.veclen' and 'gensim.matutils.unitvec'. Can you use the tutorials as the example?

How do you calculate the vector V in LSI space?
   You mentioned - divide the output of `lsi[vector]` by lsi.projection.s. Can you use the tutorials as the example?