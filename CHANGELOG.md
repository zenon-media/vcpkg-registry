# Changelog

## 2026-12-10 - bump made by Claude

### ImageMagick: 7.1.2-35 -> 7.1.2-37

- Removed `0001-fix-zstd-pkgconfig-prefix.patch` from the port: upstream 7.1.2-37 no longer needs it.
- Validated as a ZMediaService overlay port (Windows x64 clang-cl, shared CRT) before moving it into this registry.

#### Security findings

Upstream publishes 40 security advisories fixed in 7.1.2-36 and 7.1.2-37.  
No CVE identifier was assigned yet when this bump was prepared: they are listed by GitHub advisory (GHSA) identifier, with their
CWE identifiers when upstream specifies them.

| Severity | Upstream fixes |
| :------- | -------------: |
| Critical | 0              |
| High     | 8              |
| Medium   | 24             |
| Low      | 8              |
| Total    | 40             |

##### Fixed upstream

| Severity | Upstream advisory                                                                                         | CWE               | First fixed in | Description                                                                               |
| :------- | :-------------------------------------------------------------------------------------------------------- | :---------------- | :------------- | :---------------------------------------------------------------------------------------- |
| High     | [GHSA-5545-xpgp-wj32](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5545-xpgp-wj32) | -                 | 7.1.2-36       | Use After Free in ASHLAR encoder due to multi threading.                                  |
| High     | [GHSA-7pvc-jpr7-9wxq](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7pvc-jpr7-9wxq) | CWE-681, CWE-787  | 7.1.2-36       | Heap Buffer Over-Write in EXR decoder.                                                    |
| High     | [GHSA-8c8r-vjh3-j578](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8c8r-vjh3-j578) | CWE-122, CWE-787  | 7.1.2-36       | Heap Buffer Over-Write in MAC decoder.                                                    |
| High     | [GHSA-f3r8-89f9-mx43](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f3r8-89f9-mx43) | CWE-362, CWE-416  | 7.1.2-36       | Use After Free in DOT decoder in multithreaded environment.                               |
| High     | [GHSA-mqmh-65w8-fgjp](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mqmh-65w8-fgjp) | CWE-787           | 7.1.2-36       | Heap Buffer Over-Write in Postscript decoders.                                            |
| High     | [GHSA-rqg8-7wq4-54hj](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rqg8-7wq4-54hj) | CWE-681, CWE-787  | 7.1.2-36       | Heap Buffer Over-Write in ICON encoder.                                                   |
| High     | [GHSA-5gg9-p566-q4cg](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5gg9-p566-q4cg) | CWE-835           | 7.1.2-37       | Infinite Loop in MPC and MIFF decoders.                                                   |
| High     | [GHSA-8gq7-vwh9-5pj8](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8gq7-vwh9-5pj8) | CWE-835           | 7.1.2-37       | Infinite loop in MVG decoder.                                                             |
| Medium   | [GHSA-4cmr-g39q-mh38](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4cmr-g39q-mh38) | CWE-125, CWE-190  | 7.1.2-36       | Heap Buffer Over-Read in specific stream operation.                                       |
| Medium   | [GHSA-4jg2-g974-7w79](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4jg2-g974-7w79) | CWE-125           | 7.1.2-36       | Heap Buffer Over-Read when decoding a PICT image and encoding it with the DPX encoder.    |
| Medium   | [GHSA-6rm4-qg7h-vvc4](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6rm4-qg7h-vvc4) | CWE-125           | 7.1.2-36       | Heap Buffer Over-Read and Null Pointer Dereference in draw operation.                     |
| Medium   | [GHSA-8gpx-685q-62m9](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8gpx-685q-62m9) | CWE-476           | 7.1.2-36       | Uninitialized Pointer Dereference in MSL decoder.                                         |
| Medium   | [GHSA-8xm2-q8hq-m68q](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8xm2-q8hq-m68q) | CWE-131, CWE-787  | 7.1.2-36       | Heap Buffer Over-Write when providing a specific argument to the ShearRotateImage method. |
| Medium   | [GHSA-949m-6h6h-4gj2](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-949m-6h6h-4gj2) | CWE-908           | 7.1.2-36       | Information Disclosure in DJVU decoder.                                                   |
| Medium   | [GHSA-c8x7-2x5c-m4gv](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-c8x7-2x5c-m4gv) | CWE-400           | 7.1.2-36       | Denial of service in MSVG decoder.                                                        |
| Medium   | [GHSA-cf7p-m88c-h9jh](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cf7p-m88c-h9jh) | CWE-787           | 7.1.2-36       | Heap Buffer Over-Write when encoding 12 bit images.                                       |
| Medium   | [GHSA-cvrx-j29f-c5q9](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvrx-j29f-c5q9) | CWE-416           | 7.1.2-36       | Use After Free in splay tree when using it concurrently.                                  |
| Medium   | [GHSA-g3c3-wcx5-7qrw](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g3c3-wcx5-7qrw) | CWE-125           | 7.1.2-36       | Heap Buffer Over-Read in HEIC decoder.                                                    |
| Medium   | [GHSA-h5qr-j3rh-p38h](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h5qr-j3rh-p38h) | CWE-835           | 7.1.2-36       | Infinite Loop when providing invalid argument to the -rotational-blur option.             |
| Medium   | [GHSA-p5vf-jpj8-mmhm](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-p5vf-jpj8-mmhm) | CWE-908           | 7.1.2-36       | Information Disclosure in MIFF decoder.                                                   |
| Medium   | [GHSA-qw9c-mq27-w844](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qw9c-mq27-w844) | CWE-787           | 7.1.2-36       | Heap Buffer Over-Write when exporting pixel data.                                         |
| Medium   | [GHSA-rm4h-gcc3-55wx](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rm4h-gcc3-55wx) | -                 | 7.1.2-36       | Information Disclosure in PGX and FITS decoder.                                           |
| Medium   | [GHSA-vf87-6hhw-9hcj](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vf87-6hhw-9hcj) | CWE-400, CWE-407  | 7.1.2-36       | Denial of service in FITS decoder.                                                        |
| Medium   | [GHSA-w85x-jcrh-64rr](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-w85x-jcrh-64rr) | -                 | 7.1.2-36       | Use After Free in image registry when using it concurrently.                              |
| Medium   | [GHSA-wp55-fj9p-xx9q](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wp55-fj9p-xx9q) | CWE-125           | 7.1.2-36       | Heap Buffer Over-Read in WandView with specific thread settings.                          |
| Medium   | [GHSA-2f4j-mw5x-pwj5](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2f4j-mw5x-pwj5) | CWE-908           | 7.1.2-37       | Information Disclosure in PICT decoder.                                                   |
| Medium   | [GHSA-4245-c586-mpqr](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4245-c586-mpqr) | CWE-125           | 7.1.2-37       | Heap Buffer Over-Read in CIN and IPL encoders.                                            |
| Medium   | [GHSA-4952-2pjg-h8h8](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4952-2pjg-h8h8) | CWE-476           | 7.1.2-37       | Null Pointer Dereference in WandView.                                                     |
| Medium   | [GHSA-fhgm-cvxq-2mrx](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fhgm-cvxq-2mrx) | CWE-400           | 7.1.2-37       | Excessive CPU Consumption in MVG decoder.                                                 |
| Medium   | [GHSA-mgx5-6pwr-j4wc](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mgx5-6pwr-j4wc) | CWE-401           | 7.1.2-37       | Memory Leak in decoders that return an image upon failure.                                |
| Medium   | [GHSA-qcxq-qcc7-c3v2](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qcxq-qcc7-c3v2) | CWE-787           | 7.1.2-37       | Heap Buffer Over-Write in PDB encoder.                                                    |
| Medium   | [GHSA-vv46-hfqg-834x](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vv46-hfqg-834x) | CWE-400           | 7.1.2-37       | Policy Bypass when decoding MIFF and MPC files.                                           |
| Low      | [GHSA-58v3-cmwm-hj3w](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-58v3-cmwm-hj3w) | CWE-835           | 7.1.2-36       | Policy Bypass with -splice operation.                                                     |
| Low      | [GHSA-5c63-85hh-8vpj](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5c63-85hh-8vpj) | CWE-400           | 7.1.2-36       | Policy Bypass when doing a sub image search.                                              |
| Low      | [GHSA-6r6f-x5h8-fw8h](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6r6f-x5h8-fw8h) | CWE-22            | 7.1.2-36       | New security policy to prevent formatting placeholders has been added.                    |
| Low      | [GHSA-j4x4-q2rm-qxjf](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-j4x4-q2rm-qxjf) | CWE-787           | 7.1.2-36       | Heap Buffer Over-Write in the C++ readImages and montage api.                             |
| Low      | [GHSA-v56x-r6p7-8v88](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v56x-r6p7-8v88) | -                 | 7.1.2-36       | Use After Free in MPC decoder.                                                            |
| Low      | [GHSA-cpgh-gc9h-cj8q](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cpgh-gc9h-cj8q) | CWE-787           | 7.1.2-37       | Heap Buffer Over-Write of single Quantum in -fx operation.                                |
| Low      | [GHSA-qwpw-qfw4-242f](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qwpw-qfw4-242f) | CWE-400, CWE-1284 | 7.1.2-37       | Excessive CPU Consumption when attacker can supply the number of scenes in the filename.  |
| Low      | [GHSA-xvrf-w5wx-j4q8](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xvrf-w5wx-j4q8) | CWE-74, CWE-116   | 7.1.2-37       | Code Injection in MVG encoder.                                                            |

## 2026-11-11 - bump made by ChatGPT

### OTL: 4.0.502 -> 4.0.509

- Rebased the single private patch after upstream removed `shell_state` and flattened `otl_stream`.
- Preserved ZMediaService's `get_shell()->adb` access by returning the stream itself and exposing only `adb`.

### ImageMagick: 7.1.2-27 -> 7.1.2-35

- Applied the Windows path-initialization workaround to `configure.ac`, so it survives Autotools regeneration.
- Fixed compiler-wrapper library lookup when Libtool forwards paths through `-Wl,...` or places them after library arguments.
- Translated forwarded `-l` options and removed GCC-only `-Xlinker` markers before invoking the MSVC linker.
- Exported the Windows `ssize_t=ptrdiff_t` build definition through pkg-config and generated CMake targets.

#### Security findings

Severity is Grype's assessment for ImageMagick 7.1.2-27 in the isolated comparison.

The table lists findings no longer detected at 7.1.2-35 that also have an upstream ImageMagick advisory with a patched version in the 7.1.2 series.

| Grype severity | Confirmed upstream fixes |
| :------------- | -----------------------: |
| Critical       | 0                        |
| High           | 20                       |
| Medium         | 51                       |
| Low            | 11                       |
| Total          | 82                       |

##### Fixed upstream

| Severity | CVE and upstream advisory                                                                             | First fixed in |
| :------- | :---------------------------------------------------------------------------------------------------- | :------------- |
| High     | [CVE-2026-106565](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-m9c7-gf3j-hx6h) | 7.1.2-32       |
| High     | [CVE-2026-106567](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g6p6-3ggg-3w7j) | 7.1.2-32       |
| High     | [CVE-2026-106573](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qr53-hc3p-fc62) | 7.1.2-31       |
| High     | [CVE-2026-106576](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v45j-x8p4-3mh4) | 7.1.2-31       |
| High     | [CVE-2026-106578](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6xf5-c3jx-rp39) | 7.1.2-31       |
| High     | [CVE-2026-106579](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vcjj-32hg-qpx5) | 7.1.2-31       |
| High     | [CVE-2026-106580](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-r868-pmwh-fv2c) | 7.1.2-31       |
| High     | [CVE-2026-107209](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f2r2-qw7g-3c8x) | 7.1.2-30       |
| High     | [CVE-2026-109258](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pv8x-gq6w-gp4r) | 7.1.2-32       |
| High     | [CVE-2026-109260](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-hvwf-wmm6-hvc3) | 7.1.2-32       |
| High     | [CVE-2026-109261](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-w68r-6fmr-cvg4) | 7.1.2-32       |
| High     | [CVE-2026-109262](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-w288-jj5x-hhvp) | 7.1.2-32       |
| High     | [CVE-2026-109263](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-69jx-j2x2-g5w4) | 7.1.2-32       |
| High     | [CVE-2026-109268](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-j39j-wmxg-j8mv) | 7.1.2-32       |
| High     | [CVE-2026-116149](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pwpf-8799-94cj) | 7.1.2-33       |
| High     | [CVE-2026-119123](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-g5j8-ff59-wp88) | 7.1.2-34       |
| High     | [CVE-2026-86420](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4mwf-mggw-29vp)  | 7.1.2-30       |
| High     | [CVE-2026-86421](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4jv7-q6xw-6f4x)  | 7.1.2-30       |
| High     | [CVE-2026-93589](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4gg2-hfgh-6f5c)  | 7.1.2-31       |
| High     | [CVE-2026-93590](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7hjx-392p-f8cm)  | 7.1.2-31       |
| Medium   | [CVE-2026-102635](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-rvv7-5mh8-vcfc) | 7.1.2-32       |
| Medium   | [CVE-2026-105081](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-79p5-w6jv-r997) | 7.1.2-33       |
| Medium   | [CVE-2026-105083](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jjp4-3fwf-393j) | 7.1.2-32       |
| Medium   | [CVE-2026-106564](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-54rx-5x9g-g465) | 7.1.2-32       |
| Medium   | [CVE-2026-106566](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-54hm-vrmh-75qj) | 7.1.2-32       |
| Medium   | [CVE-2026-106568](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9p7q-63hw-mcr4) | 7.1.2-32       |
| Medium   | [CVE-2026-106569](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-gwj6-pm7x-3r63) | 7.1.2-32       |
| Medium   | [CVE-2026-106570](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2vwg-3g4g-qprm) | 7.1.2-32       |
| Medium   | [CVE-2026-106571](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jvjm-9f73-fhpq) | 7.1.2-31       |
| Medium   | [CVE-2026-106572](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-wxw6-98rj-hjfr) | 7.1.2-30       |
| Medium   | [CVE-2026-106574](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4fq9-vrx7-gv92) | 7.1.2-31       |
| Medium   | [CVE-2026-106575](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-2w4h-697j-4vrm) | 7.1.2-31       |
| Medium   | [CVE-2026-106577](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5rg6-j44q-q892) | 7.1.2-31       |
| Medium   | [CVE-2026-107208](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-27m9-54jx-fgvq) | 7.1.2-30       |
| Medium   | [CVE-2026-107210](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3j4w-pvxj-fpjc) | 7.1.2-30       |
| Medium   | [CVE-2026-109259](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h499-883p-vph8) | 7.1.2-32       |
| Medium   | [CVE-2026-109264](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pmqj-84pr-qc7c) | 7.1.2-32       |
| Medium   | [CVE-2026-109265](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-jph3-37cg-79wg) | 7.1.2-32       |
| Medium   | [CVE-2026-109267](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-462x-739v-qvq2) | 7.1.2-32       |
| Medium   | [CVE-2026-109269](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-xxrx-rjp3-27rj) | 7.1.2-32       |
| Medium   | [CVE-2026-109270](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f32c-2v6j-wvh5) | 7.1.2-32       |
| Medium   | [CVE-2026-109272](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-58h4-rwr6-wj72) | 7.1.2-32       |
| Medium   | [CVE-2026-109273](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5j8x-vq8c-vrp9) | 7.1.2-32       |
| Medium   | [CVE-2026-109275](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-233r-2p53-wqf5) | 7.1.2-32       |
| Medium   | [CVE-2026-109276](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-f983-243h-9x4r) | 7.1.2-32       |
| Medium   | [CVE-2026-109277](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-vv56-wmgw-m36w) | 7.1.2-32       |
| Medium   | [CVE-2026-109278](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9f9w-84g3-vp2c) | 7.1.2-32       |
| Medium   | [CVE-2026-109281](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-cvgp-q487-j22w) | 7.1.2-32       |
| Medium   | [CVE-2026-109964](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-mqmp-r5jh-jx7w) | 7.1.2-33       |
| Medium   | [CVE-2026-116140](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-528x-2384-jmxp) | 7.1.2-33       |
| Medium   | [CVE-2026-116141](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-h3qx-937j-245g) | 7.1.2-33       |
| Medium   | [CVE-2026-116142](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5222-mhv9-26rg) | 7.1.2-33       |
| Medium   | [CVE-2026-116143](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-fp46-842c-2v83) | 7.1.2-33       |
| Medium   | [CVE-2026-116144](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x258-xjqf-6j3f) | 7.1.2-33       |
| Medium   | [CVE-2026-116146](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-j657-rmv3-4m94) | 7.1.2-33       |
| Medium   | [CVE-2026-116147](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v5f5-4v9x-p3f2) | 7.1.2-33       |
| Medium   | [CVE-2026-116148](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-qq8x-fq3x-43h4) | 7.1.2-33       |
| Medium   | [CVE-2026-116151](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v9q4-cm37-q2jm) | 7.1.2-33       |
| Medium   | [CVE-2026-116152](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-83w9-w85j-h9jc) | 7.1.2-33       |
| Medium   | [CVE-2026-116154](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8ghq-p369-g395) | 7.1.2-33       |
| Medium   | [CVE-2026-116155](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5jf2-9gcp-q234) | 7.1.2-33       |
| Medium   | [CVE-2026-116156](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7r5g-p7ff-jgcp) | 7.1.2-33       |
| Medium   | [CVE-2026-116157](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-pj4h-g4pf-66v3) | 7.1.2-33       |
| Medium   | [CVE-2026-116158](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-m938-565c-h9qf) | 7.1.2-33       |
| Medium   | [CVE-2026-116159](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-c2qq-jqw7-q4mx) | 7.1.2-33       |
| Medium   | [CVE-2026-116160](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-6p6q-wfrv-ffhh) | 7.1.2-33       |
| Medium   | [CVE-2026-119124](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x48p-6655-8qgv) | 7.1.2-34       |
| Medium   | [CVE-2026-86423](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-5m9j-96ff-j6qc)  | 7.1.2-30       |
| Medium   | [CVE-2026-86425](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-chf5-8rv9-gjqr)  | 7.1.2-30       |
| Medium   | [CVE-2026-93587](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-89wq-f8f6-2j2v)  | 7.1.2-31       |
| Medium   | [CVE-2026-93588](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-92rw-c5mw-27v4)  | 7.1.2-31       |
| Low      | [CVE-2026-109266](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3429-f84m-8qhw) | 7.1.2-32       |
| Low      | [CVE-2026-109274](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7q74-r26w-fwcx) | 7.1.2-32       |
| Low      | [CVE-2026-109279](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8x3v-wr32-qqh4) | 7.1.2-32       |
| Low      | [CVE-2026-109280](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-v2x3-wpmg-c4w6) | 7.1.2-32       |
| Low      | [CVE-2026-109282](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8xmr-6q99-c4x8) | 7.1.2-32       |
| Low      | [CVE-2026-116145](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-4wfv-467j-fqh9) | 7.1.2-32       |
| Low      | [CVE-2026-116150](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-8w9c-hj38-8pf9) | 7.1.2-33       |
| Low      | [CVE-2026-116153](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-7438-vh5v-v52h) | 7.1.2-33       |
| Low      | [CVE-2026-86422](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-x8g2-7r3w-h44p)  | 7.1.2-30       |
| Low      | [CVE-2026-86424](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-9x6f-98x9-rx6g)  | 7.1.2-30       |
| Low      | [CVE-2026-93586](https://github.com/ImageMagick/ImageMagick/security/advisories/GHSA-3rjr-534c-8v67)  | 7.1.2-31       |

##### No longer detected; upstream fix not confirmed

| Severity | CVE                                                                 | Note                                                                                                                                     |
| :------- | :------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------- |
| High     | [CVE-2026-108693](https://nvd.nist.gov/vuln/detail/CVE-2026-108693) | Windows Ghostscript executable search-path finding; no upstream patched-version record verified. Not included in the 82 confirmed fixes. |

##### Still detected at 7.1.2-35

| Severity | CVE                                                             | Note                                                                   |
| :------- | :-------------------------------------------------------------- | :--------------------------------------------------------------------- |
| Critical | [CVE-2014-9826](https://nvd.nist.gov/vuln/detail/CVE-2014-9826) | Still reported by the isolated scan.                                   |
| High     | [CVE-2017-5506](https://nvd.nist.gov/vuln/detail/CVE-2017-5506) | Still reported by the isolated scan.                                   |
| Medium   | [CVE-2016-7538](https://nvd.nist.gov/vuln/detail/CVE-2016-7538) | Still reported by the isolated scan.                                   |
| Medium   | [CVE-2023-5341](https://nvd.nist.gov/vuln/detail/CVE-2023-5341) | Advertises a fix of 7.1.2 but still matches 7.1.2-35; requires triage. |

The four remaining entries are scanner findings, not assertions that the corresponding defects are present in this build.
CPE-based findings require triage.

##### Validation status

- ImageMagick 7.1.2-35: isolated vcpkg Debug/Release installation and post-build checks passed.
- Magick++ and MagickWand consumers: MSVC and clang-cl, Debug and Release (eight combinations) passed.
