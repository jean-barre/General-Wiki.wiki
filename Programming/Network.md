# NETWORK

# Sockets
Socket programming is a way of connecting two nodes on a network to communicate
with each other. One socket(node) listens on a particular port at an IP, while
other socket reaches out to the other to form a connection. Server forms the
listener socket while client reaches out to the server.

![alt text](img/socket_server.png "Socket server")

**socket creation**  
`int sockfd = socket(domain, type, protocol)`

    - sockfd: socket descriptor, an integer (like a file-handle)
    - domain: integer, communication domain (AF_INET, AF_INET6)
    - type: communication type (SOCK_STREAM: TCP, SOCK_DGRAM: UDP)
    - protocol: Protocol value for Internet Protocol(IP), which is 0


**server socket binding**  
`int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);`  
Binds the socket to the address and port number specified in addr (custom data
structure).

**server socket listen**  
`int listen(int sockfd, int backlog);`  
Puts the server socket in a passive mode, where it waits for the client to
approach the server to make a connection. The backlog, defines the maximum
length to which the queue of pending connections for sockfd may grow.

**server socket accept**  
`int new_socket= accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);`  
It extracts the first connection request on the queue of pending connections for
the listening socket, sockfd, creates a new connected socket, and returns a new
file descriptor referring to that socket.

**client socket connection**  
`int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);`

