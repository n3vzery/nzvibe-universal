# Contributing

[Русский](CONTRIBUTING.md) | English

If you also have a BlackToys subscription, you can propose your own routing ideas and changes: new rules, new servers and countries for existing rules, domain and process fixes.

## Where to contribute

- Ideas without ready code: open an Issue and describe which site or app should go through which country, and why.
- Ready changes: open a Pull Request against the `regular` branch. Changes land in Regular first and move to Stable once proven.
- Direct changes to the `stable` branch are not accepted.
- The `custom` branch does not update: it holds presets without countries, everyone sets their own servers.

## Rules for changes

- Server (outbound) names must match the names in the BlackToys subscription character for character, including the flag and suffixes, otherwise the rule will not work for others.
- Do not put keys, subscription links, or personal data in the repository. Routing rules only.
- Every rule needs a condition: domains, a process, or a rule_set. A rule without conditions applies to all traffic and will not be accepted.
- Edit `throne-route.json` and re-encode it into `main.txt` (the string `throne://route/` + Base64URL of the JSON without spaces, keys sorted), both files must match.
- Before the Pull Request, test the profile in Throne: it loads without warnings and the rules work as intended.
- In the Pull Request description, say what you added or changed and why.

## Servers

The outbound names in this profile come from a BlackToys subscription: [BlackToysRobot on Telegram](https://t.me/BlackToysRobot?start=ref_u9RNVA47XY).
