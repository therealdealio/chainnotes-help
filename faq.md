# Frequently Asked Questions

## General

### What is ChainNotes?
ChainNotes is a privacy-first note-taking app that encrypts your notes end-to-end and anchors them on the Solana blockchain. It combines a markdown editor, a Solana wallet, and a peer-to-peer marketplace for selling knowledge assets.

### Is ChainNotes free?
The core note-taking and encryption features are free. The marketplace charges a 2% fee on sales, which is handled automatically by the on-chain smart contract.

### Is ChainNotes open source?
ChainNotes is proprietary software. The smart contract source, developer documentation, and help guides are publicly available for transparency.

## Vault & Security

### What happens if I lose my seed phrase?
Your vault is gone. There is no password reset, no recovery email, no support ticket. ChainNotes is designed so that only you can access your notes. Write your seed phrase down and store it somewhere safe.

### Can ChainNotes read my notes?
No. All encryption and decryption happens on your device. The server only stores encrypted data. Even the ChainNotes team cannot read your notes.

### What encryption does ChainNotes use?
XChaCha20-Poly1305 via libsodium for note encryption. 256-bit keys derived from your seed phrase or Phantom wallet signature using HKDF.

### Is my data backed up?
Yes. Your encrypted vault is automatically synced to cloud storage. You can also export a backup file manually. Both are encrypted — useless without your seed phrase.

## Editor

### How do I see all keyboard shortcuts?
Press **⌘/** anywhere in the app. The cheat sheet groups every shortcut by Navigation, Tabs, View, Editor, and Proofs & Sync.

### How do I link between notes?
Type `[[` in any note. As you type the target name, an autocomplete dropdown shows matching note titles. Press Enter or Tab to insert. Hover any rendered wikilink in the preview to see the target's first 400 characters; click to jump to it.

### Can I see what links to a note?
Yes. The Backlinks panel below the editor shows every note that references the current one (via `[[wikilink]]`), plus every outgoing link.

### How do I undo a change from yesterday?
Click the clock icon in the editor toolbar. ChainNotes auto-saves a revision every 10 seconds while you edit, keeping the last 50 per note. View any revision inline, restore with one click.

### How do I paste an image?
Just press ⌘V in the editor with an image in your clipboard, or click the image button in the toolbar. ChainNotes saves the image as an encrypted attachment in your vault and inserts a short reference (`zkp-attach:<id>`) into the markdown — your note body stays clean instead of getting filled with a long base64 string.

### Why does my note say `zkp-attach:` instead of showing the image?
That's the markdown reference to an encrypted image attachment in your vault. In the preview pane, ChainNotes resolves it and shows the actual image. The short reference keeps your markdown readable.

### Do tables survive switching between Markdown and Rich Text mode?
Yes. ChainNotes preserves GFM pipe-table syntax round-trip. You can edit in either mode and the formatting stays intact when you switch back.

### What does Focus Mode do?
Press ⌘. to collapse the sidebar, status bar, and tabs — just you and the editor. Press Esc or ⌘. again to restore. Use Mode ▾ in the toolbar if you forget the shortcut.

### How do I export multiple notes at once?
Click **Select** at the top of the sidebar. Check the notes you want (Cmd-click or Shift-click for ranges). The action bar lets you Export .md (downloads a zip of markdown files) or Delete in bulk.

### Can I open multiple notes side by side?
Open several notes — each becomes a tab above the editor. Drag tabs to reorder. Middle-click or ⌘W closes. ⌘⇧T reopens the last closed tab. ⌘1…⌘9 jumps by index.

## Wallet

### Do I need SOL to use ChainNotes?
You need a small amount of SOL for on-chain operations (writing vault hashes, marketplace transactions). On test networks, use the Faucet button to get free test SOL.

### Can I use my Phantom wallet?
Yes. Click "Connect with Phantom" on the welcome screen. You'll need to sign a message to derive your encryption key (no SOL spent). Your Phantom wallet handles transaction signing.

### Why does Phantom ask me to sign a message?
ChainNotes uses a deterministic message signature to derive your encryption key. Since Ed25519 signatures are deterministic, the same wallet always produces the same key. This is not a transaction — no SOL is spent.

## Marketplace

### Can I resell a note I bought?
No. Purchased notes are tagged and the Sell button is disabled. Additionally, if you copy the content into a new note and try to list it, the similarity detection system will block it.

### What are the sale types?
- **Copies:** Unlimited copies, you keep the original
- **Original:** One-time transfer, note removed from your vault
- **Auction:** Timed bidding, highest bidder wins

### How does the auction work?
Set a starting bid, optional reserve price, and duration (1h to 7 days). Bidding doesn't lock SOL — the winner pays when the auction ends by clicking "Pay & Claim Note."

### What's the marketplace fee?
2% of every sale, deducted automatically by the on-chain smart contract. The buyer pays the full price; the contract splits 98% to the seller and 2% to the ChainNotes treasury.

### How does content preview work?
When listing a note, you choose how much buyers see before purchasing:
- **Masked:** Redacted structure showing headings, lists, and paragraph shapes without actual text
- **Partial:** First N characters shown (you control how much via a slider)
- **Full:** Entire note visible before purchase

### Do I have to prove a note before selling it?
Yes. Clicking Sell on an unproved note auto-runs the Solana proof first, then opens the listing modal. If you reject the Phantom signature, the listing is cancelled.

### What stops someone from copying my content?
Two layers of protection:
1. **Purchase tagging:** Notes bought from the marketplace cannot be relisted
2. **Similarity detection:** When creating a listing, the server compares content against all existing listings using trigram-based similarity. Anything 70%+ similar to another seller's listing is blocked.

## Mobile

### Can I use ChainNotes on my phone?
Yes. ChainNotes is a responsive web app that works in mobile browsers. The wallet bar and Send/Sell buttons hide automatically to keep the interface clean. Open the sidebar via the hamburger button.

### Why don't I see my SOL balance on mobile?
The wallet bar is desktop-only to reduce mobile clutter. Open Settings (⌘⇧, on a Bluetooth keyboard, or via the command palette) to see your wallet address.

## Blockchain

### What gets stored on the blockchain?
Only a SHA-256 hash of your encrypted vault, plus metadata (note count, timestamp, owner address). Your actual note content is never on-chain.

### Which blockchain does ChainNotes use?
Solana. The smart contract is built with the Anchor framework.

### Can I verify my vault hash on-chain?
Yes. Your vault's PDA (Program Derived Address) is deterministic based on your wallet address. You can look it up on any Solana explorer using the program ID `Ad67RwgTaeh77UQ5oZXAwt3fTvg3u5oNxNfcc3tGJLbc` (devnet).

### What does "Prove on Solana" actually do?
It registers a SHA-256 hash of your note's content (title + body) on the Solana blockchain via the ChainNotes smart contract. Anyone with the original content can verify the hash matches and check the on-chain timestamp — proving you wrote it at that time. Your content never leaves your device.
