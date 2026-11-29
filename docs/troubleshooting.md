# Resolve connection failures

## Port or profile already in use

The host does not adopt a running Chrome or existing Serve handler. Choose spare ports with `--cdp-port` and `--tailnet-port`. Use a separate kit profile if another host uses the default profile.

Do not kill a process merely because it owns the desired port. Check its purpose first.

## Chrome rejects the Host header

An HTTP 500 containing `Host header is specified and is not an IP address or localhost` means the discovery or WebSocket request used the tailnet hostname as its Host header. Use the shared discovery helper and set `Host: localhost` for the WebSocket connection as well.

## Discovery works, but WebSocket fails

Do not connect to the `localhost` address returned by discovery from the remote machine. The helper replaces the authority with the remote endpoint and keeps the current browser path. Chrome restarts invalidate previous browser paths.

## The Mac restarted or the process was force-killed

The kit does not install an autostart service. Restart the host manually after inspecting any leftover resources. A force kill or power failure cannot run cleanup.

Inspect the configured handlers:

```bash
tailscale serve status --json
```

After confirming that a handler is the abandoned kit route, remove only its port. For a kit that used `9223`:

```bash
tailscale serve --tcp=9223 off
```

Preserve unrelated handlers. Never use `tailscale serve reset` as kit cleanup. Profile locks live beside the profile at `<profile>.cdp-kit-lock/`. Port locks live at `~/Library/Application Support/chrome-agent/locks/serve-<port>.lock/`. Each contains an `owner.json` file with the host process PID and start timestamp.

Inspect both locks and verify the corresponding host and Chrome processes are no longer running before manually removing stale locks. A PID alone does not prove identity, because operating systems reuse PIDs. Do not delete the browser profile to clear a lock, and do not remove Chrome's own locks while Chrome is running.

## The remote environment cannot connect

Check that Tailscale is online, the Mac is awake, the host command is running, and grants or ACLs allow the caller to reach the selected TCP port. This kit does not change those permissions.

A local tailnet test does not prove another device's policy permits access. Run `probe` from the actual remote environment. If its administrator prohibits remote browser control, use an approved environment.
