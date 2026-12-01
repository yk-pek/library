# Alternet Library

A library the community stocks itself. Anyone with a wallet can add a reading they think is worth other people's time. Readings are kept in full, on shelves by topic, each with a note from whoever shelved it. Plain server-rendered HTML with a reading-room look: a green masthead, spine labels for the shelves, Public Sans for signage and Newsreader for text. Both fonts are served from `public/fonts` (SIL Open Font License, see `public/fonts/LICENSE.txt`).

## What it does

- **Readings:** title, author, year, shelf, tags, an optional link to the original, the contributor's "why read this" note, and the full text. The text is plain text with a small subset of Markdown: headings, quotations, lists, rules, italic, bold, fenced blocks that keep line breaks, and bare `https://` links. Everything is escaped first; no HTML or pictures.
- **Import:** on the contribute page a signed-in contributor can start from a web address or a PDF (up to 15 MB). The library pulls out the text, turns it into the markup above and fills in the form (title, author, year, source link, text) for the contributor to check before shelving. The page or file is not kept. Links must be public web pages; redirects are re-checked and there are size and time limits.
- **Scanned PDFs:** an uploaded PDF with no text layer (pictures of pages) cannot be converted, so the PDF itself is stored in Postgres and attached to the reading. Its page shows an "Open the PDF" button; the text box becomes optional and can hold a description or transcript. An upload not shelved within a day is cleared. The text of a scan is not searchable.
- **Founding collection:** twelve public-domain and openly licensed texts in `seed/` are shelved automatically the first time the app starts with a librarian set (sources and rights in `seed/SOURCES.md`).
- **Long texts:** a reading can be up to 2,500,000 characters, enough for a whole book. A reading with four or more headings gets a collapsible contents list with links to each section.
- **Restricted section:** a shelf can be marked restricted (the `Restricted` shelf is, from the start). A restricted shelf and every reading on it can be opened only by someone logged in with AlterEgo; a wallet sign-in alone does not count, even for a librarian. To everyone else those readings do not appear in any list, search or contributor page, and their addresses answer exactly like a reading that does not exist. Librarians mark shelves restricted on the desk; only a librarian logged in with AlterEgo can open a restricted shelf to everyone.
- **Open shelf:** a reading is public the moment it is added. The contributor can edit it or take it down. Contributors tick a box to confirm the text is theirs, in the public domain, or licensed for sharing.
- **Shelves and tags:** every reading sits on one shelf and can carry up to five tags. Shelves, tags and contributors each have a page, sortable by newest or most recommended.
- **Recommend:** one wallet, one recommendation per reading. It can be withdrawn.
- **Comments:** a flat thread under each reading. A comment can be removed by its author or a librarian.
- **Search:** title, author, note, tags and the text itself.
- **Librarians' desk (`/desk`):** only wallets on the librarian list can reach it. Librarians can edit or take down any reading, remove any comment, put a removed reading back or delete it for good, manage shelves, and add or remove other librarians. A removed reading stays visible to librarians only.

## Stack

- Node.js + Express 5, no build step
- PostgreSQL (tables are created on startup)
- Wallet sign-in: one-time message with a nonce, signed with `personal_sign`, checked with `ethers.verifyMessage`, then a `__Host-library` session cookie (Secure, HttpOnly, SameSite=Lax). The library never asks a wallet to send anything.

## Configuration

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Postgres connection URL (required) |
| `INITIAL_LIBRARIAN` | Wallet address of the first librarian. Used only while the librarian list is empty. |
| `NETWORK_LABEL` | Shown in the banner. Defaults to `testnet`. |
| `CHAIN_ID` | Chain ID written into the sign-in message. Defaults to `1`. |

## Run

```sh
npm install
DATABASE_URL=postgres://user:pass@localhost/library INITIAL_LIBRARIAN=0x... PORT=3000 npm start
npm test   # checks the text renderer and the importer
```

## Deploy on SILOS

Node.js silo built from this repo, with `DATABASE_URL={{library-db.url}}` pointing at a Postgres silo named `library-db`.


## Log in with AlterEgo

Members can log in with AlterEgo (the Alternet's official identity) as well as with a wallet. It is on when these are set:

| Variable | |
|---|---|
| `ALTEREGO_CLIENT_ID` | `alternet-library` |
| `ALTEREGO_CLIENT_SECRET` | secret; the same value AlterEgo holds in `LIBRARY_CLIENT_SECRET` |
| `ALTEREGO_INTERNAL_URL` | `http://alterego:3000` (server-to-server on SILOS) |
| `PUBLIC_URL` | `https://library.silos.alternet.sh` |

Someone who logs in with AlterEgo appears as `member` + the start of the ID AlterEgo gives the Library (`ae:…`), not as a wallet. Their readings, recommendations and comments are kept under that ID. A librarian can be added by wallet or by that ID (shown on their contributions page). `alterego-express.mjs` is the AlterEgo package, copied in.
