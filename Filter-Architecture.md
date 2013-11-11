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
