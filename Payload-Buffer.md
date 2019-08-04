# Introduction
By design our architecture supports packets of arbitrary length. This property allows strings and arrays to be stream items. Some modules, such as reorder, merge, and hold/snapshot engines may delay a number of packets for some time. Thus, each of these module has to have a buffer, allowing to store multiple packets with the longest payload possible, which makes them quite big. Having a few big buffers in different places may lead to inefficient memory usage. Moreover, those modules do not even need to have access to payload, so sending payload to them makes bus usage inefficient. That is why it makes sense to pass only packet headers to those modules and keep payload in a centralized storage until it is time to process it.

Using regular block-RAM for storing payload contiguously poses a problem of segmentation. Once a packet is processed, its payload can be removed, and since packets are processed out of order, this removal can happen from any part of the buffer. This will make a hole, which can be too big or too small for efficiently storing new payload.

To address this issue we split the buffer into blocks that contain 32 bits of data and some additional metadata. These blocks can be arranged in a linked list, so that when payload longer than 32 bits needs to be saved, this is done in multiple blocks that are connected in a chain and are not necessarily stored contiguously. We named the module responsible for this linked list logic `PayloadBuffer`.

# Features
Our implementation of `PayloadBuffer` has the following features:

* Two types of transactions are supported: read and write
* The read transaction can be destructive (i. e. it can free up blocks)
* Either a read or a write transaction can be made at a time
* Reading data from N blocks requires N+1 clock cycles
* Writing data to N blocks requires N clock cycles
* No idle clock cycles are needed between any two transactions
* All outputs of the module are registered
* isFull signal allows to detect when the buffer has no more space
* Buffer size and data section width are parametrized and can be easily changed

Resource utilization of the module with 4096 blocks and 32-bit data section is following:

| Resource                   | Utilization                 |
|----------------------------|-----------------------------|
| ALMs                       | 54 / 41,910 ( < 1 % )       |
| Total registers	     | 36                          |
| Total block memory bits    | 208,896 / 5,662,720 ( 4 % ) |

Since 4096 blocks allow to store 32 * 4096 = 131,072 bits of useful data, the metadata overhead of this buffer is (208,896 - 131,072) / 131,072 = 59%.

# Operation

## Write transaction
Initially all available blocks are arranged in a free list. Pointer to its first element is stored in a dedicated register called `freePtr`. In order to allow writing `data` and `nextPtr` fields during the same clock cycle, writing to the buffer happens in the reverse order (starting from the last chunk of payload). When the buffer receives the last chunk (last chunk goes first), it takes the first element of the free list and updates `freePtr`, making it to point to the next element of the free list. Each next chunk of payload are written in the same manner, but `nextPtr` field of its block is set to the address of the previously written block. The `freePtr` value is available for the module that writes to Payload Buffer, so that this module can record the address of the first payload chunk (which is written last), allowing to traverse all the blocks of the created linked list during the read operation later. 

## Normal read transaction
Unlike writes, reads happen in the direct order. That is, the first block of the chain is read first. To perform the read operation the reading module provides the address of the first block of the linked list that it needs. This happens on the first clock cycle. On the next clock cycle the Payload Buffer provides the requested data. At the same time it gets ready for providing data from the next block on the next clock cycle. Additionally, on the next clock cycle after each read operation the previous block is modified in one of the following ways:
* If `ttl` is greater than 0, `ttl` is reduced by 1.
* if `ttl` is 0, the previous block is returned to the free list (the `nextPtr` field of the block is set to the value of `freePtr` and `freePtr` is set to the address of the block).
This block modification allows to limit the number of times a block can be read and reuse once it expires. Such automatic memory management is possible, because for a static functional reactive program the number of data consumers is known in advance.

## Destructive read transaction

# Implementation details
We implemented the Payload Buffer module in SystemVerilog, tested it and synthesized. The module is based on block-RAM which is available in Intel FPGAs.


| Field name    |Field length, bits | Description |
| ------------- | ----------------- | ----------- |
| `data`        | 32                | chunk of payload stored in the block |
| `nextPtr`     | 12                | pointer to the next block (its length depends on the maximum number of blocks) |
| `isLast`      | 1                 | flag showing whether this block is the last in a chain |
| `ttl`         | 4                 | time-to-live value, showing how many times this block can be read before being destroyed |
| `byteCount`   | 2                 | number of bytes that are valid in the data section of this node (it makes sense to use it only for the last node of a chain) |
