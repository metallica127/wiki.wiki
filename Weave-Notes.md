#### Launching weave with specific range
To add specific range to weave we need add flag `--ipalloc-range` and specify our range x.x.x.x/y:

```bash
user@host1:~$ sudo weave launch --ipalloc-range 15.32.0.0/24
```

On the second host we also need to specify `--ipalloc-range` flag with the same range:

```bash
user@host2:~$ sudo weave launch 172.13.0.1 --ipalloc-range 15.32.0.0/24
```
  - Note: Assuming that *172.13.0.1* is host1 ip.
  - Important: Without the same `--ipalloc-range` flag **host2** won't connect to **host1** 