# CTF Project Summary — QUANTUM GHOST V4 (Chrono Synapse)

**Author:** Prashant Tiwari — B.Tech–M.Tech Cyber Security student, UPSIFS Lucknow
**Type:** CTF challenge analysis (forensics / steganography / cryptography)
**Flag:** not published here — method and evidence only

## What the challenge involved

A bundle of twelve gallery JPEGs, three calibration JPEGs, clock beacons, a
replacement journal, quorum attestations, revocation scans, channel-error logs
and key blobs. Host artifacts (EXIF fields, JPEG comments, trailers, filenames,
preview image) contained decoy flags and could not be trusted; the real payload
was hidden in the images' quantized DCT coefficients.

## Approach

1. **Lossless coefficient recovery** — extracted quantized DCT coefficients
   directly from baseline and progressive JPEG entropy streams (pixel decoding
   would have destroyed the payload), cross-checked with two independent
   methods: `jpegio`/libjpeg arrays and a custom JPEG Huffman decoder.
2. **Orientation normalization** — used IMU gravity vectors and readout-flip
   evidence to rotate/flip every image into canonical sensor coordinates,
   including sign corrections `(-1)^u` / `(-1)^v` in the coefficient domain.
3. **Calibration profile recovery** — identified each profile's component,
   frequency band and parity convention from pilot beacons, then recovered the
   remaining parameters by requiring a Reed–Solomon-valid payload with matching
   PRBS and CRC32. Payload bits used coverless Hamming(7,3) syndrome encoding.
4. **Channel-error correction** — corrected ADC parity phase flips on odd
   diagonals for three sensors, and converted corrupted line-buffer row ranges
   into Reed–Solomon erasure positions for four others. Records were accepted
   only after CRC32 and frame-binding hash checks — 38 valid records recovered.
5. **Forensic reconciliation** — fitted piecewise-linear clock models per node
   (tick continuity across RTC resets), verified Merkle quorum attestations,
   applied only committed, in-window replacements, and used revocation scans to
   reject a shadow/rollback history. The 12 active records were ordered by
   calibrated UTC with causal constraints where capture intervals overlapped.

## Result

The active history's fragments assembled into the correct 64-character flag,
with every decoy flag in EXIF/comments/trailers identified and rejected, and
each step documented in a reproducible step-by-step writeup.

## Skills demonstrated

- Digital forensics and evidence validation (hashes, CRC, provenance checks)
- JPEG internals: DCT coefficients, Huffman entropy decoding, quantization tables
- Error-correcting codes: Hamming(7,3) syndrome decoding, Reed–Solomon
  errors-and-erasures decoding
- Applied cryptography: SHA-256 key derivation, substitution/transposition ciphers
- Python scripting for analysis and verification
- Technical writing: full step-by-step writeup of method and evidence
