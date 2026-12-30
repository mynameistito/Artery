# Add public transfers paused on desktop

The desktop form offers an unchecked Add paused toggle for explicit peers
and for DHT once. Both routes save a concrete peer list. Magnet intake
still resolves and validates metadata before admission, including the
initial loopback lookup for DHT once.

Publish a new paused job through the queue's atomic stopped admission.
Running adds continue through the original route, including reopening
removed jobs. The stopped API refuses existing identifiers. Peer exchange,
persistent DHT, local discovery and tracker approval use distinct admission
APIs and cannot honor paused intake.

Keep the choice in the form draft. Switching to an unsupported peer mode
blocks submission while the choice is active. Leave the form or clear the
toggle in a supported mode to reset the choice.
