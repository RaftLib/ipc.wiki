# What is a buffer object
* a buffer object is a multi-channel, multi-process, multi-threaded dynamic allocator
that allows the programmer to allocate an object, then create channels. 
```cpp
auto *buffer = ipc::buffer::initialize( "thehandle"  );
```
where the programmer creates a _buffer_ object that has the name "thehandle". 

* each thread in each process should create a thread-local-storage (_TLS_) structure using this
function and syntax:
```cpp
ipc::buffer::get_tls_structure( buffer, thread_id );
```
Each thread should have it's own _TLS_, these are opened for each thread within each process. 

* the programmer creates a buffer object, then creates channels on top of that object, to create
a single-producer, single consumer channel:
```cpp
ipc::buffer::add_spsc_lf_channel( tls_producer, 
                                          channel_id_a )
```
* once channels are created, memory can be allocated in each process. 
```cpp

```
* each channel is a single-producer, single-consumer lock-free queue that can be 
multi-thread or multi-process. 