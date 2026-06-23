# Network Architecture

![Zero-Trust Architecture](images/architecture.png)


### Future improvements

 - Isolating `step-ca` on a separate vlan and physical device
  - building out native cross platform `arm64`/`x86_64` CI/CD runners
  - general cluster additions, such as storage, backups, etc.
  - private bitcoin node

### Firewall sample

By default, a **Default Deny (Implicit Deny)** policy is enforced across all zone boundaries. Traffic is dropped unless explicitly permitted by a rule. Some high level examples are listed below. Currently external access is limited to WireGuard, and contained to sandboxed vlan.

| Src | Dest | Port | Policy | Description |
| :--- | :--- | :---: | :---: | :--- |
| **WAN** (Internet) | `v10`, `v20`, `v97`, ... | Any | **DENY** | Block all unsolicited inbound traffic to internal zones. |
| **v97** (User Space) | `v40` | `80`, `443` | **ALLOW** | Forward HTTP/S traffic to `Caddy` and `k3s` for local network application hosting. |
| **v97** (User Space) | `v40` | `6443` / TCP | **ALLOW** | Allow developer workstation (`kubelet`) to communicate with the `k3s` control plane. |
| **All Zones** | `v10` (Mgmt) | `53` / UDP, TCP | **ALLOW** | Permit DNS query resolution from all local nodes to `AdGuard DNS`. |
| **All Zones** | `WAN` | `53` / UDP, TCP | **DENY** | Block all zones from bypassing centralized DNS |
