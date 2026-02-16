# shvbroker-rs wiki

## Bi-Directional Tunnel

### Tunnel Lifecycle

1. A tunnel is created by calling `**/tunnel:create`.
2. The response includes a `tunid` (string).
3. After creation, the node `**/tunnel/{tunid}` is available.
4. The client sends data using `**/tunnel/{tunid}:write`.
5. Tunnel communication **starts with the first `write` call** with `RQ_ID_1`.
6. Data is sent to tunnel by calling `**/tunnel/{tunid}:write`.
6. Data is received from tunnel as endless stream of RPC responses with request_id == `RQ_ID_1`.
6. All responses to `**/tunnel/{tunid}:write`:
   - Use the **original request ID** from the first `write` call
   - Include an incrementing `SeqNo`

### Request ID Handling

- The request ID from the **first** `write` call **must be reused**.
- The request ID of subsequent `write` calls is **not currently validated**.

### Message Loss Detection

- `SeqNo` is used to detect **lost messages**, especially over unreliable transports (e.g., CAN bus, serial).
- **No retransmission or correction mechanism** is currently defined.

---

### Tunnel Closure Conditions

The tunnel is closed when any of the following occur:

- A call to `**/tunnel/{tunid}:close`
- Either side sends an `RpcError` message
- No data is exchanged for **1 minute**

---

### Tunnel Lifecycle Signals

- Tunnel creation and destruction are announced via the  
  `**/tunnel/{tunid}:ls:lsmod` signal



