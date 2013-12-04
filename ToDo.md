An incomplete list of tasks for the project:
 * Decide on how many debug/verbosity levels we should have and set prints appropriately and add any additional ones needed. (Eg relay thread start/stop)
 * See if we can programatically disconnect the host device
 * Isochronous transfers
 * See if there are any other standard control requests we need to do something special for
 * Write c wrappers for the classes where needed
 * Make it into a library
 * FaceDancer software compatibility
 * FaceDancer hardware compatibility (possibly not worth the time/effort)
 * Relay device over ethernet
 * Fix polling CPU usage of idle relay threads (most likely this will involve splitting each into a reader and a writer, readers can use poll, aio_suspend, or libusb sync read timeouts to wait for input and sleep a bit, writers will just monitor the queue using a mutex)