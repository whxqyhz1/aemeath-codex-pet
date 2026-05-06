# Aemeath Codex Pet

Unofficial Codex desktop pet inspired by Aemeath from Wuthering Waves.

## Install

Create a pet folder and copy the resource files into it:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\pets\aemeath"
Copy-Item -Force ".\pet.json", ".\spritesheet.webp" "$env:USERPROFILE\.codex\pets\aemeath\"
```

The final layout should be:

```text
C:\Users\<you>\.codex\pets\aemeath\pet.json
C:\Users\<you>\.codex\pets\aemeath\spritesheet.webp
```

Then enable the pet from Codex settings.

## Files

- `pet.json`: Codex pet manifest
- `spritesheet.webp`: animated pet atlas
- `contact-sheet.png`: QA preview of all animation rows

## Notes

This is a fan-made, generated sprite resource for personal Codex customization. Wuthering Waves and Aemeath belong to their respective rights holders. This repository is not affiliated with or endorsed by Kuro Games.
