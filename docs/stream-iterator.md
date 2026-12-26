# Stream iterator accounting

Apply the zero-copy series in lexical order, including 0021. The patch changes ordinary stream reads and writes only. No new ioctl or wire format is introduced. The zero-copy ABI marker remains 20.

Both page copy helpers advance the iterator. Subtracting the running byte count from its remaining length a second time can end a call early and put a short frame in the middle of a message. With an empty ring, verify a 10304-byte write using the zero-copy receiver. Expect 4096, 4096 and 2112 bytes in frame order. Also verify a 20544-byte reply, full payload equality and ring wrap. Keep retrying legitimate short I/O under backpressure.

The running module can be checked via /sys/module/thunderbolt_stream/srcversion. A hot swap does not change the module selected at the next boot.
