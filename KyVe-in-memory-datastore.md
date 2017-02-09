KyVe keep all the key:value pair in memory for a fast access. In the KyVe stored db the key:value pairs are saved as nodes of a linked list. In memory the key:value pairs are represented with plain js object contained in a list: [{node1},{node2}, ...].

MemoryDb is the object that represent the in-memory datastore, is composed by the **header** the **nodes** and the **hashFunction**.

###Header

    header: { 
      head:  {
        node: firstNode
      }
        key: firstNode's key
      }
      tail:  {
         node: lastNode
      }
         key: lastNode's key
        }
      }

###Nodes

    nodes = {nodeKey1: node1, nodeKey2: node2, ...}

###Node
    node = {
      collisionFlag: 0 if the hash(nodeKey) do not have collsion else 1,
      nextPosition: next node byte position the stored db,
      value: string,
      position: node position in the stored db,
      normalizedIndex: node normalized index,     IS 1 FOR THE FIRST HEAD!!
      previousKey: previous node key (string),
      nextKey: previous node key (string),
      previousActualIndex: previous node actual index (hash(previousKey)),
    },

    nextPosition === position if node is tail
    previousKey === key if node is head

* **Actual index**

       Actual index is the hash of node's key.

* **Normalized index**

       Normalized index is the node's position in the linked list (the data part of stored db is a linked list)

       For calculate the normalized index we can do:

           min(hash(key0), ..., hash(keyn)) => 1
           ...
           ...
           MAX(hash(key0)..., hash(keyn)) => n

###Hash function
Is the hash function used for calculate the indexes****
 