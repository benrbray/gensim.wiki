------

How many times does a feature with id `123` appear in a corpus?

  `total_sum = sum(dict(doc).get(123, 0) for doc in corpus)`