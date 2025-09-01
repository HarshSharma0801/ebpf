# eBPF Port Blocker

A high-performance network packet filtering application using eBPF (Extended Berkeley Packet Filter) and XDP (eXpress Data Path) to block TCP traffic on specific ports at the kernel level.

## Overview

This project demonstrates how to use eBPF to implement network packet filtering directly in the Linux kernel. The application attaches an XDP program to a network interface that can drop TCP packets destined for a configurable port, providing extremely fast packet processing with minimal CPU overhead.

## Features

- **Kernel-level packet filtering**: Processes packets at the XDP hook for maximum performance
- **Configurable port blocking**: Block any TCP port via command-line flags
- **Interface selection**: Attach to any network interface
- **CO-RE (Compile Once, Run Everywhere)**: Uses BTF for kernel compatibility
- **Graceful shutdown**: Clean detachment on SIGINT/SIGTERM

## Architecture

```
User Space:     Go Application (main.go)
                      |
                   eBPF Map
                      |
Kernel Space:   XDP Program (drop_kern.c)
                      |
Network Stack:  eth0/lo interface
```

## Project Structure

```
ebpf/
├── drop_kern.c     # eBPF kernel program (XDP)
├── main.go         # Go userspace application
├── lima.yaml       # Lima VM configuration
├── steps.txt       # Detailed setup instructions
└── README.md       # This file
```

## Prerequisites

### System Requirements
- Linux kernel 4.18+ with BTF support
- Root privileges (for XDP attachment)
- Network interface for testing

### Development Tools
- `clang` and `llvm` (for eBPF compilation)
- `libbpf-dev` (eBPF library)
- `bpftool` (eBPF utilities)
- `golang-go` (Go compiler)
- `iproute2` (network utilities)

## Quick Start

### 1. Environment Setup

If using Lima VM (recommended for development):

```bash
# Create Lima VM
limactl start lima.yaml

# SSH into VM
limactl shell default
```

### 2. Install Dependencies

```bash
sudo apt update
sudo apt install -y clang llvm libbpf-dev gcc make iproute2 curl python3 bpftool golang-go
```

### 3. Verify BTF Support

```bash
# Check if your kernel has BTF (BPF Type Format) support
ls /sys/kernel/btf/vmlinux
```

If this file exists, your kernel supports CO-RE (Compile Once, Run Everywhere).

### 4. Setup Workspace

```bash
# Create workspace directory
cd / && mkdir workspace
cd workspace
```

### 5. Generate Kernel Headers

```bash
# Generate vmlinux.h for CO-RE compatibility
sudo bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h
```

### 6. Compile eBPF Program

```bash
# Copy the eBPF C code to drop_kern.c
# Then compile it
clang -O2 -g -target bpf -I. -c drop_kern.c -o drop_kern.o

# Verify compilation
ls drop_kern.o
```

### 7. Setup Go Application

```bash
# Initialize Go module
go mod init drop_kern_user

# Copy main.go content
# Install dependencies
go mod tidy

# Generate Go bindings for eBPF program
export GOPACKAGE=main
go run github.com/cilium/ebpf/cmd/bpf2go dropper drop_kern.c -- -I.

# Organize files
mkdir ebpf
mv drop_kern.c ebpf/

# Build the application
go build -o dropper .
```

## Usage

### Basic Usage

```bash
# Block port 8080 on loopback interface
sudo ./dropper --port 8080 --iface lo
```

### Command Line Options

- `--port`: TCP port to block (default: 8080)
- `--iface`: Network interface to attach XDP program (default: eth0)

### Testing the Filter

1. **Start a test server** (in another terminal):
```bash
sudo python3 -m http.server 8080
```

2. **Test connectivity before filtering**:
```bash
curl http://127.0.0.1:8080
# Should return HTTP response
```

3. **Start the eBPF filter**:
```bash
sudo ./dropper --port 8080 --iface lo
```

4. **Test connectivity after filtering**:
```bash
curl http://127.0.0.1:8080
# Should timeout or fail to connect
```

5. **Stop the filter** (Ctrl+C) and test again:
```bash
curl http://127.0.0.1:8080
# Should work again
```

## Technical Details

### eBPF Program (drop_kern.c)

The kernel-space program:
- Attaches to the XDP hook for early packet processing
- Parses Ethernet, IP, and TCP headers
- Looks up blocked port from a BPF map
- Returns `XDP_DROP` for matching packets, `XDP_PASS` for others
- Uses CO-RE for kernel compatibility

### Go Application (main.go)

The userspace program:
- Loads the compiled eBPF object
- Configures the blocked port in the BPF map
- Attaches the XDP program to the specified interface
- Handles graceful shutdown and cleanup

### BPF Map

- **Type**: `BPF_MAP_TYPE_ARRAY`
- **Purpose**: Store the port number to block
- **Key**: `uint32` (index 0)
- **Value**: `uint16` (port number)

## Development Environment

### Lima VM Configuration

The included `lima.yaml` provides:
- Ubuntu 24.10 base image
- Proper kernel BTF support
- Development tools pre-configured
- Shared filesystem with host

### Building from Source

```bash
# Clean build
rm -f drop_kern.o dropper
rm -f dropper_*.go

# Rebuild eBPF program
clang -O2 -g -target bpf -I. -c drop_kern.c -o drop_kern.o

# Regenerate Go bindings
go run github.com/cilium/ebpf/cmd/bpf2go dropper drop_kern.c -- -I.

# Rebuild Go application
go build -o dropper .
```

## Troubleshooting

### Common Issues

1. **Permission denied**: Ensure you're running with `sudo`
2. **Interface not found**: Check interface name with `ip link show`
3. **BTF not supported**: Verify kernel version and BTF support
4. **Compilation errors**: Ensure all dependencies are installed

### Debug Commands

```bash
# List network interfaces
ip link show

# Check if XDP program is attached
ip link show <interface>

# View BPF programs
sudo bpftool prog list

# View BPF maps
sudo bpftool map list
```

## Performance

XDP provides exceptional performance by:
- Processing packets before the network stack
- Avoiding memory allocations
- Running in kernel space
- Supporting hardware offload (on compatible NICs)

Typical performance: **10+ million packets per second** on modern hardware.

## Security Considerations

- Requires root privileges for XDP attachment
- Filters packets at kernel level (very effective)
- No userspace bypass possible
- Minimal attack surface

## Contributing

1. Fork the repository
2. Create a feature branch
3. Test thoroughly in Lima VM
4. Submit a pull request

## License

GPL (required for eBPF programs)

## References

- [eBPF Documentation](https://ebpf.io/)
- [XDP Tutorial](https://github.com/xdp-project/xdp-tutorial)
- [Cilium eBPF Library](https://github.com/cilium/ebpf)
- [BPF CO-RE Reference](https://nakryiko.com/posts/bpf-portability-and-co-re/)