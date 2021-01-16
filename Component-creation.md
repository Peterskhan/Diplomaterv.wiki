# Component creation

In the flow-based programming paradigm the application logic is implemented by components. This section provides guidance and show good practices in defining your own components in C++ code. As an example, we will create a software PWM generator component with adjustable period and duty cycle.

## Creating the class declaration

Every custom component have to inherit from the `Component` base class, which provides the necessary interface for creating flow-based programs. The most important member functions you should care about:
* `Constructor`: Initializes member variables and registers input and output ports.
* `initialize()`: Performs initialization dependent on values received from input ports.
* `process()`: Performs the main logic of the component, reads inputs and writes outputs.

If your component requires some kind of memory, you can create private member variables to hold state. We will also need input and output ports to communicate with other components around us. These ports are identified by port indices, which are basically unsigned integers. The port indices are separate for input and output ports. It is good practice, to create descriptive identifiers to port indices, by declaring publicly available static constants.

```c++
class PWM : public Component {
public:

    // Input port index definitions
    static constexpr unsigned period = 0U;
    static constexpr unsigned duty   = 1U;
    static constexpr unsigned clk    = 2U;

    // Output port index definitions
    static constexpr unsigned out = 0U;
    
    // Constructor
    PWM();

    // Initialization
    virtual void initialize(void) override;

    // Component operation
    virtual void process(void) override;

private:
    unsigned m_counter; 
    unsigned m_period;
    unsigned m_duty;
}
```

## Creating component constructors 

Use the constructor to initialize member variables to default values. You should register the input and output ports in the constructor body, but proper initialization depending on initial values should be performed in the `initialize()` method, because initial messages on option ports will only be available after the call to the constructor finishes. 

You can register input ports with the publicly available `inputs` variable and output ports with the `outputs` variable. Both of these objects expose the templated `addPort(index, capacity)` function, which requires the index where the port is registered and the type of the data the port should use. In case of input ports the maximum number of elements the port's FIFO can support must also be provided. 

```c++
PWM() : m_counter(0), m_period(0), m_duty(100)
{
    // Adding input ports (port index, capacity)
    inputs.addPort<unsigned>(period, 1);
    inputs.addPort<unsigned>(duty, 1);
    inputs.addPort<bool>(clk, 10);

    // Adding output ports
    outputs.addPort<double>(out);
}
```
## Creating initialization code

The `initialize()` method will be called once after the component constructor and before the first call to the `process()` method. You can use it to perform initialization that is dependent on values received from other components or the runtime. After we have registered our input ports in the constructor, they are ready to accept data from the surrounding environment. There are cases, when we only need an input when the component is created but not during normal operation. These ports are referred to as option ports. Option ports are semantically not different from normal input ports, but they should be handled with a different concerns in mind. 

In our example, the PWM components needs to have option ports to receive the period and the duty cycle settings. You can access input ports using the `inputs` variable and array indexing syntax. Read values from input ports using the templated `receive()` function with the type of the received data as the template parameter. Make sure to match the types you are reading with the type provided at input port registration in the constructor. If you want the initialization options to be changeable during normal execution, check them in the `process()` method as well. 

The `receive()` method will block the execution of the component until data is provided. If not all of the options have to be specified externally (e.g the duty cycle could be defaulted to 50% by the constructor) you could use the `has_message()` method of the input port to check if it has received a configuration packet. If it has a message you can use it, otherwise just skip the call to `receive()`.

```c++
virtual void initialize(void) override
{
    // Receiving configuration from input ports
    m_period = inputs[period].receive<unsigned>();
    m_duty   = inputs[duty].receive<unsigned>();
}
```

## Creating main component logic

After the `initialize()` method has finished, the component is ready for normal operation. In this state, the runtime will repeatedly call the `process()` method, where you can implement the main logic of your component. The invocation of this method is potentially concurrent with other components. You can read input ports, write output ports and do any kind of calculation here. It is good practice to keep the implementation of the `process()` method short, as depending on the runtime, it can take processing time from other components. Longer operations should be split into multiple invocations or done asynchronously. If your component requires looping (e.g periodically performing some operations) you should take care of two things:
* **Yield to the runtime.** The `process()` method is invoked in a loop by the runtime already and you are expected to yield execution time to other components. You can perform a yield manually (_TODO: define API_), by communicating on input and output ports or sleeping (_TODO: define API_).
* **Check for component termination.** The runtime can request the component to terminate and stop calling the `process()` method after the current invocation has finished. You can check whether the component is flagged for termination by calling the `should_run()` method.

Most of the time you want your components to have output ports, so they can send the results of their operation to other components downstream the dataflow network. In our PWM example, we already registered the single output port we needed in the constructor body. Now it is time to use it and send messages to other components that will use our PWM component. You can access output ports with the `outputs` member variable the same way you did with input ports. You can create output messages by calling the templated `send()` method. Make sure to match the type of the message with the type specified when you registered the output port. 

```c++
virtual void process(void) override
{
    // Options can change during runtime, check them here as well...
    if(inputs[period].has_message())
    {
        m_period = inputs[period].receive<unsigned>();
    }
    if(inputs[duty].has_message())
    {
        m_duty = inputs[duty].receive<unsigned>();
    }

    // Block execution until the next tick of the clock
    inputs[clk].receive<bool>();

    // Calculate PWM output level based on the counter value
    if(m_counter < (m_duty / 100.0f) * m_period)
    {
        outputs[out].send<double>(1.0f);
    }
    else
    {
        outputs[out].send<double>(0.0f);
    }

    // Increment counter value
    m_counter = (m_counter + 1) % m_period;
}
``` 


