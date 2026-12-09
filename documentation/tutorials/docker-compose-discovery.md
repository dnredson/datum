# Local Mist and Fog discovery with Docker Compose

This tutorial runs two SmartSentinel resource discovery instances on a single Linux host using Docker Compose, without modifying DATUM source code. It is intended for development and functional integration tests, not for measuring independent physical nodes.

!!! warning "Validation status"
    This procedure is derived from the current collector and registry implementation. It has not yet been executed as a complete Docker integration test. Verify the acceptance checks below before using the resulting resources.

## Why containers can share a hardware fingerprint

SmartSentinel distinguishes hardware identity, OS installation identity, process instance identity and logical node identity. Containers on one host may expose the same DMI UUID and serial numbers. Consequently, changing a container hostname, MAC address, CPU limit or memory limit does not create a different hardware fingerprint.

The Resource Registry selects the strongest available identity:

| Available evidence | Resource ID | Identity scope | Planning eligible |
| --- | --- | --- | --- |
| Hardware fingerprint | `resource:hw:<digest>` | `canonical_hardware` | Yes |
| OS installation ID only | `resource:os:<digest>` | `provisional_os` | Yes |
| Process instance ID only | `resource:instance:<id>` | `ephemeral_instance` | No |

For this testbed, we deliberately hide the hardware anchors visible to the collector and provide a stable, different Linux machine ID to each container. The registry can then distinguish two provisional resources without fabricating hardware fingerprints.

See [Resource Registry](../reference/resource-registry.md) and [Node / Hardware History](../reference/node-incarnation-history.md).

## 1. Prerequisites

- A local Linux x86-64 Docker Engine host with Docker Compose v2.
- A checkout of DATUM, with the commands below run from the repository root.
- Bash and `jq` on the host.
- An existing DMI directory at `/sys/devices/virtual/dmi/id` (normally reached through `/sys/class/dmi/id`).
- For optional registry registration, a running dserver and a dedicated test project with appropriate access.

Verify the DMI layout on the Docker daemon host:

```bash
uname -m
docker compose version
readlink -f /sys/class/dmi/id
test -d /sys/devices/virtual/dmi/id
```

Do not blindly apply this mount to ARM, Docker Desktop, remote daemons or systems without this DMI layout. If the path is absent or the mount is rejected, consult the troubleshooting section. Do not use privileged containers or change the host's hardware identifiers to bypass this limitation.

## 2. Build the SmartSentinel image

Create `DATUM/Dockerfile.discovery`:

```dockerfile
FROM rust:1-bookworm AS builder
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --locked --release \\
    --bin smartsentinel-resource-discovery \\
    --bin smartsentinel-operational-reconcile

FROM debian:bookworm-slim
WORKDIR /app
RUN apt-get update && \\
    apt-get install -y --no-install-recommends ca-certificates iproute2 && \\
    rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/smartsentinel-resource-discovery /usr/local/bin/
COPY --from=builder /app/target/release/smartsentinel-operational-reconcile /usr/local/bin/
CMD ["smartsentinel-resource-discovery", "--help"]
```

Build from the repository root:

```bash
docker build -f DATUM/Dockerfile.discovery -t datum-smartsentinel:latest DATUM
```

If the image already contains both binaries, reuse it. The example includes `iproute2` for interface address observations. Record the DATUM commit and image ID for reproducibility; the Rust base tag is floating.

## 3. Generate persistent per-container identities

From the repository root:

```bash
mkdir -p identities/empty-dmi
mkdir -p DATUM/output/mist DATUM/output/fog

for node in mist-01 fog-01; do
    if [ ! -s "identities/$node.machine-id" ]; then
        tr -d '-' < /proc/sys/kernel/random/uuid \\
            > "identities/$node.machine-id"
    fi
done

chmod 444 identities/*.machine-id
```

Keep these files across container recreation. Do not copy the host's `/etc/machine-id`, regenerate IDs on every launch or commit generated identities/output to version control. Confirm that the two files contain different 32-character hexadecimal IDs:

```bash
grep -Eq '^[0-9a-f]{32}$' identities/mist-01.machine-id &&
grep -Eq '^[0-9a-f]{32}$' identities/fog-01.machine-id &&
! cmp -s identities/mist-01.machine-id identities/fog-01.machine-id
```

## 4. Configure Docker Compose

Create `compose.discovery.yaml` at the repository root. This example reuses the repository's existing `DATUM/config.mist.linux` and `DATUM/config.fog.linux` files. These are configuration examples, not authorization to execute any mapped services.

```yaml
services:
  mist-01:
    image: datum-smartsentinel:latest
    hostname: mist-01
    privileged: false
    cpus: 1
    mem_limit: 128m
    command:
      - smartsentinel-resource-discovery
      - --config
      - /app/config.toml
      - --hostname
      - mist-01
      - --out
      - /output/resource-discovery.json
    volumes:
      - ./DATUM/config.mist.linux:/app/config.toml:ro
      - ./DATUM/output/mist:/output
      - ./identities/mist-01.machine-id:/etc/machine-id:ro
      - ./identities/empty-dmi:/sys/devices/virtual/dmi/id:ro

  fog-01:
    image: datum-smartsentinel:latest
    hostname: fog-01
    privileged: false
    cpus: 2
    mem_limit: 1g
    command:
      - smartsentinel-resource-discovery
      - --config
      - /app/config.toml
      - --hostname
      - fog-01
      - --out
      - /output/resource-discovery.json
    volumes:
      - ./DATUM/config.fog.linux:/app/config.toml:ro
      - ./DATUM/output/fog:/output
      - ./identities/fog-01.machine-id:/etc/machine-id:ro
      - ./identities/empty-dmi:/sys/devices/virtual/dmi/id:ro
```

The first identity mount replaces the container's view of `/etc/machine-id`. The second masks the DMI directory with an empty read-only directory. Neither changes the host files. This is a targeted collector isolation technique, not a general security boundary.

Keep host PID namespace, unrestricted host sysfs mounts and Docker daemon socket access out of this discovery example. The discovery binary is observation-only. If reusing configurations with additional collectors, review their targets and disable unrelated probes where appropriate.

## 5. Check the identity isolation

```bash
docker compose -f compose.discovery.yaml config

for node in mist-01 fog-01; do
    echo "===== $node ====="
    docker compose -f compose.discovery.yaml run --rm --no-deps \\
        --entrypoint sh "$node" -ec '
        hostname
        test -s /etc/machine-id
        for path in /sys/class/dmi/id/product_uuid \\
                    /sys/class/dmi/id/board_serial \\
                    /sys/class/dmi/id/product_serial \\
                    /sys/firmware/devicetree/base/serial-number; do
            if test -r "$path" && test -n "$(cat "$path" 2>/dev/null)"; then
                echo "Unexpected hardware anchor: $path" >&2
                exit 1
            fi
        done
        if grep -qi "^[[:space:]]*serial[[:space:]]*:" /proc/cpuinfo; then
            echo "Unexpected CPU serial field" >&2
            exit 1
        fi
        echo "No visible hardware anchors in the checked paths"
    ' || break
done
```

The preflight intentionally does not print raw machine IDs or serial numbers. It is conservative: the actual discovery JSON is the authoritative check for whether DATUM accepted any hardware anchor. Proceed only when both containers pass.

## 6. Run and validate discovery

Resource discovery is a one-shot command, not a long-lived service. Remove stale outputs first (these files are generated test artifacts), then run the services:

```bash
rm -f DATUM/output/{mist,fog}/resource-discovery.json
docker compose -f compose.discovery.yaml run --rm --no-deps mist-01 &&
docker compose -f compose.discovery.yaml run --rm --no-deps fog-01
```

Inspect both reports:

```bash
jq '{instance_id, identity, resources, safe_to_auto_execute, side_effects_performed}' \\
    DATUM/output/{mist,fog}/resource-discovery.json
```

Expected identity evidence:

```json
{
  "hardware_identity_basis": [],
  "hardware_identity_confidence": "unknown",
  "os_installation_id": "osinst:<distinct SHA-256 digest>"
}
```

The optional `hardware_fingerprint_id` must be absent or null. The OS installation IDs must be distinct. The resource discovery envelope does not assign a role, even though the configurations and hostnames refer to Mist and Fog.

Automate these acceptance checks:

```bash
jq -e -s '
  length == 2 and
  all(.[]; .identity.hardware_fingerprint_id == null and
    .identity.hardware_identity_basis == [] and
    .identity.hardware_identity_confidence == "unknown" and
    (.identity.os_installation_id | strings | test("^osinst:[0-9a-f]{64}$")) and
    .identity.role_binding_id == null and
    .safe_to_auto_execute == false and .side_effects_performed == false) and
  .[0].identity.os_installation_id != .[1].identity.os_installation_id
' DATUM/output/{mist,fog}/resource-discovery.json
```

Repeat discovery after recreating the containers. The OS IDs should remain unchanged while process instance IDs should change. Compare saved reports before and after the rerun.

## 7. Optional: register with dserver

The binary writes a local JSON report; it does not register the resource automatically. Use a dedicated test project and your deployment's required authentication, if any. The Resource Registry accepts the report at `POST /api/v1/resources/discovery`, scoped by `X-Datum-Project`.

For a local test dserver, adapt these values to your environment:

```bash
DSERVER=http://localhost:8080
PROJECT=your-isolated-test-project

for node in mist fog; do
    curl --fail-with-body -sS \\
        -H "X-Datum-Project: $PROJECT" \\
        -H 'Content-Type: application/json' \\
        --data-binary "@DATUM/output/$node/resource-discovery.json" \\
        "$DSERVER/api/v1/resources/discovery" || break
done

curl --fail-with-body -sS -H "X-Datum-Project: $PROJECT" \\
    "$DSERVER/api/v1/resources" | jq .
```

Expect two distinct `resource:os:<digest>` records with `identity_scope = provisional_os` and `planning_eligible = true`. Newly registered resources are unbound. Assign Mist and Fog roles separately through the governed binding operation described in the [Resource Registry](../reference/resource-registry.md). Do not reuse a project containing stale bindings from prior experiments without accounting for them.

## 8. Verify resource limits independently

| Container | Docker CPU quota | Docker memory limit |
| --- | --- | --- |
| mist-01 | 1 CPU equivalent | 128 MiB |
| fog-01 | 2 CPU equivalents | 1 GiB |

CPU quotas are not dedicated cores. Docker enforces the limits, but discovery may report different capacity. The current Linux host telemetry uses `std::thread::available_parallelism()` for logical CPU count and `/proc/meminfo` for memory; the latter normally exposes host memory rather than the container cgroup limit. CPU usage, swap, uptime and filesystem capacity can also reflect shared host state.

On a cgroup v2 host, compare the effective limits:

```bash
for node in mist-01 fog-01; do
    echo "===== $node ====="
    docker compose -f compose.discovery.yaml run --rm --no-deps \\
        --entrypoint sh "$node" -c '
        for f in cpu.max memory.max; do
            if test -r "/sys/fs/cgroup/$f"; then
                printf "%s: " "$f"
                cat "/sys/fs/cgroup/$f"
            fi
        done
    '
done

jq '{hostname: .identity.hostname, cpu: .resources.cpu.logical_cores,
     memory_bytes: .resources.memory.total_bytes}' \\
    DATUM/output/{mist,fog}/resource-discovery.json
```

Expected memory limits are 134217728 and 1073741824 bytes. For cgroup v1, inspect the equivalent controller files or Docker inspect. A successful identity check does not prove cgroup-aware capacity reporting. Do not use these provisional resources for capacity-sensitive placement conclusions unless the reported capacities have been independently validated.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Executable not found | Check spelling: `smartsentinel-resource-discovery` (not `reasource`), image tag and build output. |
| Bind mount fails | Check that the DMI target exists on the Docker daemon host and that its runtime permits the mount. Do not use privileged mode to force it. If DMI is already absent, omit that mount and repeat all identity checks. |
| Hardware fingerprint still present | Check the reported hardware identity basis and all collector paths, including device tree and CPU serial. On unsupported platforms, use separate VMs with distinct virtual hardware IDs or a dedicated simulation design. |
| OS installation ID absent or equal | Verify the machine-ID files exist, have valid distinct values, and are mounted at the correct path. |
| Container exits after writing JSON | Expected for the one-shot discovery binary; use `docker compose run --rm` instead of `exec` on a stopped container. |
| Capacity reports host RAM | Known limitation of the current Linux memory collector; keep identity and capacity validation separate. |

## Scope and next steps

This tutorial supports local discovery and resource registry integration testing, including provisional identity continuity and the subsequent governed binding workflow. It does not establish independent hardware, validated physical heterogeneity or full operational reconciliation. The image includes the operational reconcile binary for later experiments, but executing workloads requires separate runtime configuration, local permissions and control-plane authorization. Do not expose the host Docker socket simply to make reconciliation succeed.

For performance, placement and migration experiments, use independently verified resource limits, account for shared-host contention, and prefer separate VMs or physical hosts when independent hardware identity or failure domains are required.

Implementation references: [Linux discovery collector](https://github.com/dnredson/datum/blob/main/DATUM/src/agent/discovery_collectors.rs), [resource discovery CLI](https://github.com/dnredson/datum/blob/main/DATUM/src/bin/smartsentinel-resource-discovery.rs), and [Linux host telemetry](https://github.com/dnredson/datum/blob/main/DATUM/src/core/plugins/host_telemetry_linux.rs).
