# nzvibe-universal

[Русский](README.md) | English

Throne remote routing profile (nzvibe-universal), auto-updated from this repository.

## Use in Throne

1. Open routing settings, Route tab.
2. New -> Remote profile.
3. Paste the raw URL:


```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/main/main.txt
```

4. Enable Auto update and save.
5. For scheduled updates, also enable Subscription auto update and Auto update remote profiles in Throne settings.

## Variants

Three branches, same rule presets, different outbounds and update pace. Each branch serves its profile as `main.txt`:

- **nzVibe Universal Custom** (branch `custom`) - no countries specified: every non-direct rule points at the generic `proxy` outbound, set your own servers per rule. This variant does not change.

```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/custom/main.txt
```
- **nzVibe Universal Stable** (branch `stable`) - our tested setup with countries filled in. Updated only when a Regular change has proven itself.

```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/stable/main.txt
```
- **nzVibe Universal Regular** (branch `regular`) - our setup, updated regularly; changes land here first and move to Stable once they work well.

```
https://raw.githubusercontent.com/n3vzery/nzvibe-universal/regular/main.txt
```

## Files

- `main.txt` - the profile Throne fetches (`throne://route/...`).
- `throne-route.json` - the same profile decoded, for reading and editing.

## Editing

Edit `throne-route.json`, re-encode it into `main.txt`, push, then press Update in Throne. The remote profile itself is not editable inside Throne while Auto update is on.

Only routing rules live here. Server names in the rules must match the names in your own subscriptions; no subscription links or keys are stored in this repository.

## Contributing

Have a BlackToys subscription and routing ideas? See [CONTRIBUTING.en.md](CONTRIBUTING.en.md).

## Servers

The outbound names in this profile come from a BlackToys subscription: [BlackToysRobot on Telegram](https://t.me/BlackToysRobot?start=ref_u9RNVA47XY).
