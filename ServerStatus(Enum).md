An Enum to represent the status of the Server posible stats:

1. UNKNOWN - the state of the Server is not known <- how could have known
1. NOT_STARTED - the server is preparing to start
1. STARTING - the server is starting <- obvious
1. EMPTY - the server is running but no client is connected
1. READY - the server is running and at leats one client is connected
1. FULL - the server is running and cannot accept more connections
1. SHUTDOWN - the server is shutting down
1. OVERFILLED - the amount of connected clients exceeds the configuered limit
