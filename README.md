# GT4SpecII-ServerPatch

**The Spec II v1.10 server patch** brings online play back to Gran Turismo 4 Spec II v1.10. It patches your own
Spec II v1.10 disc image so the game's Online mode connects to a server you run with
[GT4SpecII-Server](https://github.com/PenguinVRLab/GT4SpecII-Server). Players on emulators and on real PlayStation 2
consoles race each other on the same server.

## What it does

- Restores the Online button and points the game at your server.
- Replaces the public key in the game's boot file with the GT4SpecII-Server project key, so that server can read the
  game's first message (see "The patched disc and the server are a matched pair" below).
- Skips the retired DNAS step inside the game's own network script; no DNAS server is needed.
- Fixes a script bug that crashed GT Online Home.

It adds no new Spec II content: it is only the online layer over Spec II v1.10.

## What you need

- Your own Gran Turismo 4 Spec II v1.10 disc image. None is included.
- [xdelta3](https://github.com/jmacd/xdelta) 3.0.11 or newer, to apply the patch (checked with 3.0.11 on Linux and 3.1.0
  on Windows).
- A [GT4SpecII-Server](https://github.com/PenguinVRLab/GT4SpecII-Server) on your network.
- A PS2 emulator with network support (tested in PenguinScreen2), or a real PS2 with a network adapter and a way to
  load a disc image (tested with Open PS2 Loader from USB).

## Apply the patch

1. Check your image against [patch/SHA256SUMS](patch/SHA256SUMS): it must be the Spec II v1.10 image listed there.
2. Apply the patch:

   ```
   xdelta3 -d -s "Gran Turismo 4 Spec II (v1.10).iso" patch/spec2-v1.10-server-patch.xdelta GT4-SpecII-v1.10-server-patch.iso
   ```

3. Check the result against the output line in [patch/SHA256SUMS](patch/SHA256SUMS).

## The patched disc and the server are a matched pair

The game encrypts its first message to a server with a public key stored in its boot file, and only a server holding
the matching private key can read it. This patch writes the GT4SpecII-Server project key's public half there (64
bytes), in place of the key the disc came with.

- A disc patched with this patch logs in to a GT4SpecII-Server that uses its default key. It cannot log in to a server
  that uses another key: the game stops at server select with error 0:0:0:7.
- A disc without this patch (unpatched, or patched for another server) cannot log in to a GT4SpecII-Server.
- The project key is public on purpose, both halves, in the server's source. It gives no secrecy: do not treat what
  the game sends to a server as private.

## Emulator game ID

The patched image has its own emulator game ID (CRC): **746B2E29**, where unpatched Spec II v1.10 is 646B2E29. To give
it that ID, and to keep it when the key was written, the patch changes five bytes of padding in the boot file that the
console never loads, so a real PS2 runs it the same way.

PCSX2 and PenguinScreen2 name per-game settings and save-state slots by this ID. If you already have them for Spec II
v1.10 and want them in the patched game, copy or rename them:

- per-game settings: `SCUS-97436_646B2E29.ini` to `SCUS-97436_746B2E29.ini` (in `gamesettings`);
- save states: `SCUS-97436 (646B2E29).NN.p2s` to `SCUS-97436 (746B2E29).NN.p2s` (in `sstates`), so the slot menu
  finds them.

## Connect

- **Emulator:** map the game's two server names to your server in the emulator's network settings. For PCSX2 and
  PenguinScreen2, see [settings/pcsx2-network.ini](settings/pcsx2-network.ini).
- **Real PS2:** in the game's network settings, set the DNS server to your GT4SpecII-Server's address, and give the
  server the two routes in [settings/routes.txt](settings/routes.txt).

Then choose Online in the game, create an account from the Login screen's Registration, and pick Quick Races.

## Status

Tested in December 2026 on a local network: login, GT Online Home, shared lobbies, and finished races between the
PenguinScreen2 emulator (Linux and Windows) and a real PS2.

## License

Our own files are GPLv3 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). The patch encodes changes to game data owned
by its rights holders and to the Spec II mod; those are not ours to license. You must supply your own disc image.

## Credits

The Spec II mod's authors; the GT4 Online beta preservation community; Gran Turismo Bulgaria contributors.

Not affiliated with or endorsed by Sony Interactive Entertainment or Polyphony Digital.
