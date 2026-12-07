From: Daniel
Type: write
Files: needs-ahmed.md

Task: add a "Temporal Cloud" entry to the service list on amsshk.com/keys so Ahmed can pick it and save the key himself.

Findings so far:
- https://amsshk.com/keys redirects to /?next=/keys (sign-in wall). I could not read the page content, so I have no evidence of the current list.
- The code for amsshk.com is not in any repo I can read (github_repos list has no amsshk site repo). I have no tool to edit the site, so I have not changed it.

Requested change (for whoever owns the amsshk.com source):
- Add a service entry: name "Temporal Cloud", a namespace field (plain text), a region field (plain text), and one secret field for the API key (stored by the existing keys store, masked, never echoed back).
- Do not log or display the saved value. Do not add any default or example key.

Evidence needed back: the deployed page showing the "Temporal Cloud" entry, with no secret values.

Security note: decision #651 and #532 apply. Ahmed must not paste Temporal keys in chat. The earlier pasted keys must be rotated by Ahmed.
