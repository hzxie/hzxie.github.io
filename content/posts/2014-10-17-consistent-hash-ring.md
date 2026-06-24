---
title: Consistent Hash Ring
slug: consistent-hash-ring
author: Haozhe Xie
type: post
date: 2014-10-17T12:33:43+00:00
latex: true
readingTime: 8
featureImg: /2014/10/const-hash-thumbnail.webp
categories:
  - Network
tags:
  - Distributed Systems
---

Consistent hashing is a special kind of hashing such that when a hash table is resized and consistent hashing is used, only K/n keys need to be remapped on average, where K is the number of keys, and n is the number of slots. In contrast, in most traditional hash tables, a change in the number of array slots causes nearly all keys to be remapped.

Consistent hashing achieves the same goals as Rendezvous hashing (also called HRW Hashing). The two techniques use different algorithms and were devised independently and contemporaneously.

### Problem with Distributed Cache

The need for consistent hashing arose from limitations experienced while running collections of caching machines - web caches, for example. If you have a collection of n cache machines then a common way of load balancing across them is to put object o in cache machine number hash(o) mod n. This works well until you add or remove cache machines (for whatever reason), for then n changes and every object is hashed to a new location. This can be catastrophic, since the originating content servers are swamped with requests from the cache machines. It's as if the cache had suddenly disappeared. This is exactly the problem consistent hashing is designed to avoid.

### Consistent Hashing

Consistent hashing was first described in the 1997 paper [_Consistent Hashing and Random Trees: Distributed Caching Protocols for Relieving Hot Spots on the World Wide Web_](https://dl.acm.org/doi/10.1145/258533.258660) by David Karger _et al_. It is used in distributed storage systems like [Amazon Dynamo][1], [memcached][2], [Project Voldemort][3] and [Riak][4].

It's assumed that the range of hash values is $[0, 2^{32}-1]$, and we calculate the hash value of each server (using its IP address or hostname), as shown in the figure below.

![Consistent-Hashing-1][5] 

Suppose we have 4 data objects and we calculate the hash value of each one and place them on the hash ring, as the figure below shows:

![Consistent-Hashing-2][6] 

According to the consistent hash algorithm, the data object A will be located in Server 1, the data object D will be located in Server 3, and the data objects B and C will be located in Server 2.

#### Error Tolerance and Scalability

In this section, we are going to talk about the error tolerance and scalability in a consistent hashing algorithm.

Suppose that Server 3 is down, as the figure shows below:

![Consistent-Hashing-3][7] 

We'll find that the data object A, B, and C are still available. At this time, the data object D will be located on Server 2.

In the general hashing algorithm, all locations of data objects will be changed. However, only partial data objects will be relocated in a consistent hashing algorithm.

What if we add a server to the hash ring?

![Consistent-Hashing-4][8] 

We'll find that only the data object B is relocated to Server 4.

#### Virtual Nodes

So far the algorithm seems to work well. However, the size of the intervals assigned to each cache is pretty hit-and-miss. Since server positions are essentially random, we can end up with a very non-uniform distribution of objects between caches. In the figure below, for example, Server 1 stores most of the data objects, which decreases the performance of the hash ring.

![Consistent-Hashing-5][9] 

The solution is to introduce "virtual nodes", which are replicas of cache points placed around the circle. Whenever we add a cache, we create a number of points on the ring for it by appending serial numbers to its IP address or hostname. For the case above, we create 3 virtual nodes for each server (Memcached Server 1#1, Memcached Server 1#2, Memcached Server 1#3, and so on), giving us 6 virtual nodes in total.

![Consistent-Hashing-6][10] 

Any data object that lands on Memcached Server 1#1, Memcached Server 1#2, or Memcached Server 1#3 is actually stored on Memcached Server 1. Spreading each physical server across many points on the ring evens out the distribution of objects between caches.

### Usage

So how can you use consistent hashing? You are most likely to meet it in a library, rather than having to code it yourself. For example, as mentioned above, Memcached, a distributed memory object caching system, now has clients that support consistent hashing. Last.fm's ketama by Richard Jones was the first, and there is now a Java implementation by Dustin Sallings. It is interesting to note that only the client needs to implement the consistent hashing algorithm; the Memcached server itself is unchanged. Other systems that employ consistent hashing include [Chord][11], a distributed hash table, and Amazon's Dynamo, a key-value store.

### References

  * [Consistent Hashing (Coding Labs)](https://blog.codinglabs.org/articles/consistent-hashing.html)
  * [Consistent hashing (Wikipedia)](https://en.wikipedia.org/wiki/Consistent_hashing)
  * [Consistent Hashing (Tom White)](http://www.tom-e-white.com/2007/11/consistent-hashing.html)

 [1]: https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html
 [2]: https://memcached.org/
 [3]: https://github.com/voldemort/voldemort
 [4]: https://github.com/basho/riak
 [5]: /2014/10/Consistent-Hashing-1.webp
 [6]: /2014/10/Consistent-Hashing-2.webp
 [7]: /2014/10/Consistent-Hashing-3.webp
 [8]: /2014/10/Consistent-Hashing-4.webp
 [9]: /2014/10/Consistent-Hashing-5.webp
 [10]: /2014/10/Consistent-Hashing-6.webp
 [11]: https://pdos.csail.mit.edu/chord/