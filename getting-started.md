# Getting Started with ChainNotes

ChainNotes is a privacy-first note-taking app with blockchain-backed proof of originality. Your notes are encrypted end-to-end — only you can read them.

## Creating Your Vault

### Option A: Seed Phrase (Recommended)

1. Open ChainNotes and click **Create New Vault**
2. You'll receive a **12-word seed phrase** — this is your master key
3. **Write it down and store it safely.** If you lose it, your vault is gone forever. There is no password reset.
4. Confirm the seed phrase to unlock your vault

Your seed phrase generates both your encryption key (for securing notes) and your Solana wallet (for marketplace transactions).

### Option B: Phantom Wallet

If you already have a Solana wallet via the Phantom browser extension:

1. Click **Connect with Phantom** on the welcome screen
2. Approve the connection in Phantom
3. Sign the key derivation message (this does NOT spend SOL — it generates your encryption key)
4. Your vault is now linked to your Phantom wallet

**Note:** Your Phantom wallet must be a full wallet (not view-only). You'll need to approve two prompts: one to connect, one to sign the key derivation message.

## Writing Notes

- Click **New Note** in the sidebar (or press **⌘N**)
- Write in **Markdown** — ChainNotes supports GitHub Flavored Markdown including headings, lists, code blocks, and tables
- Switch between **Markdown** and **Rich Text** mode using the MD/Rich pill in the toolbar — tables, formatting, and `[[wikilinks]]` survive the round-trip
- Use the **Edit / Split / Preview** view toggle to see rendered markdown live
- Notes auto-save as you type. The status bar shows `Saving…` → `Saved`

### Insert images

Two ways:
- **Paste** any image directly into the editor (⌘V) — works in both Markdown and Rich Text modes
- Click the **image button** in the toolbar to insert from your clipboard

Images are stored as encrypted attachments in your vault. The markdown reference is a short `![image](zkp-attach:<id>)` instead of a long base64 blob, so notes stay clean.

### Wikilinks

Type `[[Note Title]]` to link to another note. The editor shows an autocomplete dropdown as you type. In the rendered preview, hover any wikilink for a 280ms preview popover with the target's title, tags, and first 400 characters. Click to jump.

The **Backlinks** panel below the editor shows every note that links to the current one, plus every outgoing link.

## Organizing

- **Folders** — click the folder icon in the sidebar to create one. Drag notes between folders. Folders can be nested. Right-click for rename / delete / new sub-folder.
- **Tags** — add tags inside a note (Enter or comma to add, Backspace to remove). Switch the sidebar to **Tags** view (pill at top) to browse all notes grouped by tag.
- **Multi-select export** — click **Select** at the top of the sidebar, check several notes, then **Export .md** to download them all as a single `.zip` of markdown files.

## Tabs

Open multiple notes at once. Each appears as a tab above the editor. Drag to reorder. Middle-click or press **⌘W** to close. Press **⌘⇧T** to reopen the last closed tab. **⌘1**…**⌘9** jumps to a tab by index.

## Find in Note

Press **⌘F** while editing to open the find overlay. All matches highlight yellow; the active match is orange with a ring. Press **Enter** to cycle forward, **Shift+Enter** backward, **Esc** to close.

## Focus Mode

Press **⌘.** (or click **Mode ▾ → Focus**) to collapse the sidebar, status bar, and tabs. Just you and the editor. Press **Esc** or **⌘.** again to restore.

**Typewriter mode** (⌥⌘T) keeps your caret centered as you scroll.

## Quick Capture

Press **⌘⇧N** anywhere to dump a thought. A small modal appears, you type, **⌘⏎** saves it as a new note. No need to navigate.

## Command Palette

Press **⌘K** to open a unified launcher. Type to search notes by title or tag. Lists actions: New note, Quick capture, Prove on Solana, Sync vault, Toggle focus, Show shortcuts. Arrow keys navigate, Enter runs.

## Note History

Click the **clock icon** in the editor toolbar to open the History panel. ChainNotes auto-saves a revision every 10 seconds while you edit, keeping the last 50 per note. View any revision inline, restore with confirmation. History stays on your device — never synced.

## Settings

Press **⌘⇧,** to open settings. Configure:
- Theme (follow system / dark / light)
- Auto-sync delay
- Network info (Solana cluster, your wallet address)
- Export vault (encrypted JSON or all notes as `.md`)
- Lock vault

## On-Chain Proof

Click **Prove on Solana ↗** in the editor to register a SHA-256 hash of your note on the blockchain. The button progresses: `Prove on Solana ↗` → `Waiting for Phantom…` → `On-chain ✓`. Anyone can verify the proof on a Solana explorer; nobody can fake it.

## Your Wallet

The wallet bar at the top of the editor (desktop only) shows your Solana address, SOL balance, and Send/Receive buttons. On test networks the **Faucet** button gives you free test SOL.

## Mobile

ChainNotes works on phone browsers. The wallet bar and the Send/Sell buttons hide automatically to keep the interface clean. The sidebar opens as an overlay via the hamburger button. Swipe in the note list to scroll.

## Locking Your Vault

Click **Lock** in the sidebar (or **Settings → Lock vault**) to clear all data from memory. You'll need your seed phrase (or Phantom wallet) to unlock again.

## Backup & Restore

- **Export:** Settings → Export vault — downloads an encrypted JSON file
- **Import:** Sidebar → Import — restores from a previously exported file

Your backup is encrypted with your key. Without your seed phrase, the backup is unreadable.

## Keyboard Shortcuts

Press **⌘/** anytime to see this list inside the app.

| Shortcut | Action |
|---|---|
| **⌘K** | Command palette |
| **⌘/** | Show all shortcuts |
| **⌘⇧N** | Quick capture |
| **⌘N** | New note |
| **⌘F** | Find in note |
| **⌘.** | Focus mode |
| **⌥⌘T** | Typewriter mode |
| **⌘B** | Toggle sidebar |
| **⌘⇧G** | Toggle knowledge graph |
| **⌘⇧,** | Settings |
| **⌘⏎** (in editor) | Prove on Solana |
| **⌘⇧S** | Sync vault now |
| **⌘W** | Close active tab |
| **⌘⇧T** | Reopen closed tab |
| **⌘1**…**⌘9** | Jump to tab |
| **`[[`** + type | Wikilink autocomplete |
