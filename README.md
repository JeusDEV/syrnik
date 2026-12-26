# 🥞 Syrnik Tvorojnii
<!-- GIF -->
### **`ASCII syrnik by JeusDEV`**<br>
Python 3.9+, no dependencies.<br><br>
Don't forget to try manual mode (-m | --manual)<br><br>
A point-based 3D renderer featuring procedural texturing, Z-buffering, and Blinn-Phong lighting, outputting frames to an ANSI terminal using 24-bit TrueColor or automatic 256-color SGR sequences. Classic 3D graphics pipeline condensed to a point-per-character.<br><br>
Run in a terminal with ANSI color support.<br>
Works on Windows, macOS, and Linux.<br>
Oversized models fit the window.<br>
Ctrl+C exits cleanly.

# 🔽 Setup
**See `TAGS` for stable releases!**<br>
Clone repository:
```
git clone https://github.com/JeusDEV/syrnik.git
```
OR single script:
```
curl -O https://raw.githubusercontent.com/JeusDEV/syrnik/refs/heads/master/syrnik.py
```

# 🍴 Usage
```
python syrnik.py
  # default rotation, ASCII shading

python syrnik.py -p -m -r
  # pixel mode, interactive, reversed movement

python syrnik.py -sc 2 -sp 90 -bg -r
  # big and fast, no background, reversed rotation

python syrnik.py -sy ".:#@" -f 60 -u
  # custom ramp, 60 fps, auto rebuild

python syrnik.py -c256
  # force 256-color palette for legacy/mobile terminals

python syrnik.py -h
  # show help menu
```

# 💠 OTHER
⚠ **WARN**:<br>
Please enable (-u | --update-build) to rebuild the model on window resize; useful for long sessions, costs a short rebuild pause.
<br>If it's lagging on window resize check this flag enabled or not.

---
ℹ **DETAILS**:<br>
If (-p | --pixel) is enabled, custom ramp (-sy | --symbols) has no effect.

If (-m | --manual) is enabled, (-r | --reverse) flips the arrow controls.

Manual mode (-m) requires an interactive terminal on stdin.

256-color palette (-c256 | --color-256) activates automatically on terminals without TrueColor support, or can be forced manually.

---
🤞 **CREDITS**:<br>
Pchelka TV - baseline support<br>
mcKisco - ideas & mastermind<br>
UTK Initiative (cheri, cbkzly) - fellas<br>
