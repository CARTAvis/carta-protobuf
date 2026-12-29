.. _session-layer:

Session Layer
-------------

Sessions will utilise the the WebSocket protocol, as the frontend will be browser-based. Initial session establishment will occur using HTTP, and then be upgraded to WebSocket. Session management will be handled by a session ID being passed from backend to frontend on initial connection. After a lost connection, the frontend passes the session ID to the backend again, and builds the session again with the usual messages. See :ref:`resume-the-session`.

