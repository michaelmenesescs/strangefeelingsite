# Claude Code — Ableton MCP Integration

This project is wired up so Claude can directly interface with Ableton Live via the **AbletonMCP** Model Context Protocol server. Once connected, Claude can create synth patches, build Audio/MIDI racks, sequence, mix, and control your hardware gear — all from conversation.

---

## One-Time Setup

### 1. Install `uv` (Python package runner)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Install the Ableton Remote Script

The Remote Script is the bridge between Ableton's Python API and the MCP server.

**macOS:**
1. Find your Ableton User Remote Scripts folder:
   `~/Library/Preferences/Ableton/Live <version>/User Remote Scripts/`
2. Create a folder named `AbletonMCP` inside it
3. Download `__init__.py` from https://github.com/ahujasid/ableton-mcp and place it in that folder

**Windows:**
1. Navigate to:
   `C:\Users\<Username>\AppData\Roaming\Ableton\Live <version>\Preferences\User Remote Scripts\`
2. Create folder `AbletonMCP`, drop `__init__.py` inside

### 3. Activate the Remote Script in Ableton

1. Open Ableton Live
2. Go to **Settings → Link, Tempo & MIDI**
3. Under **Control Surface**, select `AbletonMCP`
4. Set **Input** and **Output** both to `None`
5. Close Settings — the script is now live

### 4. Start the MCP Server

Before starting a Claude Code session, run:

```bash
uvx ableton-mcp
```

Keep this terminal open while working.

### 5. Start Claude Code

```bash
claude
```

The `AbletonMCP` server defined in `.claude/settings.json` connects automatically. Claude will now have access to Ableton tools.

---

## What Claude Can Do via MCP

| Capability | Examples |
|---|---|
| **Synth patches** | Design Operator/Analog/Wavetable patches from scratch |
| **Rack building** | Build Audio Effect Racks and MIDI Effect Racks with macros |
| **Session control** | Create/launch clips, set tempo & time signature, arm tracks |
| **MIDI sequencing** | Write notes into clips, set velocities, edit note durations |
| **Mixer** | Set levels, panning, sends, solo/mute tracks |
| **Hardware routing** | Route to external gear via MIDI channels and audio I/O |
| **Device parameter control** | Automate or set any parameter on any device |

---

## Working With Hardware Gear

To route MIDI to external synthesizers or drum machines:

1. Create a **MIDI track** in Ableton
2. Set **MIDI To** → your hardware's MIDI interface port
3. Set the **channel** to match your hardware's receive channel
4. Tell Claude the track name and hardware device — e.g.:
   > "Route track 'Juno' to MIDI output 'UM-ONE' channel 1"

Claude can then sequence the hardware directly, set program changes, and CC-automate parameters.

For audio return from hardware:
1. Create an **Audio track**, set **Audio From** to your interface input
2. Claude can treat it like any other audio source for mixing and effects

---

## Techno Production Workflow

See `ableton/techno-patches.md` for ready-to-use patch recipes and rack templates.

### Quick-start prompt examples:

**Kick drum:**
> "Build a punchy techno kick on track 1 — Operator sine wave with short decay, heavy compression, and a transient shaper."

**Acid bass:**
> "Create a 303-style acid bass on track 2 — Analog mono synth, resonant filter sweep, overdrive, and a 16-step sequence in Dm."

**Atmospheric pad:**
> "Design a dark, drifting pad on track 3 — Wavetable with slow LFO on filter cutoff, reverb tail of 8 seconds, stereo widener."

**Hardware sequencing:**
> "Send a 4-bar Euclidean pattern to my Digitakt on MIDI channel 10, 16th notes, 120 BPM."

---

## MCP Config Reference

`.claude/settings.json`:

```json
{
  "mcpServers": {
    "AbletonMCP": {
      "command": "uvx",
      "args": ["ableton-mcp"]
    }
  }
}
```

Only run **one** instance of the MCP server at a time.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Claude doesn't see Ableton tools | Make sure `uvx ableton-mcp` is running before starting claude |
| Remote Script not appearing | Verify the `AbletonMCP` folder has `__init__.py` in the correct Ableton preferences path |
| MIDI not reaching hardware | Check interface port name in Ableton MIDI preferences and confirm channel matches hardware |
| Connection drops | Restart `uvx ableton-mcp` and re-open Claude Code |
