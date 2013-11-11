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