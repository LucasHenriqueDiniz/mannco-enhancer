# Mannco Enhancer

<img src=".github/item-page.webp" alt="An item page of Mannco.store with the extension: buy orders with the estimated profit of each price, and quick buttons to order" width="100%" />

A Chrome extension for people who trade on [Mannco.store](https://mannco.store). It shows the numbers the site leaves out and cuts the repeated clicks. **It never buys, sells or lists anything by itself:** every action still needs your click.

- **Item page:** the profit of each buy order, the price on Steam and backpack.tf beside it, and a warning before an order that would lose money
- **Item list:** columns for float, killstreaker, sheen, spells and stickers, with a search by them
- **Inventory:** undercut the lowest listing in one click, update many prices from the keyboard, and see which items are painted
- **The rest of the site:** no global alert, breadcrumbs, banner or trackers

Each feature has its switch in the window of the extension:

<img src=".github/popup.webp" alt="The window of the extension, with tabs for general, items, inventory, giveaways, profile and auctions" width="300" />

It collects nothing. The prices come straight from Steam and backpack.tf, and only when you turn them on: [privacy policy](PRIVACY_POLICY.md).

## Installing it

It is not in the Chrome Web Store. With Node installed:

```bash
git clone https://github.com/LucasHenriqueDiniz/mannco-enhancer.git
cd mannco-enhancer
npm install
npm run build
```

Then open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the folder.

## Changing it

A new switch goes in `src/lib/options-config.ts`, and its text in every file of `locales/`. Before a pull request, `npm run typecheck` and `npm run build` have to pass. [AGENTS.md](AGENTS.md) has the rest.

This extension has no connection with Mannco.store or Valve.

## License

[MIT](LICENSE)
