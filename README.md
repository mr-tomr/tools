# tools

Assorted offensive-security tooling. Prebuilt binaries are hosted here so the
Ligolo-ng command builders can point at stable, direct download links.

## ligolo

Ligolo-ng **v0.9.3** (`proxy` + `agent`) for common platforms, from the official
release: https://github.com/nicocha30/ligolo-ng/releases/tag/v0.9.3

| Platform | Proxy | Agent |
|----------|-------|-------|
| Linux amd64 | [`proxy_linux_amd64`](ligolo/proxy_linux_amd64) | [`agent_linux_amd64`](ligolo/agent_linux_amd64) |
| Linux arm64 | [`proxy_linux_arm64`](ligolo/proxy_linux_arm64) | [`agent_linux_arm64`](ligolo/agent_linux_arm64) |
| Windows amd64 | [`proxy_windows_amd64.exe`](ligolo/proxy_windows_amd64.exe) | [`agent_windows_amd64.exe`](ligolo/agent_windows_amd64.exe) |
| Windows arm64 | [`proxy_windows_arm64.exe`](ligolo/proxy_windows_arm64.exe) | [`agent_windows_arm64.exe`](ligolo/agent_windows_arm64.exe) |
| macOS amd64 | [`proxy_darwin_amd64`](ligolo/proxy_darwin_amd64) | [`agent_darwin_amd64`](ligolo/agent_darwin_amd64) |
| macOS arm64 | [`proxy_darwin_arm64`](ligolo/proxy_darwin_arm64) | [`agent_darwin_arm64`](ligolo/agent_darwin_arm64) |

Raw download base:
`https://raw.githubusercontent.com/mr-tomr/tools/main/ligolo/`

On Linux/macOS: `chmod +x <binary>` after download. On Windows, drop
`wintun.dll` beside the binaries. Licensed under MIT — see [LICENSE](ligolo/LICENSE).

> The Ligolo-ng proxy runs on the **operator**; the agent runs on the **pivot**.
