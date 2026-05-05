# ZornStore-CasaOS

Custom CasaOS app store by [@sebastianov92](https://github.com/sebastianov92).

## Add this store to CasaOS

1. Open CasaOS → **App Store**
2. Click the dropdown next to the search bar → **Add App Source**
3. Paste this URL:

   ```
   https://github.com/sebastianov92/ZornStore-CasaOS/archive/refs/heads/main.zip
   ```

4. Click **Add** → apps will appear under the **Zorn** source.

## Apps

| App | Description |
|-----|-------------|
| [Suwayomi-Enhanced](./Apps/Suwayomi-Enhanced) | Self-hosted manga server (Suwayomi fork) with Kindle delivery, OPDS extras, metadata override, AniList recs, Telegram push. |

## Repo structure

```
ZornStore-CasaOS/
├── category-list.json
├── featured-apps.json
├── recommend-list.json
└── Apps/
    └── <AppName>/
        ├── docker-compose.yml
        ├── icon.png
        ├── thumbnail.png
        └── screenshot-1.png
```

## Adding a new app

1. Create `Apps/<AppName>/` folder
2. Add `docker-compose.yml` with `x-casaos` metadata block
3. Add `icon.png` (256x256), `thumbnail.png` (~400x400), screenshots (16:9)
4. Update `recommend-list.json` / `featured-apps.json` if desired
5. Commit & push — users re-sync the store from CasaOS to pull updates

## License

MIT
