## Device
### callbacks
 * int setup_packet(byte[8] request,byte[data]): for setup requests, here the data could be in or out depending on the request
 * int receive_packet(byte endpoint,byte[] data): this is called by our library when we need to send packets to a device implementation
 * int reset(): when we need to reset to it's initial state

### functions
 * int send_packet(byte endpoint,byte[] data): when the device needs to send a packet

### examples(that people would use or would be included as examples or whatever)
 * physical device via libusb
 * tcp/ip interface
 * device emulated by BBB
 * facedancer emulation (i think the simplest way to handle this at a reasonable level of abstraction, is to write a interface that matches the MAXUSBApp class in the facedancer code, this could run either directly on the BBB or talk to the TCP/IP interface above)

## Filtering
(I'm talking here purely about filtering that takes place in the code on the BBB, a particular implementation can certainly be talking to a different device which is making the actual decisions over TCP/IP, and it certainly doesn't stop something w/in the device or host implementation adding it's own filtering.)
### callbacks
 * int filter_packet(byte[] data): several of these can be registered, on a per endpoint basis. we can certainly provide convenience functions under the hood to register for all endpoints.
 * int filter_setup(byte[8] request,byte[] data): as above but for setup requests

### functions
 * int register_packet_filter(byte endpoint, function_pointer function, byte location): location can either be host or device side
 * int register_setup_filter(function_pointer function, byte location): location can either be host or device side

### examples (this is probably the biggest interface in terms of potential uses)
 * log traffic (TCP/IP or locally)
 * too early in the morning here for me to think of much more atm

## Injection
### functions
 * int send_packet_host(byte endpoint,byte[] data, byte filters): filters can choose to apply host and/or device side filters or neither
 * int send_packet_device(byte endpoint,byte[] data, byte filters)
 * int send_setup_host(byte[8] request,byte[] data, byte filters): it's worth mentioning here that the data would be coming back to the injection function, not to the device
 * int send_setup_device(byte[8] request,byte[] data, byte filters): it's worth mentioning here that the data would be coming back to the injection function, not to the host

### examples (this interface could be use to listen for packets to inject via)
 * TCP/IP
 * serial
 * named pipes
 * message queues
 * log playback

## Host
### callbacks
 * int receive_packet(byte endpoint,byte[] data): this is called by our library when we need to send packets to a device implementation
 * int reset(): when we need to reset to it's initial state

### functions
 * int send_packet(byte endpoint,byte[] data): when the device needs to send a packet
 * int setup_packet(byte[8] request,byte[data]): for setup requests, here the data could be in or out depending on the request

### examples(that people would use or would be included as examples or whatever)
 * using gadgetfs
 * tcp/ip interface
 * host emulated by BBB