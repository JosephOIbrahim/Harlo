<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.png">
    <img src="assets/readme/wordmark-light.png" alt="HARLO" width="320">
  </picture>
</p>

# Memory and coaching for Claude, kept on your computer.

Harlo remembers how you work, reads your Apple Watch if you let it, and helps Claude ease off when you're running low.

<br>

<a href="#01-install"><img src="assets/readme/set-up-harlo.svg" alt="Set up Harlo" height="64"></a>

<sub>v0.2.0 · Needs Python 3.12 or newer, Rust, Git LFS, and Claude Desktop or Claude Code.<br>The Apple Watch link also needs a Mac and an iPhone.</sub>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Install it and connect Claude |
| **[02 How it works](#02-how-it-works)** | See what it does in a conversation |
| **[03 Apple Watch](#03-apple-watch)** | Connect your Apple Watch |
| **[04 Privacy](#04-privacy)** | Know what stays private |
| **[05 Reference](#05-reference)** | Read the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Get the code**

```bash
git lfs install
git clone https://github.com/JosephOIbrahim/Harlo.git
cd Harlo
```

This downloads about 240 MB of training data.

<br>

**2. Install it**

```bash
python3.12 -m venv .venv312
source .venv312/bin/activate
pip install -e . "mcp<2"
```

On Windows, the first two lines are `py -3.12 -m venv .venv312` and `.venv312\Scripts\activate`.

Keep `"mcp<2"`. Harlo doesn't start with version 2 of that package.

<br>

**3. Check it**

```bash
python scripts/health_check.py
```

Look for `"engine": "active"`. If `stage_type` says `mock`, that's fine.

<br>

**4. Connect Claude Desktop**

Add this to `claude_desktop_config.json`, with your own path, then restart Claude:

```json
{
  "mcpServers": {
    "harlo": {
      "command": "/path/to/Harlo/.venv312/bin/harlo"
    }
  }
}
```

**For Claude Code,** run this with your own path:

```bash
claude mcp add --scope user harlo -- "/path/to/Harlo/.venv312/bin/harlo"
```

On Windows, the path ends in `.venv312\Scripts\harlo.exe`.

<br>

**[Semantic search and longer steps](INSTALL.md)**

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 How it works

```mermaid
flowchart TD
    accTitle: How Harlo works in a conversation
    accDescr: You talk to Claude. Harlo recalls what matters and reads your energy and momentum. Claude answers to match, and Harlo remembers.
    A["You talk<br/>to Claude"] --> B["Past work<br/>recalled"]
    B --> C["Your state<br/>read"]
    C --> D["Claude's answer<br/>fits your day"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is Harlo. Gray is you and Claude.</sub>

<br>

| Claude can use | To |
|:---|:---|
| **`coach`** | Read your energy, momentum and burnout |
| **`recall`** | Find something you worked on before |
| **`store`** | Remember something new |
| **`query_past_experience`** | Find something you stored recently, before `recall` can see it |
| **`patterns`** | Spot habits over time |
| **`status`** | Show how the session is going |

<br>

**Burnout wins.** When you hit red, Harlo stops everything else and offers recovery.

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Apple Watch

The data goes from your Watch to your iPhone, then to your Mac over your home network. **Every data type starts switched off.** You turn on the ones you want.

<br>

**1.** Build the iPhone app in Xcode and install it on your phone. Choose your own team under Signing first. **[Follow the steps](ios/HarloPulse/README.md)**

**2.** On the Mac, get a six-word pairing code:

```bash
python -m harlo.cli.main pulse pair
```

**3.** Enter the code on your phone, then start listening:

```bash
python -m harlo.cli.main pulse listen
```

**4.** Tap **Push Now** on the phone to send the first reading.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Privacy

**Your memories, health readings and history are stored only on your devices.** Harlo has no cloud service. What Claude reads is sent to Claude.

<br>

| Good to know | Details |
|:---|:---|
| **Claude sees your memories** | `recall` sends the ones it finds. `coach` sends your five newest, along with your state |
| **Raw health readings aren't saved** | Your Mac keeps only the result, such as "running low" |
| **You can unpair** | Run `python -m harlo.cli.main pulse unpair` |

<br>

**[Report a problem](https://github.com/JosephOIbrahim/Harlo/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Benchmarks, sprints, every diagram and the file map |
| **[Install guide](INSTALL.md)** | Longer steps and fixes for common errors |
| **[Architecture](docs/ARCHITECTURE.md)** | How the parts fit together |
| **[Production settings](docs/PRODUCTION.md)** | Switches, data locations and health checks |
| **[The 33 rules](CLAUDE.md)** | What Harlo may never do |
| **[Mac app signing](docs/SIGNING.md)** | Build and sign `Harlo.app` |

<br>

### License

[Apache 2.0](LICENSE). Patent pending: [what that means for you](PATENTS.md). See also the [notice](NOTICE).
