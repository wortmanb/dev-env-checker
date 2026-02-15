# Local Dev Environment Checker

A comprehensive CLI tool that validates the health of your local development environment. Checks all essential services and resources in one command.

## Features

- **Kubernetes Cluster** — Node health, pod status, problematic workloads
- **Elasticsearch Cluster** — Health status, active nodes, unassigned shards
- **OpenClaw Gateway** — Process status, HTTP endpoint availability
- **Home Assistant** — Connectivity via local and Nabu Casa URLs
- **HashiCorp Vault** — Status (sealed/unsealed), version info
- **Git Repositories** — Uncommitted changes, repos behind remote
- **System Resources** — Disk usage, memory usage, load average with thresholds

## Installation

```bash
# Clone the repository
git clone https://github.com/wortmanb/dev-env-checker
cd dev-env-checker

# Make executable
chmod +x dev-env-check

# Install system-wide (optional)
sudo ln -s $(pwd)/dev-env-check /usr/local/bin/dev-env-check
# OR install in user bin
ln -s $(pwd)/dev-env-check ~/bin/dev-env-check
```

## Usage

```bash
# Full environment check
./dev-env-check

# JSON output
./dev-env-check --json

# Show only problems
./dev-env-check --quiet
```

## Exit Codes

- `0` — All checks passed (green status)
- `1` — Some warnings detected (yellow status) 
- `2` — Critical errors found (red status)

Perfect for CI/CD pipelines or monitoring scripts.

## Sample Output

```
Dev Environment Check
Status: WARNING  
Time: 2026-02-15T12:00:00

✓ Kubernetes Cluster
  Ready nodes: 6
  Not ready nodes: 0
  All pods healthy

⚠ Elasticsearch Cluster
  Cluster status: yellow
  Active nodes: 12
  Active shards: 156
  Unassigned shards: 3

✓ OpenClaw Gateway
  Running processes: 1
  HTTP endpoint: http://friday:18789

✗ Home Assistant
  • Home Assistant not accessible

✓ HashiCorp Vault
  Status: Unsealed
  Version: 1.12.1

⚠ Git Repositories  
  Repositories found: 8
  Dirty repos: 2
    friday-ui
    homelab

✓ System Resources
  Disk usage: 45%
  Memory usage: 23.1%
  Load average (1m): 0.85
  CPU cores: 20
```

## Service Detection

The tool automatically detects services using multiple methods:

- **Kubernetes:** `kubectl` commands and cluster-info
- **Elasticsearch:** HTTP health checks on common ports (9200)
- **OpenClaw:** Process detection + HTTP endpoint testing
- **Home Assistant:** Multiple URL attempts (local + Nabu Casa)
- **Vault:** CLI status commands with proper SSL handling
- **Git:** Scans `~/git/` directory for repositories
- **System:** `/proc/` filesystem and standard Unix tools

## Configuration

No configuration required! The tool uses sensible defaults and automatically discovers services.

## Dependencies

- **Python 3.8+** (stdlib only, zero external dependencies)
- **System tools:** `kubectl`, `git`, `vault` (when available)
- **Network access** to service endpoints

Gracefully handles missing tools — unavailable services are marked as errors but don't crash the tool.

## Integration Examples

### Morning Routine

```bash
# Check environment health first thing
dev-env-check || echo "⚠️ Environment issues detected"
```

### CI/CD Pipeline

```bash
# Validate environment before deployment
if ! dev-env-check --quiet; then
  echo "Environment validation failed"
  exit 1
fi
```

### Monitoring Script

```bash
# Alert on problems (cron job)
dev-env-check --json | jq '.overall_status' | grep -v "ok" && \
  dev-env-check --quiet | mail -s "Dev Env Issues" admin@example.com
```

### Ansible Playbook

```yaml
- name: Check development environment
  shell: dev-env-check --json
  register: env_check
  
- name: Parse environment status
  set_fact:
    env_status: "{{ (env_check.stdout | from_json).overall_status }}"
    
- name: Fail if environment unhealthy
  fail:
    msg: "Environment check failed: {{ env_status }}"
  when: env_status != "ok"
```

## Error Handling

- **Timeouts:** All network/command calls have reasonable timeouts
- **Graceful degradation:** Missing tools don't crash the entire check
- **Clear error messages:** Specific failure reasons for each service
- **Status aggregation:** Overall status reflects the worst individual check

## Tech Stack

- **Language:** Python 3.8+ (stdlib only)
- **Size:** ~500 lines, single file
- **Dependencies:** Zero external packages
- **Performance:** Parallel checks, sub-second execution
- **Portability:** Works on any Unix-like system

## Roadmap

- [ ] Configuration file support (custom thresholds, service URLs)
- [ ] Plugin system for custom checks
- [ ] Historical status tracking
- [ ] Integration with monitoring systems (Prometheus, etc.)
- [ ] Docker container health checks
- [ ] Database connectivity validation

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add your check function to the `DevEnvChecker` class
4. Update the `run_all_checks()` method
5. Test with different failure scenarios
6. Submit a pull request

## License

MIT License - see LICENSE file for details.