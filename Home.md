Welcome to the shvbroker-rs wiki!

## Bidirectional tunnel

1. There is `**/tunnel:create` method returning `tunid` as `String`
1. Upon successful tunnel creation, the `**/tunnel/tunid` node exists
1. client can sen data to the tunnel calling `**/tunnel/tunid:write`
1. The tunnel data exchange is started by first `**/tunnel/tunid:write` call.
1. All responses to `**/tunnel/tunid:write` are send with request-id of first call, but with increasing `SeqNo` attribute value. `SeqNo` can wrap around but it will never be negative 
1. Tunnel is closed when:
   1. `**/tunnel/tunid:close` is called
   1. RpcError message is sent by one of side
   1. There is no traffic for 1 minute
1. Tunnel creation and destruction is signalized by `**/tunnel/tunid:ls:lsmod` signal
