There are a few options for setsockopt

TCP_NODELAY no buffering, send quick as it can

TCP_QUICKACK ack immediately, disable Naggle's algorithm

If we want the connection to have keep alive option then these parameters need to be set

TCP_KEEPIDLE how long the idle period before send keep alive

TCP_KEEPINTVL keep alive interval

TCP_KEEPCNT number of probes

