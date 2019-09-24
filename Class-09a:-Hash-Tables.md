[Intro to Hash Tables](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/Hashtables.html)
## What is a hashtable?
![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7d/Hash_table_3_1_1_0_1_0_0_SP.svg/630px-Hash_table_3_1_1_0_1_0_0_SP.svg.png)

* hash - result of an algorithm that takes an incoming string and converts it into a value to determine the index of the array
* buckets - what's contained in each index of the array of the hashtable - bucket=indicie - could contain multiple key/value pairs if collision occurs
* collision - when more than one key gets hashed to the same location of the hashtable

## How we use hashtables
* hold unique values, dictionary, library

* Hashtables are a data structure that utilizes key-value pairs - every Node or Bucket has both a key and a value.
* Basic idea is to store and quickly retrieve the value - done through a hash or the ability to encode the key that will eventually map to a specific location in the data structure that we can look at directly and retrieve
* Lookup is O(1) complexity - ideal when required

## Example
```
["Greenwood:98103", "Downtown:98101", "Alki Beach:98116", "Bainbridge Island:98110", ...]
```
* a for loop would be O(n)
* instead of adding elements to an array from beginning to end, a hash map uses a hash function to place each item at a precise location based on its key
* it takes a key and returns an integer, then the code is used again to read something from the hash map, take the key run it through the hashcode to get a number and that number to index the array O(1) read access

## Structure
* turns a key into an integer - output is determined only by their input (deterministic) - NEVER random - same key always produces same code
* each index of the array contains buckets - each bucket hold one key-value pair combo
* a perfect hash never has collisions
* collisions solved by initializing a linkedlist in each bucket
```
Bucket 92: [{Pioneer Square: 98104} --> {Alki Beach: 98116}]
``` 
vs 
```
Bucket 92: [{98104} --> {98116}]
``` 
if you didn't store the key

## Process to STORE values
* accept a key
* calculate the hash of the key
* use modulus to convert the hash into an array index
* store the key with the value by appending both to the end of the linked list

## Process to READ values
* accept a key
* calculate has of the key
* use modulus to convert hash into an array index
* use arr index to access the short linkedlist representing a bucket
* search through the bucket looking for a node with a key-value pair that matches the key

## Example
* hashes and indexes calculated by summing ascii values of each character or multiplying them

## Bucket sizes
### Load factor
* how full the hash table is
* has table can start wiht only a few buckets, calculate it's own load factor, recognize when it gets too full and automatically grow and add more buckets to itself to accommodate more data

## Internal methods
* Add() - adding a new key-value pair to a hashtable:
  * send the key to GetHash method
  * go to index of where key should be placed
  * if something exists there already, add the new key-value pair to the datastructure within the bucket
  * if not, add it with the key-value pair

* Find() - takes in a key, gets the hash, goes to the index location specified - once index is found, the algorithm iterates through the bucket to see if the key exists and returns the value

* Contains() - accepts a key, returns a bool on if key exists inside the hashtable - have the contains call the GetHash and check the hashtable if the key exists in the table given the index returned

* GetHash() - accepts a key as a string, conducts the hash, returns the index of the array where the key-value should be placed

***

[What is a hashtable (video)](https://youtu.be/MfhjkfocRR0)
* basically an associative array
* 0 > 1 > 2 > 3 > 4 (usually much larger)
* Hash function looks at the key, evaluates it and tells us where in the array to store the info, e.g.
  * Hash(key)=>index
  * Hash(Paul)=>3
  * Hash(Person)=>1
  * Hash(Somebody)=>3 (collision!), so need to create linked list to each index (chaining)

***

[Basics of Hashtables](https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/)
* associative arrays
* database indexing
* caches - aux data tables that are used to speed up access to date
* object representation - implement objects
* has functions - used in algorithms to make computing faster

***
[Hash table (Wikipedia)](https://en.wikipedia.org/wiki/Hash_table)
* data structure
* associative array abstract data type
* maps keys to values
* uses hash value to compute and index into an array of buckets or slots, from which the desired value can be found
* more efficient than search trees or other table lookup structure - so widely used for computer software, associative arrays, database indexing, caches and sets

