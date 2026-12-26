# 0141. Expose effective queue speed mode in native management

Native RPC v1 and stdio MCP expose `speed_mode` with empty parameters and
`set_speed_mode` with exactly one Boolean `alternate` field. Both return an
object with the Boolean `alternate` field. Reads evaluate the saved policy at
the current UTC time. Writes select a profile until the next schedule transition
using the same queue command lock and policy as the WebUI.

Native writes require control scope. MCP requires an explicit
`--allow set_speed_mode` grant, which also requires control on a connected
listener. The v1 server advertises `speedMode: true`. Connected MCP hides both
operations and refuses a setter grant when the advertisement is absent or false.

The existing bounded audit records `set_speed_mode` with ID `queue` inside the
command lock before publishing the change. The record contains the request
name, queue ID and timestamp. WebUI toggling remains a listener-only operation.
