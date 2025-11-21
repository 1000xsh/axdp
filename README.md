# AXDP

> [!CAUTION]
> work in progress

### Build eBPF

```sh
chmod +x ./xdp-bpf/build_ebpf.sh

./xdp-bpf/build_ebpf.sh
```

### Run

```sh
sudo env "PATH=$PATH" cargo run --example relay -- --interface IFACE --cpu 2 --zero-copy --queue 0
```

#### References

- [the perf goat of solana - alessandrod](https://github.com/alessandrod/solana/tree/xdp-examples/xdp/src)

#### NIC

tested on **mellanox MT27710**
