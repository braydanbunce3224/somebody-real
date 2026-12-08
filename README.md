# Somebody Real

An interactive catfish-investigation game from SpecMagic Games. Read the email, video call the hopeful, fly out, dig through the evidence overnight, and find out who's really on the other end. Every episode is generated fresh.

- **Play a season:** five episodes and a finale.
- **Unlimited mode:** endless cases until the network cancels you.

## How it's built

The whole game is one file, `index.html` (HTML, CSS and JavaScript, no build step and no server). Progress is saved in the player's browser.

## Hosting (GitHub Pages)

1. Repo **Settings → Pages**.
2. **Source:** "Deploy from a branch". **Branch:** `main`, folder `/ (root)`. Save.
3. After a minute the game is live at `https://braydanbunce3224.github.io/somebody-real/`.

### Custom domain (optional)

1. Buy the domain (for example at GoDaddy).
2. In GoDaddy DNS, add a `CNAME` record: name `www`, value `braydanbunce3224.github.io`.
3. For the bare domain (no `www`), add four `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`.
4. Back in **Settings → Pages**, type the domain under **Custom domain**, save, and tick **Enforce HTTPS** once it's available (can take up to a day).

## Updating the game

Replace `index.html` with the new version and commit to `main`. Pages redeploys automatically.
