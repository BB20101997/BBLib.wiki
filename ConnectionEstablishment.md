This class is there to establish the clients connection to the server.

The constructor take the hostname and a port number,
by later calling getSocket() the socket of the upon creation established connection is returned.

It should be noted that even thought a SSLConnection is established the **server doesn't has to have a valid certificat**!!!
Also all Exceptions are logged and ignored and in case of an exception the socket will be NULL!