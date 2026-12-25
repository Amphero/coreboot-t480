# TODO

- `make` is nowhere in the host requirements, but GUIDE.md and the Makefile
  both assume it. Document it or drop the targets.
- SdhciNonPciDxe rides along in the payload since uefipayload_2608 and does
  nothing on a T480. Patch it out, or decide it stays.
- fetch.sh retries only the edk2 step. A failure in the coreboot or lbmk step
  still throws the whole tree away and re-downloads it.
- Dockerfile.offline copies patches/ before the crossgcc step, so every patch
  edit throws the toolchain layer away and rebuilds it for a quarter of an
  hour. Nothing in crossgcc depends on the patches; move the copy below it.
- The Fn-F9 gear key is dead since 26.12 took over the hotkey table: upstream
  maps it to RHK(0x09), the dropped 0032 used REK(0x110E). Restore the mapping
  or report it upstream.
- coreboot's capsule_keys target is listed above the line that runs clean,
  which deletes the include the DSC then wants. Patched here as 0048, never
  reported.
