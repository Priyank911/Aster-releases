<p align="center">
  <img src="images/aster-logo.svg" alt="Aster logo" width="110">
</p>

<h1 align="center">Aster</h1>

<p align="center">A desktop browser that you and your AI agents share.</p>

<p align="center">
  <a href="https://github.com/Priyank911/Aster-releases/releases/latest"><b>Download Aster</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#first-task">First task</a> ·
  <a href="#problems">Problems</a>
</p>

![An agent's Space in Aster, asking the person to approve an order](images/agent-space.png)

You browse as usual. Your AI agent works beside you in a Space of its own, using the sites you are signed in to. You can watch each step, and take over or stop it at any time.

## What you get

- **You approve what matters.** Purchases, messages, deletions and uploads wait for your answer. You enter passwords and card details yourself.
- **Separate Spaces.** Agents cannot read or control your personal tabs.
- **Vault.** Files, notes and skills that agents can use again. Items you mark as private are never shown to them.
- **Phone control.** Send tasks and answer approvals from Telegram or Discord. When a task needs you for a check, a password or a code, open the link and do that step on your phone.
- **Everyday tools.** Import from Chrome, a command palette, phone and tablet page sizes, and developer tools.

Aster has no AI model of its own. It works with Claude Code, Codex, VS Code Copilot, Antigravity and opencode.

## Install

You need a 64-bit Intel or AMD computer. There is no Mac version yet.

### Windows 10 and 11

Open the `.exe` file. It needs no administrator rights.

Aster is not signed yet, so Windows may show "Windows protected your PC". Check that the file came from this page, then press **More info** and **Run anyway**.

### Linux, one command

```sh
curl -fsSL https://tryaster.xyz/install.sh | sh
```

It picks the right file for your system, checks it and installs it. You can [read the script](https://tryaster.xyz/install.sh) first. To install by hand instead, use one of the next two sections.

### Ubuntu, Debian and Mint

Open a terminal in the folder with the `.deb` file and run:

```sh
sudo apt install ./Aster-*.deb
```

### Other Linux

Open a terminal in the folder with the `.AppImage` file and run:

```sh
chmod +x Aster-*.AppImage
./Aster-*.AppImage
```

On Ubuntu, use the `.deb`. Ubuntu blocks the browser's security sandbox in an AppImage.

## First task

1. Install one of the agents above and sign in to it.
2. Open Aster once. It adds the `/aster` skill to the agents it finds.
3. Open a new terminal, start your agent and type `/aster` with a task:

```text
/aster find running shoes under $120 rated 4.3 or higher
```

## Update

Aster shows a card when there is a new version. Press **Update**, then **Restart now**. Your tabs open again afterwards. To check yourself, go to **Settings**, **Updates**.

## Uninstall

| System | How |
|---|---|
| Windows | **Settings**, **Apps**, **Installed apps**, Aster |
| Ubuntu, Debian and Mint | Run `aster uninstall-skill`, then `sudo apt remove aster` |
| Other Linux | Run `aster uninstall-skill`, then delete the file |

Your data stays. To remove it too, delete the `.aster` folder in your home folder.

## Privacy

- History, sign-ins and Vault files are stored on your computer, in the `.aster` folder.
- The parts of a page that an agent reads go to the company that runs its AI model.
- Telegram and Discord messages are not end-to-end encrypted.
- When you do a step from your phone, the page and what you type pass through `go.tryaster.xyz`, encrypted with a key that is only in your link. You can turn this off in **Settings**, **Phone**.
- Aster asks GitHub for the newest version number a few times a day.

## Problems

| Problem | What to do |
|---|---|
| `aster` is not found | Open a new terminal. |
| Your agent does not know `/aster` | Run `aster install-skill`, then restart the agent. |
| Something else does not work | Run `aster doctor` and follow what it says. |
| A site asks if you are human | Answer it yourself, in Aster or from the link on your phone. Aster never does this for you. |
