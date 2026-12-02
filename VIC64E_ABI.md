# VIC64E SDK 0.14q — experimental ABI 1

Based on the frozen v014e core used by v014h/v014n, not on a physical board certification. The current PRG uses the socket aperture directly. The Python builder is the executable example (Python 3, standard library), the ca65 include is a convenience template and was not assembled here.

## Aperture and protocol

| Address | Write | Read |
|---|---|---|
| $D02F | unlock bytes 56 36 34 45 in order; 00 disarms | E1 when armed |
| $D030 | bit 0 requests extended video | ABI revision 01 |
| $D031 | internal index 0..7 | index |
| $D032 | data for selected register | selected register data |
| $D033 | bit 0 clears sticky errors | status |

Before the unlock sequence, the demo writes ASCII `VIC2` to $D03F (Kawari unlock), then ASCII `V64E` to $D02F. A real device must also satisfy the outer allow condition. Reset/disallow disarms the decoder. Do not write to the aperture from competing interrupt handlers.

| Index | Role |
|---:|---|
| 0/1 | VRAM address low/high |
| 2 | accepted write, auto-increments address |
| 3 | status: bit 0 busy, 1 overrun, 2 invalid, 3 read-valid; write bit 0 clears errors |
| 4 | read mode/fault: bit 0 requested, 1 active, 7 fault |
| 5 | trigger read (write), auto-increments on acceptance |
| 6 | latched read value |
| 7 | frame IRQ: bit 0 enable, bit 1 pending; write bit 1 acknowledges |

Wait for busy to clear after **every** accepted transaction. For a read, set address, select 5, write trigger, poll busy then check read-valid, select 6 and read. The camera registers are write-only. Check sticky errors rather than assuming a write succeeded. Do not write reserved addresses.

## VRAM layout (byte addresses, decimal)

| Base | Length | Encoding |
|---:|---:|---|
| 0 | 24000 | 1000 tiles, each 8 rows of 3 bytes, 3 bits/pixel, little endian, x=0 at LSB |
| 24000 | 16000 | 8 palette indices/tile, 2-byte stride, even byte low 6 bits, odd byte reserved |
| 40000 | 256 | 64 sprite descriptors (4 bytes each) |
| 40256 | 4096 | 64 sprites x 16 rows x 4 bytes, 2 bits/pixel |
| 44352 | 512 | 4 palette slots/sprite, 2-byte stride, even byte low 6 bits |
| 44864 | 512 | 128 projectile descriptors |
| 45376 | 2048 | 128 projectiles x 8 rows x 2 bytes, 2 bits/pixel |
| 47424 | 1024 | 4 palette slots/projectile, 2-byte stride |
| 48448 | 1024 | 256 particle descriptors |
| 49472 | 512 | one palette index/particle, 2-byte stride |
| $C400 | 3 | scroll x low, x bit 8, y; latched at frame start; 320x200 wrap |
| $C480 | 128 | 64 global RGB444 words, little endian, bits 15:12 zero |

Descriptor bytes: x low, x bit 8, y, flags. Bit 7 = enabled. Particle bits 5:4 = side length minus one (1..4 pixels). Sprite/projectile local pixel slot zero is transparent. The 64 colors are selected from 4096 RGB444 possibilities, not 4096 simultaneously. Palette slots for object graphics: three opaque and one transparent. Coordinates outside the visible area clip; background wraps at 320x200. Object coordinates are screen-space. Priority as in frozen RTL: particles > projectiles > sprites > tiles; lower slot wins within a class. Test actual overlap on the target runtime.

The 448 slots are a capacity limit, not a guarantee of 448 visible objects on one scanline. Tested dense configuration: 32 sprites, 16 projectiles, 16 particles on a line; synthetic all-448-on-one-line exceeds line budget. No larger world map or hardware physics is implemented by this SDK.

## Development workflow

See `../source/ember_vault/README.md` for the actual demo builder. The ca65 include and excerpt are illustrative, not a standalone tested ca65 project. Always poll the busy flag and check sticky errors in new code. The optimized demo uses a separately qualified access schedule; do not assume arbitrary back-to-back writes are safe.
