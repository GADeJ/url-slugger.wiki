Initial thoughts:

My initial implementation will be KISS. But as I'm designing and implementing this project I will keep a track of my thoughts of a final best case scenario implementation.

* Producing random slugs while reducing database insert collisions could be achieved by adding a timestamp to the algorithm.

  `I was able to achieve this by using an open source library`

* I may implement a list of words that are not allowed to be produced by the random slug method. Also, it should return an error the a custom slug is submitted and it's in the list on not allowed words.

  `Future implementation`

* Shortened urls can not be create to the local domain.

  `Future implementation`

* Traffic rate: ie: if one of my shortened url lands on Twitter and is accessed at a high rate should I use an in memory data store such as Redis or Memcached to handle data access?

  `Great idea but outside of the scope`

* Do not return url for custom slugs.
