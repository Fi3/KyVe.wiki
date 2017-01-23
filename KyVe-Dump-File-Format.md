# KyVe Dump File Format

### Nodes:

    node:
    1 bit    // collision flag
    7 bites  // reserved
    8 bytes  // next node byte position
    ? bytes  // rlp encoded string key
    ? bytes  // rlp encoded string value