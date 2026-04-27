# Remote Odoo Development Setup (Windows Dell → Vaio WSL2 Docker)

Complete guide for developing Odoo on a Dell laptop while the Docker container runs on a Vaio laptop on the same LAN.

## Architecture

- **Dell (Development Machine)**: VS Code with Remote-SSH + Dev Containers extensions
- **Vaio (Server Machine)**: Docker Desktop (WSL2 backend), OpenSSH Server, Odoo in Docker
- **Connection**: SSH tunnel for secure, encrypted communication
- **Code Storage**: `/home/anandopaul/workspace/odoo_prod` in Vaio WSL2 (enables inotify/autoreload)

## Quick Start

### Prerequisites
- Both machines on same LAN
- Admin rights on both machines
- Docker Desktop on Vaio (WSL2 backend enabled)
- VS Code on Dell
- OpenSSH Server installed on Vaio Windows

### 1. Install VS Code Extensions (Dell)

```powershell
# Install the following extensions in VS Code:
# - Remote - SSH (ms-vscode-remote.remote-ssh)
# - Dev Containers (ms-vscode-remote.remote-containers)
# - Python (ms-python.python)
# - Pylance (ms-python.vscode-pylance)
```

### 2. Generate SSH Keys (Dell)

```powershell
# On Dell PowerShell
ssh-keygen -t ed25519 -C "dell-to-vaio" -f ~/.ssh/id_ed25519
# Press Enter twice (no passphrase)

# View public key
cat $env:USERPROFILE\.ssh\id_ed25519.pub
# Copy the entire output
```

### 3. Configure SSH on Vaio

```powershell
# On Vaio PowerShell (as Administrator)

# Add Dell's public key to administrators_authorized_keys
Add-Content -Path "$env:ProgramData\ssh\administrators_authorized_keys" -Value "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIINV/WWBVrqZM0h5iJ5oV+uK75lLfW9xmHo3Z01zZsMr anandopaul@gmail.com"

# Fix permissions
icacls "$env:ProgramData\ssh\administrators_authorized_keys" /inheritance:r
icacls "$env:ProgramData\ssh\administrators_authorized_keys" /grant:r "NT AUTHORITY\SYSTEM:(F)"
icacls "$env:ProgramData\ssh\administrators_authorized_keys" /grant:r "BUILTIN\Administrators:(F)"

# Restart SSH
Restart-Service sshd
```

### 4. Test SSH Connection (Dell)

```powershell
ssh anand@192.168.68.68
# Should connect WITHOUT password
exit
```

### 5. Configure SSH Config (Dell)

Create or edit `C:\Users\anand\.ssh\config`:

```
Host vaio
  HostName 192.168.68.68
  User anand
  IdentityFile C:\Users\anand\.ssh\id_ed25519
```

### 6. Start Docker on Vaio

```powershell
# On Vaio, in WSL terminal
cd /home/anandopaul/workspace/odoo_prod
docker compose up -d

# Verify
docker compose ps
```

### 7. Connect from Dell (VS Code Remote-SSH)

1. Open VS Code on **Dell**
2. Press `Ctrl+Shift+P` → `Remote-SSH: Connect to Host...`
3. Select or type `vaio`
4. Enter password or use SSH key (passwordless recommended)
5. Open folder: `/home/anandopaul/workspace/odoo_prod`

### 8. Attach to Odoo Container (Dev Containers)

1. In the Remote-SSH session, press `Ctrl+Shift+P`
2. Select `Dev Containers: Attach to Running Container...`
3. Pick the `odoo_prod-odoo-1` container
4. You're now inside the container environment

### 9. Verify It Works

- Edit an Odoo Python file in VS Code (from Dell)
- Save it
- Watch Odoo logs on Vaio: `docker compose logs -f odoo`
- Confirm Odoo auto-reloads or prints module reload messages

## Key Information

| Item | Value |
|------|-------|
| **Dell Username** | anand |
| **Vaio Username** | anand |
| **Vaio IP Address** | 192.168.68.68 |
| **Vaio SSH Port** | 22 |
| **Odoo Project Path (Vaio WSL)** | /home/anandopaul/workspace/odoo_prod |
| **Odoo Version** | 19 |
| **Docker Compose Status** | `docker compose ps` |
| **Odoo Container Logs** | `docker compose logs -f odoo` |

## Troubleshooting

### SSH Connection Refused
- Verify OpenSSH Server is running on Vaio: `Get-Service -Name sshd`
- Check firewall allows port 22: `Get-NetFirewallRule -DisplayName "*SSH*"`
- Verify authorized_keys has the correct public key: `Get-Content $env:ProgramData\ssh\administrators_authorized_keys`

### Dev Containers Extension Can't See Docker
- Run `docker ps` in Remote-SSH terminal to verify Docker CLI works
- Ensure Docker Desktop WSL2 integration is enabled on Vaio

### Autoreload Not Firing
- Confirm project files are mounted into container: `docker exec -it <container-id> ls /mnt/extra-addons`
- Test inotify: `docker exec -it <container-id> python -c "import inotify_simple; print('inotify working')"`
- If not working, ensure project is stored in Vaio WSL2 filesystem (not Windows host)

### SSH Key Permission Denied
- Run as Administrator on Vaio
- Use `administrators_authorized_keys` path, not user `.ssh` folder
- Verify permissions: `icacls $env:ProgramData\ssh\administrators_authorized_keys`

## Remote Debugging (Optional)

### Setup debugpy

1. Edit `docker-compose.yml` to expose debugpy port:
```yaml
odoo:
  image: odoo:19
  ports:
    - "8069:8069"
    - "5678:5678"  # debugpy port
  command: >
    bash -c "pip install debugpy && python -m debugpy --listen 0.0.0.0:5678 --wait-for-client -m odoo"
```

2. On Vaio, start container: `docker compose up -d`

3. On Dell, create SSH tunnel:
```powershell
ssh -L 5678:localhost:5678 vaio
# Keep this terminal open
```

4. In VS Code (Dell), create `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach to remote Odoo",
      "type": "python",
      "request": "attach",
      "connect": { "host": "localhost", "port": 5678 },
      "pathMappings": [
        { "localRoot": "/home/anandopaul/workspace/odoo_prod", "remoteRoot": "/opt/odoo" }
      ]
    }
  ]
}
```

5. Press `F5` to attach debugger

## Quick Commands Reference

```powershell
# On Vaio - Start/Stop Docker
docker compose up -d        # Start all services
docker compose down         # Stop all services
docker compose logs -f odoo # Watch Odoo logs

# On Dell - SSH to Vaio
ssh vaio                    # Connects to 192.168.68.68
ssh -vv vaio               # Debug SSH connection
ssh -L 5678:localhost:5678 vaio  # SSH tunnel for debugging

# On Dell - Remote-SSH in VS Code
# Ctrl+Shift+P → Remote-SSH: Connect to Host... → vaio
# Then open folder: /home/anandopaul/workspace/odoo_prod
```

## What Not To Do

❌ Don't use SMB network shares — causes poor autoreload performance  
❌ Don't expose Docker API over TCP without TLS — security risk  
❌ Don't store project in Windows host filesystem on Vaio — inotify won't work well  
❌ Don't skip SSH key setup — password auth is less secure  

## Next Steps

1. Edit an Odoo module file from Dell VS Code
2. Save and watch Odoo auto-reload on Vaio
3. Set breakpoints and debug via SSH tunnel
4. Happy remote development! 🚀
