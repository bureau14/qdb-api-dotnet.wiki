# Quasardb API for .NET

Welcome the Quasardb API for .NET.



## Connecting to the database

Interfacing with a **quasardb** database from a .NET program is extremely straightforward, just create a <a href="T_Quasardb_QdbCluster">QdbCluster</a> and perform the operations.


**C#**<br />
``` C#
var cluster = new QdbCluster("qdb://127.0.0.1:2836");
```


## Blobs

OK, now that we have a connection to the database, let's store some binary data:


**C#**<br />
``` C#
byte[] a, b, c;

QdbBlob myBlob = cluster.Blob('Bob the blob');

myBlob.Put(a);
myBlob.Update(b);
c = myBlob.Get();
```


## Queues

Want a queue in your database?


**C#**<br />
``` C#
byte[] a, b, c;

QdbQueue myQueue = cluster.Queue('Andrew the queue');

myQueue.PushBack(a);
myQueue.PushBack(b);
c = myQueue.PopFront();
```


## Integers

Want atomic integers now?


**C#**<br />
``` C#
long a, b, c;

QdbInteger myInt = cluster.Integer('Roger the integer');

myInt.Put(a);
c = myInt.Add(b);
```


## Hash sets

What else? a set maybe?


**C#**<br />
``` C#
byte[] a, b, c;

QdbHashSet mySet = cluster.HashSet('Janet the set');

mySet.Insert(a);
mySet.Erase(b);
bool hasC = mySet.Contains(c);
```


## See Also


#### Reference
<a href="T_Quasardb_QdbCluster">QdbCluster</a><br /><a href="T_Quasardb_QdbBlob">QdbBlob</a><br /><a href="T_Quasardb_QdbQueue">QdbQueue</a><br /><a href="T_Quasardb_QdbHashSet">QdbHashSet</a><br /><a href="T_Quasardb_QdbInteger">QdbInteger</a><br />

#### Other Resources
<a href="8f113c81-a753-4915-803d-dc6e7927d7d3">Version History</a><br />