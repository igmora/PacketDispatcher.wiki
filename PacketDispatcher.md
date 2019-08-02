PacketDispatcher is a hardware architecture implemented in FPGA for efficiently running functional reactive programs by employing their parallel nature. Such programs consist of streams of data, which are transformed by certain operators.

![System](https://user-images.githubusercontent.com/4264235/62341896-8e848400-b4aa-11e9-8497-ad26dd1af420.png)

Processing packets concurrently in a naive way breaks the semantics of FRP because it may change the order in which packets arrive to a point of observation. To maintain FPR semantics we introduced the `Reorder Engine` which . In other words, the system allows to restore the order of packets broken by parallel processing for the streams that are observable.



Packets consist of two parts: the header and the payload. Header contains information about the stream that a packet belongs to as well as information allowing to establish the order of packets. Payload contains the data that has to be processed as the packet flows through the system.

The system consists a set of modules that are connected to each other by `Header Bus` and `Payload Bus`. Some modules are connected to one of the buses only depending on whether they work with packet header, packet payload or both. 

Input peripherals generate packets. Packet payload contains the information about event. For eaxample, GPI (general-purpose intput) may keep track of the state of input pins that belong to it and once it changes, the peropheral issues a packet 

Packet headers are dispatched based on their id to modules. If a packet needs to be processed by a map or filter primiteves it is forwarded to one of the Soft processor modules through the Distributor. Soft processor that receives a packet header uses its stream id to fetch a proper finction from its ROM. It also fetches the address of the data associated with the packet and fetches the data from the payload buffer through `Payload Bus`. After that the soft processor core performs the computation on the packet data and saves the result to a new region in the `Payload Buffer`. Then it creates a new packet header with a different stream id with with the same sequence number and sets there the address of the new data in the `Payload Buffer`. Then, the packet header is issued to the `Header Bus` for firther processing.

Based on the functional reactive program running on the system, some packets need to be processed by the merge and hold/snapshot engines. However, since the order in which packets arrive to those modules may affect the final result, before going there the order of packets has to be restored based on their sequence number. That is why, all packets comming from soft processor cores must go to the reorder engine first.