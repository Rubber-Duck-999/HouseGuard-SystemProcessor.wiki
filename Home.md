# Welcome to the HouseGuard-SystemProcessor wiki!


## Behaviour
Monitors queue health between components as well as accessing the OS to calculate component performance in its use. 
Shutdowns and restarts components if told. 
Detects if components have issues or unresponsive

## System Processor Requirements
1. The component must periodically check on amount of queues open every 5 minutes. Determine whether their size breaches queue sizes, if so publish issue notice with the named queue.
1. If a request power topic is received the component must shutdown that process that is listed e.g. DBM and restart if also informed. It should check this message periodically every 10 seconds.
1. If the component finds a component not running on the process list it must publish a Failure message if the component is not FH. If the component is FH it must attempt to restart the node up to 3 times. If the node does not start up successfully it must publish an event message.
1. The component must check the memory space of the target routinely that free space is not being sucked up. The prime objective is to alert through an issue notice if this is noticed at memory capacity of over 5% per 7 days.


## Interface

| Subscribe Topics | Publish Topics     |
| ---------        |:------------------:|
| Request Power    | Failure(Component) |
|                  | Event (SYP)        |

## Events

* Component Shutdown
* Component failed to shutdown
* CPU high usage
* Low memory left
