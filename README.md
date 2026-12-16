# darling-iostoragefamily

## Upstream URL

https://github.com/apple-oss-distributions/IOStorageFamily/tree/IOStorageFamily-337.100.1

The tree is Apple's `IOStorageFamily` at Apple's newest release, `IOStorageFamily-337.100.1`
(2026-04-13).  It is `src/external/IOStorageFamily` in `darlinghq/darling`; the superproject
does not build the kext, the submodule is vendored source.

`IOStorageFamily-260.100.1` was the revision this tree used to carry;
`IOStorageFamily-260.100.1` -> `IOStorageFamily-337.100.1` is Apple's whole delta (56 files,
+4 669/-224): the DriverKit block-storage device (`BlockStorageDeviceDriverKit/`,
`IOUserBlockStorageDevice_kext.{cpp,h}`, `IORequest.{cpp,h}`, `IORequestsPool.{cpp,h}`,
`iigFramework.sh`), `IOMedia.cpp`, `IOBlockStorageDriver.{cpp,h}`,
`IOBlockStoragePerfControlExports.h`, the partition schemes (`IOApplePartitionScheme.cpp`,
`IOFDiskPartitionScheme.cpp`, `IOGUIDPartitionScheme.cpp`), `IOStorage.h`,
`IOStorageControllerCharacteristics.h`, `IOStorageCardCharacteristics.h`, and Apple's LLDB
macros (`Scripts/LLDBMacros/`).

This README is Darling's own; everything else is Apple's, unmodified.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
