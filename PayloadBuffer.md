# Introduction
By design our architecture supports packets of arbitrary length. This property allows strings and arrays to be stream items. Some modules, such as reorder, merge, and hold/snapshot engines may delay a number of packets for some time. Thus, each of these module has to have a buffer, allowing to store multiple packets with the longest payload possible, which makes them quite big. Having a few big buffers in different places may lead to inefficient memory usage. Moreover, those modules do not even need to have access to payload, so sending payload to them makes bus usage inefficient. That is why it makes sense to pass only packet headers to those modules and keep payload in a centralized storage until it is time to process it.

Using regular block-RAM for storing payload contiguously poses a problem of segmentation. Once a packet is processed, its payload can be removed, and since packets are processed out of order, this removal can happen from any part of the buffer. This will make a hole, which can be too big or too small for efficiently storing new payload.

To address this issue we store payload in the block-RAM-based buffer as blocks that contain 32 bits of data and some additional metadata. These blocks can be arranged in a linked list, so that when payload longer than 32 bits needs to be saved, this is done in multiple blocks that are connected in a chain and are not necessarily stored contiguously. We named the module responsible for this linked list logic `PayloadBuffer`.

# Features
Our implementation of `PayloadBuffer` has the following features:

* Two types of transactions are supported: read and write
* The buffer automatically chooses the address for writing data
* Only address of the first block needs to be provided to read the whole chain
* The read transaction can be destructive (i. e. it can free up blocks)
* The module works as a salve (it does not initiate transactions)
* Either a read or a write transaction can be made at a time
* Reading data from N blocks requires N+1 clock cycles
* Writing data to N blocks requires N clock cycles
* No idle clock cycles are needed between any two transactions
* All outputs of the module are registered
* The `capacity` signal allows to estimate whether the buffer has enough space for a particular payload
* Buffer size and data section width are parametrized, so they can be easily changed

Resource utilization of the module with 4096 blocks and 32-bit data section is following:

| Resource                   | Utilization                 |
|----------------------------|-----------------------------|
| ALMs                       | 74 / 41,910 ( < 1 % )       |
| Total registers	     | 49                          |
| Total block memory bits    | 208,896 / 5,662,720 ( 4 % ) |

Since 4096 blocks allow to store 32 * 4096 = 131,072 bits of useful data, the metadata overhead of this buffer is (208,896 - 131,072) / 131,072 = 59%.

# Operation

## Block structure
To better understand how to work with the buffer, it useful to know how blocks are organized. The table below shows what fields each block has:

| Field name  | Visible to user | Length, bits | Description |
| ----------- | ----------------| -------------| ----------- |
| `data`      | yes             | 32           | chunk of payload stored in the block |
| `nextPtr`   | no              | 12           | pointer to the next block (its length depends on the maximum number of blocks) |
| `isLast`    | yes             | 1            | flag showing whether this block is the last in a chain |
| `ttl`       | yes             | 4            | time-to-live value showing how many times this block can be read before being destroyed |
| `byteCount` | yes             | 2            | number of bytes that are valid in the data section of this block (it makes sense to use it only for the last block of a chain) |

## Reset
**TBD**

(I think we need to implement a memory initializer working during reset, instead of using memory initialization file. This new reset operation will be different from what it is now, so I see no reason to describe it at this moment.)

## Write transaction
This transaction allows to write any number of payload chunks to the buffer as long as it has enough space. Before starting the transaction, the master must make sure that the buffer has enough space by reading the `wrBus.capacity` value, which shows the number of available blocks in the buffer. If this value is less than the number of payload chunks that the master is going to write, the write transaction should be delayed until another master frees up the enough space.

Writing to the buffer happens in the reverse order (i. e. starting from the last chunk of payload). To start a write transaction the master device has to assert `enable` and `readWrite` signals. On the same clock cycle it must provide the last chunk of payload trough the `wrBus.data` port as well as the following signals: `wrBus.ttl`, `wrBus.byteCount`, `wrBus.isLast`. For proper buffer operation, the value of `wrBus.ttl` must be the same for all blocks in a chain. `wrBus.isLast` flag must be `1` for the first written block (which is the last in a linked list) and `0` for all following blocks. The buffer automatically decides where to write the data, so the master does not need to provide any addresses. On the next clock cycles the other chunks are written in the same manner. On the clock cycle when the master writes the first chunk of payload (which is written last), it should capture the value of the `wrBus.address` signal, which points to the head of the linked list that has just been created. This value can be later used to read and/or remove that linked list. Right on the next clock cycle any new transaction can be initiated. 

An example of a write transaction is shown on the picture below:

![image](https://user-images.githubusercontent.com/4264235/62438332-80ce3900-b70c-11e9-8b00-4b2a7aa1c70b.png)

## Normal read transaction
During the normal read transaction master reads blocks of a linked list created by some write transaction without changing them in any way. Unlike writes, reads happen in the direct order. That is, the first block of the chain is read first. To perform a read transaction, the master has to assert the `enable` and deassert the `readWrite` signals. On the same clock cycle it provides the address of the first block using the `rdBus.address` port. It also needs to assert `rdBus.isFirst` signal to indicate that this is the stage of address providing. Addresses of the following blocks are derived automatically, so the master does not need to provide them. On the next clock cycle the master deasserts `rdBus.isFirst`. During the same cycle, the buffer provides the data from the first block using the `rdBus.data` port. Along with the data it also provides such metadata as: `rdBus.byteCount` and `rdBus.isLast`. if `rdBus.isLast` is `0`, master reads the next block on the next clock cycle. The reading process continues until the `rdBus.isLast` signal is set to `1` by the slave. On the next clock cycle the transaction has to be finished by deasserting `enable` or a new transaction has to be initiated.

## Destructive read transaction
A destructive read transaction is similar to a normal one, except that it additionally does one of the two following operations for each block in a chain:
* If `ttl` of the block being read is greater than `0`, its `ttl` is reduced by `1`.
* if `ttl` of that block is `0`, the block is marked as free and it may be reused by further write transactions. From that moment, the current block must not be read anymore, unless it is a part of a new linked list created by a write transaction.

The process of initiating a destructive read is the same as for the normal read, except that the `rdBus.isDestructive` signal has to be asserted during the whole transaction.

An example of a destructive read transaction is shown on the picture below:

![image](https://user-images.githubusercontent.com/4264235/62438311-65fbc480-b70c-11e9-9e7c-f5ca11d81124.png)

