KyVe *.kyy file is a binary representation of the in-memory store. This binary file is sufficient to completely restore the Db.

The key:value pairs are saved in the nodes of a linked list. Both key and value are [RLP encoded](https://github.com/ethereum/wiki/wiki/RLP) strings.

### Header:
    header:
    8 bytes  // magic number (4b 79 56 65 4b 79 56 65 in hex)(KyVeKyVe in ascii)
    8 bytes  // head the byte position of the first node in the stored db
    8 bytes  // tail the byte position of the last node in the stored db

### Nodes:

    node:
    1 bit    // collision flag
    7 bites  // reserved
    8 bytes  // next node byte position
    ? bytes  // rlp encoded string key
    ? bytes  // rlp encoded string value

### Collision flag
When we add a node without collisions we set collision to 0. When we add a node that collide with another node we set collision flag to 1 and we put the new node **before** the ones already in the db. When we parse the db and we find a node with collision flag set to 1 mean that we have a bucket, the bucket finish at the first node with collision flag set to 0.

    n = [flag:0, flag:1, flag:1, flag:0, flag:0]
                 \                    /
                   ------bucket------

    When we insert a node that collide with n[1],n[2],n[3]
    the new node's position is 1