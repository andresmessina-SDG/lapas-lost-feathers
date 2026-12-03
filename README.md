# Lapa's Lost Feathers

A study game for Global Studies 6: the stories of Spanish and French in sixteen
stops, with four extra games. Live at
<https://andresmessina-sdg.github.io/lapas-lost-feathers/>.

## Updating the game

If `index.html` is replaced with a new version, run:

```bash
python3 tools/localize.py
```

It swaps the Google Fonts link for `fonts/fonts.css` and downloads any font the
new page needs into `fonts/`. Players' browsers then load the game entirely from
this site. Commit `index.html` with anything new in `fonts/`.
