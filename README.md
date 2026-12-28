# nzvibe-universal

Throne remote routing profile (nzvibe-universal), auto-updated from this repository.

## Use in Throne

1. Open routing settings, Route tab.
2. New -> Remote profile.
3. Paste the raw URL:

   `https://raw.githubusercontent.com/n3vzery/nzvibe-universal/main/throne-route-v3.txt`

4. Enable Auto update and save.
5. For scheduled updates, also enable Subscription auto update and Auto update remote profiles in Throne settings.

## Files

- `throne-route-v3.txt` - the profile Throne fetches (`throne://route/...`).
- `throne-route-v2.txt` - the same profile at the previous path.
- `throne-route.txt` - the same profile at the original path.
- `throne-route.json` - the same profile decoded, for reading and editing.

## Editing

Edit `throne-route.json`, re-encode it into `throne-route.txt`, `throne-route-v2.txt` and `throne-route-v3.txt`, push, then press Update in Throne. The remote profile itself is not editable inside Throne while Auto update is on.

Only routing rules live here. Server names in the rules must match the names in your own subscriptions; no subscription links or keys are stored in this repository.

## Servers

The outbound names in this profile come from a BlackToys subscription: [BlackToysRobot on Telegram](https://t.me/BlackToysRobot?start=ref_u9RNVA47XY).
