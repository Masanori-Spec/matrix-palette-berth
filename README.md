# MatrixPaletteBerth — exact RGB palette normalization for mixed matrix tags

[配布ZIPをダウンロード](./MatrixPaletteBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline helper for miniature silent palette reels, pixel-art proofs and graphic swatches encoded with inconsistent YUV matrix tags. Changing a BT.601 (SMPTE 170M) matrix tag to BT.709 without changing Y/Cb/Cr bytes changes the decoded colors; changing pixel bytes using a generic conversion can also fail exact RGB representability. Some clipped RGB colors have many different legal YUV preimages. One may need to preserve a raw channel for a declared palette role while consolidating duplicate displayed colors.

MatrixPaletteBerth exhaustively queries the installed FFmpeg decoder for every nominal limited-range YUV444P8 triple in each of two matrix modes. It finds a minimum shared target palette with exactly identical RGB24 results for every pixel of the declared clips, respecting per-role raw Y/Cb/Cr locks. It then encodes and decodes real silent FFV1 Matroska files and checks source, target and a naive retag-only control. This is a matrix-only tool: color range stays limited and primaries/transfer stay BT.709.

## Quick start

Python 3.10+, NumPy, local FFmpeg and ffprobe. Optional Pillow/ReportLab only for the overview. No account, network, external service or audio generation.

    python3 native_guard.py collect bt709 manifest.json --clip Retro examples/main/RetroCards-source.mkv --clip Modern examples/main/ModernCards-source.mkv
    python3 matrix_palette.py manifest.json plan.json
    python3 native_guard.py apply manifest.json plan.json delivery

The collect command accepts one to four supported local MKVs and makes an explicit manifest, deduplicating each (matrix,raw triple) across input clips. The scan command is the one-clip equivalent:

    python3 native_guard.py scan examples/main/RetroCards-source.mkv Retro bt709 one.json

Edit the manifest lock booleans if a raw channel must be preserved; scenario examples include such locks. Use a new output path. Exit 3 means infeasible and yields a refusal plan with reasons. Exit 2 means invalid input/stale plan/native disagreement. Outputs are regenerated from declared bytes and do not overwrite or alter the original file. An exact plan is not a verified deliverable until apply passes native checking. The retained source and naive-retag clips are diagnostics; deliver only *-target.mkv.

Scope of actual clip scan and output: local MKV ≤16 MiB, one FFV1 video stream, no audio/subtitle/data/attachments/chapters, progressive 64×64 YUV444P8, 10fps, 1–4 frames per clip, square pixels, timestamps 0,100,... ms, no crop or side data; stream and frame metadata agree; explicit matrix smpte170m or bt709, limited range, BT.709 primaries/transfer. All used YUV values must be nominal: Y 16–235, Cb/Cr 16–240. This fixed size and format are deliberate bounded palette-proof conditions. Not a general video editor or long-form transcoder.

## Manifest and objective

Schema matrix-palette-1. Target matrix smpte170m or bt709; 1–12 roles, max 8 associated with any one exact decoded RGB. Each role has safe unique id, source matrix, yuv [Y,Cb,Cr], lock [true/false, true/false, true/false]. Each clip has unique id, matrix and frames. Each frame is a 4096-character lowercase hexadecimal string of role indices 0..b, row-major. A clip can use only matching-source-matrix roles, every declared role must occur. Role IDs are explicit palette identities; roles with equal RGB may share a target code unless raw locks prevent it. Scan/collect initially sets all locks false; exact RGB remains protected for all pixels.

All 220×225×225 = 11,137,500 nominal triples per matrix are queried in actual 64×64 planar frames. The final padded frame is trimmed. The exact decoder contract is:

    scale=in_color_matrix=MATRIX:in_range=tv:out_range=pc:flags=bitexact+accurate_rnd+full_chroma_int,format=rgb24

Here MATRIX is smpte170m or bt709. This is RGB **code equality for this FFmpeg contract**, not a perceptual tolerance, ICC-managed equivalence, or all media players' interpretation. No formula is substituted for actual installed decoder output. Every plan stores the FFmpeg version and SHA-256 of both canonical full tables, recomputed at apply/verification time; another build can require replanning. Tables are temporary in-memory data, not shipped or fetched externally.

Each role's target domain consists of all target triples decoding to identical RGB minus those violating raw-channel locks. An empty domain is explicitly infeasible, distinguishing zero native preimages from a raw-lock conflict. Distinct RGB groups cannot share target raw triples. Within a group, choose a common tuple for each nonempty subset of roles by intersecting domains and minimizing weighted code movement Σ(pixel count × L1(YUV change)). A partition DP minimizes target code count first, weighted movement second, then stable canonical code/role-mask order. Exact only within the finite legal-decoder domain and the model constraints; do not infer general color-space conversion guarantees.

The real apply step checks metadata on all output streams and frames, exact timestamps, complete raw planes, explicit decoded RGB, and the same flags with auto matrix/range metadata. Source and target decoded RGB must be byte-identical and match the actual tables; unmodified-code retag is verified as a diagnostic. No accepted output folder on any mismatch. All files and palettes in examples are newly authored synthetic geometry/color swatches, silent.

## Results

Main: 12 roles, 6 unique native RGBs, 7 target triples because two identically displayed orange roles have incompatible locked Y codes. All 16,384 RGB pixels unchanged; naive tag change alone changes 6,656. Weighted raw code movement 96,640. Reverse direction: 6 roles → 3 triples, all 8,192 pixels protected. Clipped group: 3 roles → 1 tuple, legal target inverse pool 1,917 triples, 8,192 exact pixels. Blocked fixture: RGB [45,203,2] has no target 709 legal preimage; a separate role has one preimage but conflicts with its raw locks. Real source and naive control differ at all 4,096 pixels; no target output.

Independent oracle: both full native tables re-enumerated V/Y/U-major with 137 leading pixels, position/order changed, 22,275,000 exact comparisons all match. Independent Cartesian assignments or separately enumerated partitions for 110 random and 4 initial fixtures: 128,735 assignment checks, 5 large-alias partition checks, 9,798 candidate-role checks. Actual main/reverse/clipped 18 silent MKVs and 32,768 protected pixels; 98,304 auto/explicit comparisons. Collect round-trip extra 6 silent MKVs, 16,384 preserved pixels, same source raw hashes and target RGB hashes, 12 roles→6 target codes without raw locks. Rejection diagnostic 2 silent MKVs, raw out-of-range and too-many-frame scan refusals. See the JSON receipts and OVERVIEW.pdf.

    bash tests/verify_release.sh /new/absolute/proof-directory

## References and limits

- [FFmpeg official filters documentation](https://ffmpeg.org/ffmpeg-filters.html): scale matrix/range and setparams.
- [FFmpeg libswscale 7.0 public source](https://ffmpeg.org/doxygen/7.0/yuv2rgb_8c_source.html): fixed-point coefficients and conversion implementation (not imported; the installed app is queried).
- [FFmpeg ffprobe documentation](https://ffmpeg.org/ffprobe.html): stream/frame metadata.
- [FFmpeg codecs documentation](https://ffmpeg.org/ffmpeg-codecs.html#ffv1): lossless FFV1.

Tested FFmpeg 7.1.6 Debian Linux, headless. Not general color-managed Rec.601→Rec.709 primary conversion; both primaries and transfer explicitly fixed to BT.709. No full-range, extended YUV, HDR, alpha, chroma subsampling, resize, dither, secondary metadata roundtrip, arbitrary dimensions/timing, other codecs, playback app coverage, GUI or real user clip tests. No speed/visual-quality improvement claim; minimizing stored exact palette codes does not imply compressed-byte savings. Free/offline, original synthetic examples, MIT for project only. FFmpeg/NumPy/Pillow/ReportLab retain their own licenses.
