# Welcome to the HouseGuard-SystemProcessor wiki!
The hearbeat of the system and easily the most important to ensure the system does not fail.

## Behaviour
Monitors health of the components as well as accessing the OS to calculate component performance in its use. 
Restart the OS if needed. Detects if components have shutdown.

## System Processor Requirements
1. The component must determine how many images camera monitor has created and alert if memory is high. It must delete them if they are older than 5 days.
1. The node must publish a status update every minute on the components that are not alive. If a component is not alive between 8:00am and 8:30am then it must not publish a failure message. 
1. If the component finds a component not running on the process list it must publish a Failure message if the component is not FH. If the component is FH it must attempt to restart the hardware and publish a email telling the user about the manual restart. This must be checked every minute. The failure message cannot be sent if a message has already been sent for that node.

## Interface

| Subscribe Topics | Publish Topics     |
| ---------        |:------------------:|
|                  | Failure(Component) |
|                  | Event (SYP)        |
|                  | Status Update      |

## Events

* Fault Handler is dead
* CPU high usage
* Low memory left

## Status

* CPU
* MEMORY
* Components alive
* Live time