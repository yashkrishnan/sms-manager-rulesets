# SMS Manager — parsing rule updates

Signed parsing-rule files that the SMS Manager Android app downloads over the air.
Served via GitHub Pages:

- `https://yashkrishnan.github.io/sms-manager-rulesets/rulesets/seed_in.json`
- `https://yashkrishnan.github.io/sms-manager-rulesets/rulesets/seed_in.json.sig`

The app installs a file only if its ECDSA P-256 signature verifies against the public key built
into the app **and** its `version` is higher than what the device already has. Editing a file here
without re-signing it just gets it rejected.

To publish: edit rules in the app repo, bump `version`, sign with `tools/ruleset-sign.sh sign`,
then commit **both** files here in the same commit.

These are regex rules for categorizing SMS. They contain no user data — parsing happens on-device.
