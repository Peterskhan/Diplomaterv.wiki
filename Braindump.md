# Braindump

Concurrent Fixed-Size Allocation and Free in Constant Time
Guy E. Blelloch and Yuanhao Wei
https://arxiv.org/pdf/2008.04296.pdf - https://www.youtube.com/watch?v=AlHyL7quN5g

***INFO: FreeRTOS proof-of-concept implementation is available [here](https://github.com/Peterskhan/Diplomaterv), running on an ESP32.***

***CHECK:*** Ptolemy II for messaging format and Actor model.

***Dynamic message pool allocator:***
```c++
template <class Type>
class StackedPoolAllocator {
public:
    
    StackedPoolAllocator() {
        m_cntr.store(100);
        for(uint8_t i = 0; i < 100; i++) {
            m_slots[i] = &m_pool[i];
            m_pool[i] = 0;
        }
    }
    
    Type* allocate(void) {
        uint8_t index = m_cntr--;
        return index < 0 ? nullptr : m_slots[index];
    }
    
    void deallocate(Type* ptr) {
        m_slots[m_cntr++] = ptr;
    }
    
private:
    Type                m_pool[100];
    Type*               m_slots[100];
    std::atomic_int     m_cntr;
};
```
***Alternative message pool with lockfree:*** https://github.com/cameron314/concurrentqueue

**Runtime commands:** Could use Google Protobuf for message format between the client and the runtime "server" on the microcontroller. Utilizing code generation, creation of components could also use Protobuf messages instead of a fixed format dumb version (need to investigate). Question: How to generate Protobuf description for components (need a Component interface modelling format)?  

**RTOS features:** Could define an RTOS abstraction layer for making ports to a specific RTOS easier. Standard features include: Thread/Task, Queue, Semaphore, Mutex (?), Timer (?) and timing utilities (tick count, etc). https://cypresssemiconductorco.github.io/abstraction-rtos/html/modules.html

**Implementation layers:** Generic layer for Components, Ports and communication which builds upon the RTOS abstraction layer, and should not need to be modified. RTOS abstraction layer which needs to be implemented on a per RTOS basis. Additionally, the runtime "server" will need a platform specific layer/module (ideally plug-and-play, attached in the generated code), which handles platform specific functionality required by the runtime (eg. serial communication, stdin/stdout redirection to UART or other target).

**Component creation:** Use factory pattern in the runtime. Can use compile time string hashing for type registration and lookup. Stack size could be a common creation parameter. TODO: how to pass input port queue capacity parameters? 

**Generic components:** Arithmetic operations that are meaningful on multiple data types should not require multiple components for all those datatypes. Most of the time when multiple datatypes can be interpreted, we would use a union with a type identifier field. Such components could also do the same. We could create a generic Numeric class as a union with integral and floating point members, defining the proper set of operator overloads and conversions. Concrete types could be queried from the representation after a preceeding check.

**Type safety:** Could be implemented with compile time hashing of types which are stored by created ports. Type safety could be checked on connecting ports (always) or reading/writing (when enabled, release builds may exclude the checks - standard NDEBUG macro?)

**Port registration:** Currently ports are created at the constructor by calls to the input and output port containers. This is necessary so that the runtime can have access to them dynamically. This is not necessarily the best option, it is good for the runtime but not so elegant for offline programming. Instead the input and output port containers may just refer to the components already being members of the Component, which get visible to the runtime by a simple registration process. It helps with type safety when doing offline FBP programming.

**Receive API function signature:** 
* Return something like std::optional (implement with placement new optimization) with implicit type casting to target type.
* Proposed syntax with optional-like behaviour using implicit casting and template function automatic type deduction
```c++
virtual void process(void) override {
    
    // Reading input ports
    auto lhs_input = inputs[lhs].receive<mflow::number>();
    auto rhs_input = inputs[rhs].receive<mflow::number>();
    
    // Checking for errors
    if(!lhs_input || !rhs_input) return;
    
    // Creating output
    outputs[out].send(lhs_input + rhs_input);
}
```

**Component blocked on port read, then shut down:** There is only one port reader, the component that owns the input port. Use the task handle that is running the reader to send a task notification after data is put into the queue. The reader function can check if data is ready in the queue. If not, it waits for a notification. When it receives a notification, it checks if it was for queue data ready or shutdown signal. This mechanism can be used for waiting on multiple input ports as well.

**Component blocked on port write, then shut down:** Queue writes can not be interrupted, use writes with a predefined timeout. If the write succeeds without the timeout expiring, all good. Otherwise check if the target port is still valid. When the owner component of the target input port shuts down, it can flag the queue as closed, at this point, the queue is kept alive by output ports referring to it (eg. with shared_ptr and weak_ptr). 

**Race conditions:** Ideally, if the programmer does not introduce global variables, there should not be any race conditions on shared resources. These resources should be put into components, and this should be responsible for acting on it. The queue mechanism guarantees sequential processing. 

**Mutual exclusion of shared resource:** See Race Conditions.

**Blocking "calls" on resource-like components:** Resource like components (eg. UART, I2C, file) should provide a command structure for access (eg. I2C command queue). The command structure could contain a synchronisation primitive like an initially locked semaphore which is released when the resource component finishes the operation. The "caller" component can continue it's execution after sending the command asynchronously, until it can't proceed. At this point it can block on the semaphore handle it sent to the resource component along with the commands. If multiple actions can be queued as commands in a single request, ownership of the dynamic part of the command data is transferred to the command target component, which is responsible for releasing resources. The command structure can use the RAII idiom and deallocate the semaphore when done. TODO: Who owns what in this case? What is the best option?

**Synchronous ports:**
Just like the previous section, maybe it would be great to include a dedicated functionality for "function calls" to other components. It could be modeled with two ports easily, but it could be provided as an off-the-shelf facility. It could behave like std::future and std::promise implemented with ports.

**Thread contention for a lot of processes:** Contention because of context switching only occurs between threads ready to execute. In a flow-based approach most of the components run until they have no data remaining to process, then block. Assuming that a component can finish processing all the available inputs in it's time slice (when using preemptive scheduling) it will block until it is fed with data again. In most cases it should be a lot of data, because the feeding component also ran for multiple invocations. 

**Priority inversion:** Ideally no mutual exclusion happens manually in the system, so a traditional priority inversion scenario is not likely. The only blocking action is reading from or writing to port queues. Assuming that the highest priority task gets woken when a queue slot gets writeable, no lower priority task can block it from doing so. 

**Deadlock:** There is no explicit locking or waiting while holding a lock, deadlock can only occur in cycles, which is easily detectable from the dataflow graph. 

**Livelock:** Not providing API for timeouts when reading or sending, there is no backing off, so no livelock.