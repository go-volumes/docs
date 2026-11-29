---
title: "interface — the Device contract"
weight: 40
---

# interface — the `Device` contract {#interface-the-device-contract}

`github.com/go-volumes/interface` (Go package `volume`) is the shared
**block-device contract** for the family. Zero dependencies — `io` only,
`CGO_ENABLED=0`.

It decouples **where** the bytes live (a pooled file volume, an S3-backed chunk
store, an NBD export, a qcow2/raw image) from the **format** layered on top
(ext4, xfs, squashfs, an OCI image).

## `Device` {#device}

```go
type Device interface {
    io.ReaderAt           // ReadAt(p []byte, off int64) (int, error)
    io.WriterAt           // WriteAt(p []byte, off int64) (int, error)
    Size() (int64, error)
    Sync() error          // durably commit buffered writes
    io.Closer
}
```

`Device` is deliberately the **intersection of what a real backing already
offers**: [`pool`]({{< relref "pool.md" >}})'s `*Volume` satisfies it **verbatim**.

`ReadOnly` is the read-only subset (a read-only file, a squashfs/iso9660 blob, a
read-only NBD export, an OCI image). Any `Device` also satisfies it.

## `Borrowed` — a device on loan {#borrowed}

Since v0.2.0. A library that serves a volume **another component owns** (an
unlocked encrypted container whose plaintext must stay in its process, a pooled
volume) takes a `Borrowed`: it can read, write and sync the device, and
**cannot close it**.

```go
type Borrowed interface {
    io.ReaderAt
    io.WriterAt
    Size() (int64, error)
    Sync() error // may be expensive
}

func Lend(d Borrowed) Borrowed // same bytes, no Close
func File(f *os.File) Borrowed // lend an open file; the caller closes it
```

Every `Device` already has this method set. `Lend` and `File` return types
whose method set has no `Close`, so a type assertion to `io.Closer` fails.

**Ownership contract**

- The borrower never closes, wipes or releases the device. The lender stays the
  authority over the stop order: unmount, server stop, filesystem close, then
  commit and release.
- The lender keeps the device usable until every borrower has stopped. After the
  lender releases it, calls return an error; they do not panic.
- `Sync` may be expensive (journal write plus fsyncs, a network round trip).
  Call it when a client asked for durability, not after every write. `nil`
  means every write that returned before the call is durable.
- `Size` reports the current size; an error is not a size of zero. Read it once
  and pass it on (for example to a filesystem's `OpenReader(r, size)`) unless
  the device resizes.

**Concurrency** follows [`io.ReaderAt`](https://pkg.go.dev/io#ReaderAt) and
[`io.WriterAt`](https://pkg.go.dev/io#WriterAt): parallel `ReadAt`, and parallel
`WriteAt` on non-overlapping ranges. Overlapping accesses are ordered by the
borrower. `ReadAt` and `WriteAt` do not retain `p`.

## Optional capabilities {#optional-capabilities}

A consumer type-asserts for these and degrades gracefully when a device does not
implement one:

| Interface | Capability |
|---|---|
| `Truncater` | resize in place — `Truncate(size int64)` |
| `Named` | stable identifier — `Name()` |
| `ReadOnlyReporter` | reports whether it rejects writes — `ReadOnly()` |
| `Discarder` | TRIM/unmap a byte range so a thin/sparse backing reclaims space |

A [go-filesystems](https://github.com/go-filesystems) driver writes its on-disk
image through a `Device`, never caring which backing — [`pool`]({{< relref "pool.md" >}}),
[`s3`]({{< relref "s3.md" >}}), [`oci`]({{< relref "oci.md" >}}), or a raw file — is underneath.
