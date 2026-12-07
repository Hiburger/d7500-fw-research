# d7500-fw-research

---

# D7500 firmware work // complete findings, 2026-12-06/07

Before you continue, could be great to get some extra context by checking out github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool/issues/3

I don't have the words tbh. What a shame. Anyway, while unsuccessful, I still learned stuff tonight,
writing down because the D7500 platform is barely documented. 

Everything below was established on real hardware unless marked otherwise. This document exists so the next person starts from smth  

## 1. The container is accepted

A repacked image was flashed to a D7500 and the body booted on it. Nikon's update
path verifies the directory, both CRC levels and `SHA1(body‖K8)`, and a recomputed
repack satisfies all of it. `header[0x14:0x20]` is **NOT** an enforced signature:
it was copied verbatim while the body underneath it changed, and the update was
accepted. The version offered and installed comes from the module banner
(`b1450_112.bin` offset `0x48`, `Ver.1.x`), not from the filename. A same-version
file is offered; downgrade was never tested.

Consequences: `repack_firmware.py`'s container model is correct for EXPEED 5, not
just EXPEED 4. CRC-16 has `crc(M ‖ crc(M)) = const`, so the package CRC stays at
`0x637d` across module edits — the module CRCs carry the integrity, not it.

## 2. The movie rate table — decoded and measured

`b1450_112.bin` file `0x802d88`, 28 records × 28 bytes:
`u16 w, u16 h, u32 fps_num, u32 fps_den, u32 flags, u16 n, u16 k, u32 rate_a, u32 rate_b`.
`rate_b = rate_a/1.2`; `rate_a` is Nikon's published "maximum bit rate".
Two records per mode (High/Normal). Levels chosen per mode: 4.1 / 4.2 / 5.1.

Measured on this body: 4K daylight 128.5–135.0 Mbps of the 144 cap (89–94%);
1080p60 daylight 40.9 of 48 (85%). **The caps bind on real footage.** Audio is
uncompressed PCM 1.536 Mbps and must be counted in the budget. 4K has no Normal
quality on this body; the 72/60 Mbps row is inert.

## 3. The timer table — decoded, mapped, and bounded

`0x864d3c` (20 words) + `0x864da4` (10 words), u32 milliseconds. A 30-entry
array **parallel to the rate table**: index *i* ↔ mode, two entries per mode.
Confirmed by a display-mapper image (30 distinct values 100–390 s):

| index | mode | displayed |
| --- | --- | --- |
| 0 | 4K 30p | 01m40s |
| 6 | 1080p 60p | 02m40s |
| 10 | 1080p 30p | 03m20s |
| 12 | 1080p 25p | 03m40s |
| 14 | 1080p 24p | 04m00s |
| 16 | 720p 60p | 04m20s |
| 18 | 720p 50p | 04m40s |

All values below stock display correctly, boot fine, and are read when the HUD is
drawn. **Changing this value above stock is not survivable:**

| value | mode | result |
| --- | --- | --- |
| 1799 s (stock) | all | records |
| 3 h, all entries | 4K, 1080p60, 1080p30 | hangs at record start |
| 1:49:00, all entries | 1080p30 | hangs at record start |
| 1:20:00, indices 6–9 only | 1080p60 | hangs |
| stock, indices 0–5 | 4K | **records fine** |

The last two lines kill the file-count theory: 1:20:00 at 1080p60 is ~6.7 files,
well inside 8, and it still hung, while 4K with stock entries recorded normally
next to long neighbour entries. The variable is the **value's magnitude**, not
the mode and not the file plan.

Two candidate mechanisms remain, with different ceilings:

- a structure sized ~1800 entries (per second or per minute) → ceiling **30:00**
- a 16-bit frame counter (`timer × fps > 65535`) → ceiling **36:26 @30p, 18:12 @60p, 45:29 @24p**

Discriminating experiment, cheap on a body already being flashed: set 1080p30
(index 10) to ~2000 s and record 20 s. Records → frame-counter theory, and the
ceiling is mode-dependent. Hangs → the 1800-entry structure, ceiling 30:00.
Under the frame-counter theory, 1080p24 should tolerate ~45 minutes while
720p60 tolerates ~18 — testing both at one value separates them in one flash.

**Either way, hours are unreachable by editing data.** The 29:59 cap behaves
like the size of an allocation, not like a policy value. Passing it means
finding that allocation in code and enlarging it or changing what indexes it.

## 4. File size, split, and the real walls

The body **rolls over** at 4 GiB (measured: one 4,189,420,481-byte file closed
105 MB under 4 GiB, then a second file with no gap, 8976 continuous frames).
The budget is **8 files × 4 GiB**, confirmed by Nikon's footnote.

| mode | measured total | per 4 GiB file | 8-file wall |
| --- | --- | --- | --- |
| 4K 30p | 130 Mbps | 4:10 | ~31:46 |
| 1080p 60p | 42.6 Mbps | 13:07 | ~1:44:56 |
| 1080p 30p | 11.5 Mbps | 48:37 | ~6:29 |

So even with the timer solved, 4K is capped by the eight-file count at ~32
minutes, and only 1080p-class modes can reach hours. Freeing 4K fully means
also finding the eight-file constant.

The pairs at `0x864e7c` — `(3:00,6:00)×3, (10:00,20:00)×2, (20:00,29:59)×5` —
are **not** clip caps: 4K ran 4:06 and only stopped at the file boundary, and
the 3+2+5 grouping matches the manual's ten menu modes. Their second values
are 1799000 (five of them). Meaning unresolved; nothing depends on them.

## 5. Operational notes

- The card scan happens at boot or on entering the firmware menu; sleep does
  not re-scan and D7500 may not suggest the update. Reboot so it re scans.
- macOS copies leave `._D7500_*.bin` sidecars on exFAT; delete before flashing.
- A hung recorder leaves the mirror up: battery out, **five minutes**, battery
  in, shutter press. Recovered four times; the mechanism has taken no damage.
- `0x864e7c`'s pairs, the 18-byte mode records at `0x7c7780`, and the
  `FirmwareChkLib.c` string (`0x1392e1`) are unmapped and worth mapping.

## 6. Image inventory

| file | sha256 | what |
| --- | --- | --- |
| `D7500_0112.bin` (stock) | `47e795e1…ba0ee` | Nikon's own, keep forever |
| `D7500_0122.restore.bin` | `e3c51361…7272b` | stock timer everywhere, banner 1.22, **3 bytes from Nikon's** |
| `D7500_0119.mapper.bin` | `fc9b95c5…0af6f3` | 30 distinct sub-stock values; display-mapping probe |
| `D7500_0121.sel.bin` | `9da2d165…7c98b4` | 1080p60 1:20, 1080p30 3 h — 1080p60 hangs, do not flash |
| `D7500_0116.3h.bin`, `0117`, `0118` | — | superseded |

`D7500_0122.restore.bin` is the current recommendation: a fully working body
identical to stock except the version banner. If the banner must read a real
Nikon version, put the original `D7500_0112.bin` on a card and see whether a
downgrade is offered; a refusal costs nothing.

## 7. Where the goal actually stands

"Push the limit to 2–3 hours" is blocked by a sized structure around 30 minutes,
not by a constant. The honest next step is code-level: locate whatever the
recorder sizes from this table (search for materialised constants `0x64d3c` /
`0x4d3c` / `1799` / `1800` via MOVW/MOVT and ADD immediates in `b1450`'s code,
or for an ~1800-entry or 7200-byte allocation), then decide whether enlarging
it is worth the diff. That is a code patch with code risk, and it should be
planned as its own project — not as an evening of constants.


I... uh.. nah nothing. I'm out (for now) 
