# comando

```
( installer=$(mktemp "${TMPDIR:-/tmp}/machine-setup.XXXXXXXX") || exit 1; trap 'rm -f "$installer"' EXIT; curl -fsSL "https://raw.githubusercontent.com/octobooth/machine-setup/main/bootstrap.sh" -o "$installer" && bash "$installer" --ref main )
```
