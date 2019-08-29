**SET**  to store the key-value data

**GET** to get the value of the key

**DEL** to delete the key

```redis
> SET foo "bar"
OK
> GET foo
"bar"
> GET hello
(nil)
> DEL hello
(integer) 1
> DEL nothing
(integer) 0
```

**SETNX** SET-if-not-exists

```redis
> SET foo "bar"
OK
> SETNX foo "bar2"
(integer) 0
> SETNX hello "world"
(integer) 1
> SETNX test 7
(integer) 1
```

**INCR** to atomically increment a number stored at a given key

```redis
> SET age 17
OK
> INCR age
(integer) 18
> INCR id
(integer) 1
```

**KEYS** to list all the keys, the time complexity of this comand is *O(N)*

**EXISTS** to show how many elements exist

```redis
> SETNX foo "bar"
> SETNX bar "foo"
> KEYS
0) "foo"
1) "bar"
> EXISTS foo bar test
(integer) 2
> EXISTS test
(integer) 0
```

**EXPIRE** to tell redis one key should only exist for a certain length of time

**PERSIST** to tell redis one key should exist all the time. Returning *1* means the key was setted a expire time. Returning *0* means the key is not exist or the key is already persist

**TTL** to test how long (second, for millisecond use **PTTL**) a key will exist. A *-1* for the TTL of the key means that it will not expire. A *-2* for the TTL of the key means that the key does not exist anymore

```redis
> SET id 1
OK
> TTL id
(integer) -1
> EXPIRE id 10
(integer) 1
> TTL id
(integer) 9
> TTL id
(integer) 7
> TTL id
(integer) -2
> PERSIST id
(integer) 0
```

**RPUSH** to put the new value at the end of the list

**LPUSH** to put the new value at the start ot the list

**LRANGE** to get a subset of the list. It takes the index of the first element you want to retrieve as its first parameter and the index of the last element you want to retrieve as its second parameter. A value of -1 for the second parameter means to retrieve elements until the end of the list

**LLEN** returns the current length of the list

**LPOP** removes the first element from the list and returns it

**RPOP** removes the last element from the list and returns it

```redis
> RPUSH skills "Java"
> RPUSH skills "Redis"
> LPUSH skills "Go"
> LRANGE skills 0 -1
1) "Go"
2) "Java"
3) "Redis"
> LRANGE skills 0 1
1) "Go"
2) "Java"

> LLEN skills
(integer) 3
> LPOP skills
"Go"
> RPOP skills
"Redis"
> RPOP skills
"Java"
> RPOP skills
(nil)
> LLEN skills
(integer) 0
```

**SADD** adds the given value to the set

**SREM** removes the given value from the set

```redis
> SADD skills "Go"
> SADD skills "Java"
> SADD skills "Angular"
> SREM skills "Angular"
```

**SISMEMBER** tests if the given value is in the set. It returns *1* if the value is there and *0* if it is not

**SMEMBER** returns a list of all the members of this set

**SUNION** combines two or more sets and returns the list of all elements

```redis
> SMEMBER skills
1) "Go"
2) "Java"
> SISMEMBER skills "Go"
(integer) 1
> SISMEMBER skills "Angular"
(integer) 0
> SADD power "Python"
> SUNION power skills
1) "Go"
2) "Python"
3) "Java"
```

Sets are a very handy data type, but as they are unsorted they don't work well for a number of problems. This is why Redis 1.2 introduced Sorted Sets.

**ZADD** adds the given score and the given value to the sorted set

**ZRANGE** to get a subset of the sorted set. It takes the index of the first element you want to retrieve as its first parameter and the index of the last element you want to retrieve as its second parameter. A value of -1 for the second parameter means to retrieve elements until the end of the set

```redis
> ZADD skills 2012 "Java"
> ZADD skills 2017 "Go"
> ZADD skills 2015 "Redis"
> ZRANGE skills 0 -1
1) "Java"
2) "Redis"
3) "Go"
```

**HSET** to set a hash data for a certain key

**HGETALL** to get all hash data for a certain key

**HMSET** to set multiple fields for a hash data

**HGET** to get a single field value for a hash data

```redis
> HSET me:7 name "Roland Sanguinor"
> HSET me:7 age 17
> HGETALL me:7
1) "name"
2) "Roland Sanguinor"
3) "age"
4) "17"
> HMSET me:8 name "Roland" age 17
OK
> HGET me:8 name
"Roland"
```

Numerical values in hash fields are handled exactly the same as in simple strings and there are operations to increment this value in an atomic way.

**HINCRBY** to increase a numerical value in hash data atomically.

**HDEL** to delete a field in a hash data

```redis
> HSET user:1000 visits 10
> HINCRBY user:1000 visits 1
(integer) 11
> HINCRBY user:1000 visits 10
(integer) 21
> HDEL user:1000 visits
> HINCRBY user:1000 visits 1
(integer) 1
```

**TYPE** to show the data's type

```redis
> SET foo "bar"
> HSET abc name "Roland" age 17
> TYPE foo
string
> TYPE abc
hash
```