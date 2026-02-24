# PostgreSQL HA Cluster — Patroni + etcd + HAProxy + PgBouncer

A production-grade highly available PostgreSQL cluster built with modern open-source tools. Automatically handles failover, leader election, traffic routing, and connection pooling — no manual intervention needed when a node goes down.

---

## Architecture

![alt text](image-1.png)

---

## Virtual Machines

| VM | IP | RAM | Role |
|---|---|---|---|
| pg-master | 192.168.56.10 | 1GB | PostgreSQL primary + Patroni + etcd |
| pg-replica1 | 192.168.56.11 | 1GB | PostgreSQL replica + Patroni + etcd |
| pg-replica2 | 192.168.56.12 | 1GB | PostgreSQL replica + Patroni + etcd |
| haproxy | 192.168.56.20 | 512MB | HAProxy + PgBouncer |

---


## Ports (all accessible from your laptop)

| Port | Host | What |
|---|---|---|
| 6432 | 192.168.56.20 | PgBouncer — connect your app here |
| 5000 | 192.168.56.20 | HAProxy → primary only |
| 5001 | 192.168.56.20 | HAProxy → replicas only |
| 7000 | 192.168.56.20 | HAProxy stats (open in browser) |
| 8008 | 192.168.56.10 | Patroni REST API (pg-master) |

## Project Structure

```
patroni-vagrant/
├── Vagrantfile                          # Creates 4 VMs
├── bootstrap.sh                         # Installs Python on each VM
├── ansible.cfg                          # Ansible settings
├── inventory                            # VM IPs and SSH keys
├── playbook.yml                         # Runs all roles in order
└── roles/
    ├── common/tasks/main.yml            # Installs PostgreSQL + Patroni
    ├── etcd/                            # etcd cluster on all PG nodes
    ├── patroni/                         # Patroni config + systemd service
    ├── haproxy/                         # HAProxy routing config
    └── pgbouncer/                       # PgBouncer connection pooling
```


---

## How to Run

### Step 1 — Start the VMs (Windows CMD)
```cmd
vagrant up
```

### Step 2 — Run Ansible (WSL)
```bash
ansible-playbook playbook.yml
```

---

## Verification

### 1 — Check cluster status
```bash
curl http://192.168.56.10:8008/cluster | python3 -m json.tool
```
Expected: pg-master as `leader`, both replicas as `replica` with `lag: 0`

### 2 — Connect via HAProxy to primary
```bash
psql -h 192.168.56.20 -p 5000 -U postgres -c "SELECT inet_server_addr(), pg_is_in_recovery();"
```
Expected: `192.168.56.10` | `f` → connected to primary

### 3 — Connect via HAProxy to replica
```bash
psql -h 192.168.56.20 -p 5001 -U postgres -c "SELECT inet_server_addr(), pg_is_in_recovery();"
```
Expected: `192.168.56.11` or `.12` | `t` → connected to replica

### 4 — Connect via PgBouncer
```bash
psql -h 192.168.56.20 -p 6432 -U postgres -c "SELECT inet_server_addr(), pg_is_in_recovery();"
```
Expected: `192.168.56.10` | `f` → routed to primary through connection pool

### 5 — HAProxy stats dashboard
Open in browser: `http://192.168.56.20:7000`

---

## Failover Test

### Step 1 — Note current leader
```bash
curl http://192.168.56.10:8008/cluster | python3 -m json.tool
```

### Step 2 — Kill the primary
```cmd
vagrant halt pg-master
```

### Step 3 — Wait 15-30 seconds, check new leader
```bash
curl http://192.168.56.11:8008/cluster | python3 -m json.tool
```
One replica will now show `"role": "leader"` — elected automatically.

### Step 4 — Connect via same address — still works!
```bash
psql -h 192.168.56.20 -p 5000 -U postgres -c "SELECT inet_server_addr(), pg_is_in_recovery();"
```
Different IP in the result, same connection address — HA works! 

### Step 5 — Bring old master back as replica
```cmd
vagrant up pg-master
```
It rejoins the cluster automatically as a replica — no manual steps needed.

---

