# comando

```
( installer=$(mktemp "${TMPDIR:-/tmp}/machine-setup.XXXXXXXX") || exit 1; trap 'rm -f "$installer"' EXIT; curl -fsSL "https://raw.githubusercontent.com/octobooth/machine-setup/main/bootstrap.sh" -o "$installer" && bash "$installer" --ref main )
```
<img width="1072" height="605" alt="image (2)" src="https://github.com/user-attachments/assets/ffdd16a6-e775-4562-8528-e6285e090595" />
