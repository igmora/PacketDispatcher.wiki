By design our system supports packets of arbitrary length. This property allows strings and arrays to be stream items. Some packet transformations, such as reorder, merge and hold/snapshot, keep packet data unchanged, so passing it between these modules via a shared bus becomes unnecessary. Moreover, those modules may delay a number of packets for some time, so each module has to have multiple buffers allowing to store the longest possible payload, which leads to not efficient memory usage. To solve these two problems we decided to use a centralized storage for payload, so those modules can be more efficient by exchanging packet headers only.

Using just a regular block-RAM for storing payload contiguously poses a segmentation problem. Once a packet is processed, its payload can be removed. Since packets are processed out of order, this removal can happen from any part of the buffer. This will leave a hole, which is not necessary can be filled by another incoming payload.

To address this issue we decided to split the buffer into blocks that contain 32 bits of data and some additional metadata. These blocks can be arranged in a linked list so that when a payload longer than 32 bits needs to be saved, it can be done in multiple blocks that are not necessarily stored contiguously. The metadata section of blocks contains the pointer to the next block of the chain. Other metadata fields are shown in the table below.

| Field name    |Field length, bits | Description |
| ------------- | ----------------- | ----------- |
| `data`        | 32                | chunk of payload stored in the node |
| `nextPtr`     | 12                | pointer to the next node (its length depends on the number of available nodes) |
| `isLast`      | 1                 | flag showing whether this node is the last in the chain |
| `ttl`         | 4                 | time-to-live value, showing how many time this block can be read before being destroyed |
| `byteCount`   | 2                 | number of bytes that are valid in the data section of this node (it makes to use it for the last node in a chain) |

Initially all available nodes are arranged in a free list. Pointer to its first element is stored in a dedicated register called `freePtr`. In order to allow writing `data` and `nextPtr` fields during the same clock cycle, writing to the buffer happens in the reverse order (starting from the last chunk of payload). When the buffer receives the last chunk takes the first element of the free list and updates free list pointer to the next element of the free list, making it to become the first element of free list. Next chunks of payload are written in the same manner, but their
