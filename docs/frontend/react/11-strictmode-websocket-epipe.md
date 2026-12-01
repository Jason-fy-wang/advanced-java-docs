---
tags:
  - React
  - websocket
  - Vite
  - EPIPE
  - StrictMode
---

# React Strict Mode, WebSockets, and Vite `EPIPE`

## Summary

The VM console frontend showed these messages while opening its WebSocket:

```text
WebSocket is closed before the connection is established
[vite] ws proxy socket error: Error: write EPIPE
websocket: close 1006 (abnormal closure): unexpected EOF
```

The browser Network panel still showed `101 Switching Protocols`. That means
the WebSocket handshake succeeded and was then closed very quickly. In this
application, React development-mode `StrictMode` initiated that early close:
removing `<StrictMode>` made the issue disappear.

## The connection path

```text
Browser -- WebSocket --> Vite proxy -- WebSocket --> Manager -- WebSocket --> Agent
```

The browser URL is correctly a WebSocket URL:

```text
ws://192.168.20.21:5173/api/v1/vms/<vm-id>/console
```

The manager may register the route as an HTTP `GET` handler because a
WebSocket handshake starts as a `GET` request with `Upgrade: websocket`. A
`101 Switching Protocols` response then changes it into a WebSocket. Do not
change `new WebSocket(...)` to an `http://` URL; it must use `ws://` or
`wss://`.

## Internal reason

The original console effect created a socket immediately:

```tsx
useEffect(() => {
  const socket = new WebSocket(managerApi.consoleURL(vm.id));
  return () => socket.close();
}, [vm.id]);
```

React Strict Mode is a development-only check. On an initial mount it performs
an extra effect setup/cleanup sequence to expose effects that fail to release
resources.

Without Strict Mode:

```text
Drawer mounts -> create WebSocket -> connection stays open
Drawer unmounts -> close WebSocket
```

With Strict Mode in development:

```text
1. Effect runs             -> WebSocket #1 starts connecting
2. Test cleanup runs       -> WebSocket #1 is closed immediately
3. Effect runs again       -> WebSocket #2 is the real connection
```

WebSocket #1 can reach Vite, the manager, or the agent before cleanup closes
it. The intentional early close produces a misleading error cascade:

| Component | What it observes |
| --- | --- |
| Browser | A socket closed while still connecting. |
| Vite proxy | It writes proxied bytes to a peer that already closed: `EPIPE`. |
| Agent | The manager-side peer disappears without a close frame: `1006`. |

Thus, `EPIPE` is a consequence of the early close, not proof that the Vite
proxy target is wrong.

## Recommended solution

Keep `<StrictMode>` enabled. Defer opening the socket by one browser task and
cancel the scheduled work in effect cleanup. Strict Mode cleanup occurs before
that task runs, so its test pass creates no real network connection.

Replace the console connection effect in `ConsoleDrawer.tsx` with:

```tsx
useEffect(() => {
  let disposed = false;
  let socket: WebSocket | null = null;

  const connectTimer = window.setTimeout(() => {
    if (disposed) return;

    socket = new WebSocket(managerApi.consoleURL(vm.id));
    socketRef.current = socket;

    socket.onopen = () => {
      if (disposed) return;
      setConnected(true);
      setError("");
    };

    socket.onmessage = (event) => {
      if (disposed) return;
      setLines((current) => [...current, String(event.data)].slice(-1000));
    };

    socket.onerror = () => {
      if (!disposed) setError("Console connection failed or is unavailable.");
    };

    socket.onclose = () => {
      if (disposed) return;
      setConnected(false);
      if (socketRef.current === socket) socketRef.current = null;
    };
  }, 0);

  return () => {
    disposed = true;
    window.clearTimeout(connectTimer);
    if (socketRef.current === socket) socketRef.current = null;
    socket?.close(1000, "Console drawer closed");
  };
}, [vm.id]);
```

The resulting lifecycle is:

```text
Strict Mode pass 1: schedule connection -> cleanup cancels timer -> no socket
Strict Mode pass 2: schedule connection -> timer runs -> one real socket
```

The `disposed` checks also stop stale callbacks from an old socket changing UI
state after the drawer has closed or the VM has changed.

## Backend resilience

The manager and agent should still tolerate client disconnects. The manager
console bridge should log which direction ended, send a normal close control
frame (`1000`) for deliberate shutdown, and send `1011` with a short reason
when it cannot reach the agent console after the frontend upgrades.

## Future diagnostics

Use browser DevTools **Network > WS** to distinguish real backend problems:

| Observation | Meaning |
| --- | --- |
| `101 Switching Protocols`, then a close | Handshake works; inspect the manager bridge and close code. |
| `502 Bad Gateway` | Manager cannot connect to the registered agent console endpoint. |
| `409 Conflict` | The agent has no active console pipes for that VM. |
| No response / refused connection | Vite cannot reach the manager, or the manager is not listening. |

Production builds do not perform React Strict Mode's extra development effect
cycle. The deferred connection keeps the development console quiet while
retaining Strict Mode's useful checks.
