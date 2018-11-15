Initial thoughts:

My initial implementation will be KISS. But as I'm designing and implementing this project I will keep a track of my thoughts of a final best case scenario implementation.

* Producing random slugs while reducing database insert collisions could be achieved by adding a timestamp to the algorithm.

  * I was able to achieve this by using an open source library

* I may implement a list of words (database?) that are not allowed to be produced with the random slug algorithm. Also, it should return an error for customs slugs. Only search for word that its length is less than the max slug length.

* Shortened urls can not be create to the local domain.

* Traffic rate: If one of my shortened url lands in Twitter and is accessed at a high rate should I use an in memory data store such as Redis or Memcached?

*