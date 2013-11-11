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
