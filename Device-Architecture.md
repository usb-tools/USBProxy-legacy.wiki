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