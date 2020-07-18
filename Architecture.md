
### Device Agent

One of the core concepts of the DGW is the _Device Agent_ - an executable (preferably platform independent, but in most cases they are dependent due to the different libraries for accessing the hardware), which implements the low-level communication with the actual device using its interface and protocol (e.g., talking via GPIO to temperature sensor, reading data via USB or detecting beacons via BLE). This is the left side of the communication in the Figure below.

![](https://github.com/linksmart/device-gateway/wiki/figures/device-agent.png)

The right side of it describes how the _Device Agent_ communicates with the DGW managing its execution: it is done using the most universal and ubiquitous interface - standard system input and output streams (_stdin_, _stdout_ correspondingly). The standard system error stream (_stderr_) is used for logging purposes (data written into _stderr_ will be forwarded to DGW for output in the debug console).

### Process Manager

The _Device Agent_ executable is not aware of the DGW and its interfaces. It is a standalone program that can be executed manually from a command line. In the DGW context, this program is executed and managed by the DGW's _Process Manager_, as depicted in the Figure below (a high-level overview of the DGW architecture):

![](https://github.com/linksmart/device-gateway/wiki/figures/process-manager)

The core of the system is the _Process Manager_ that reads devices/resources configuration and executes corresponding device agents and redirects the system streams (_stdin_/_stdout_/_stderr_). _Process Manager_ supports 3 types of agent execution: _task_, _timer_ and _service_.

-   _task_ execution means the _Device Agent_ is executed only once per request coming from _Services_ component. The last value is cached for a given TTL period.
-   _timer_ execution is similar to the task execution, but initiated by the _Process Manager_ periodically (using interval value from the configuration). The value is cached in between the executions.
-   _service_ execution means the _Device Agent_ is running as a process and producing output into _stdout_ constantly. The last value is cached as well.

### Services

The _Services_ component is responsible for establishing communication with the devices connected to the DGW by applications and services over the network via standardised protocols. In current implementation, REST and MQTT protocols are supported.

The _Services_ component creates a corresponding RESTful endpoint for each devices/resources configured with REST protocol and establishes a MQTT publication connection for devices/resources configured to use MQTT protocol. This component passes data from POST/PUT/DELETE HTTP requests to the corresponding _Device Agents_ by writing it to their _stdin_and returning the (cached) value received from _stdout_ to the HTTP GET requests. For resources configured to use MQTT, all messages written to _stdout_ by the corresponding _Device Agents_ are published to the configured MQTT broker.