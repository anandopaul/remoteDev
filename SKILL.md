# Remote Odoo Development Workflow

This skill guides setup and daily operation of remote Odoo development with VS Code Remote-SSH and Dev Containers.

## Scenario

Develop Odoo on Dell (Windows) while the Docker container runs on Vaio (Windows/WSL2) over LAN.

## When to Use This Skill

- User asks about setting up remote development
- User has issues with SSH connection
- User wants to attach to remote container
- User needs debugging setup
- User has autoreload issues

## Prerequisites

1. OpenSSH Server installed on Vaio Windows: `Get-Service -Name sshd`
2. SSH keys generated on Dell: `ls ~/.ssh/id_ed25519*`
3. Public key in Vaio authorized_keys: `Get-Content $env:ProgramData\ssh\administrators_authorized_keys`
4. Docker running on Vaio: `docker compose ps`
5. VS Code on Dell with Remote-SSH extension

## Step 1: Verify SSH Connection

```powershell
# On Dell
ssh -vv vaio

# Expected: connects without password prompt
# Success: "Authentication successful" message
```

**Troubleshoot SSH**:
- If "permission denied": Check authorized_keys file on Vaio has correct public key
- If "connection refused": OpenSSH not running on Vaio (`Start-Service sshd`)
- If "no such file or directory": Check SSH key location on Dell

## Step 2: Connect via Remote-SSH

1. Dell: Open VS Code
2. Ctrl+Shift+P → `Remote-SSH: Connect to Host...`
3. Type `vaio` or `anand@192.168.68.68`
4. Press Enter (use SSH key, no password needed)
5. Once connected, open folder: `/home/anandopaul/workspace/odoo_prod`

**Verify connection**:
- VS Code shows "SSH: vaio" in bottom left
- Terminal shows Linux prompt (bash)
- Can run `docker ps` successfully

## Step 3: Attach to Odoo Container

1. In Remote-SSH session, Ctrl+Shift+P
2. `Dev Containers: Attach to Running Container...`
3. Select `odoo_prod-odoo-1` (or similar)
4. VS Code connects inside container

**Verify container attach**:
- Terminal shows container filesystem
- Python IntelliSense works (Pylance)
- Can debug with breakpoints

## Step 4: Edit and Autoreload

1. Edit an Odoo Python file
2. Save (Ctrl+S)
3. Watch Vaio logs: `docker compose logs -f odoo`
4. Odoo auto-reloads (module reload message appears)

**If autoreload doesn't fire**:
- Verify file path in container: `docker exec -it odoo_prod-odoo-1 ls /mnt/extra-addons`
- Test inotify: `docker exec -it odoo_prod-odoo-1 python -c "import inotify_simple"`
- Confirm project is in Vaio WSL2, not Windows host

## Step 5: Remote Debugging (Optional)

### Setup Container

Edit `docker-compose.yml`:
```yaml
odoo:
  image: odoo:19
  command: >
    bash -c "pip install debugpy && python -m debugpy --listen 0.0.0.0:5678 --wait-for-client -m odoo"
  ports:
    - "8069:8069"
    - "5678:5678"
```

Restart: `docker compose down && docker compose up -d`

### Create SSH Tunnel (Dell)

```powershell
ssh -L 5678:localhost:5678 vaio
# Keep this terminal open
```

### Create VS Code Launch Config (Dell)

File: `.vscode/launch.json` (inside Remote-SSH session, create if missing)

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

### Debug

1. Press F5 (Start Debugging)
2. Set breakpoints in VS Code
3. Odoo hits breakpoints; step through code
4. Inspect variables in VS Code debugger

## Troubleshooting

| Problem | Solution |
|---------|----------|
| SSH won't connect | Run `ssh -vv vaio` for debug output; check authorized_keys on Vaio |
| Dev Containers extension missing container | Run `docker compose ps` in Remote-SSH terminal to verify container is running |
| Autoreload not working | Confirm project is in Vaio WSL2, not Windows host; check inotify availability |
| Debug attach fails | Verify SSH tunnel is running; check port 5678 in docker-compose.yml; ensure debugpy is listening |
| Slow file I/O in editor | Project is likely on Windows host; move to Vaio WSL2 for better performance |

## Quick Commands

```powershell
# Dell
ssh vaio                           # Connect to Vaio
ssh -vv vaio                       # Debug SSH connection
ssh -L 5678:localhost:5678 vaio    # SSH tunnel for debugging

# Vaio WSL2 (via Remote-SSH or direct WSL terminal)
cd /home/anandopaul/workspace/odoo_prod
docker compose up -d               # Start Odoo + DB
docker compose down                # Stop services
docker compose logs -f odoo        # Watch Odoo logs
docker compose ps                  # Service status

# Inside Remote-SSH in VS Code
docker ps                          # List running containers
docker exec -it odoo_prod-odoo-1 bash  # Shell into container
```

## Tips

- **Always use SSH keys**, not passwords (ed25519 recommended)
- **Keep project in Vaio WSL2**, not Windows host (file watchers work better)
- **Use SSH tunnels for debug ports**, not exposed TCP (more secure)
- **Run `docker compose up -d` once**, it persists until you stop it
- **Watch logs while editing** to confirm autoreload is working
- **For rapid iteration**: edit → save → watch logs → repeat
