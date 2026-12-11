# Greg Likes Rice & Chicken 🍚🐔

**A World Atlas of the Planet's Favorite Pairing** — an open-source cookbook and
website of iconic chicken-and-rice dishes from around the world, built with
[Quarto](https://quarto.org).

It's two things at once:

- a **browsable website** (the rendered Quarto book), and
- a downloadable **book** in PDF and EPUB, from the same source.

## The dishes

| Dish | Home | Technique |
|---|---|---|
| Hainanese Chicken Rice | 🇸🇬 Singapore | Poach & serve |
| Cơm Gà | 🇻🇳 Vietnam | Turmeric rice, chicken over |
| Oyakodon | 🇯🇵 Japan | Simmer over rice |
| Arroz Caldo | 🇵🇭 Philippines | Congee / porridge |
| Khao Man Gai | 🇹🇭 Thailand (Portland-famous) | Poach & serve + sauce |
| Nasi Goreng | 🇮🇩 Indonesia | Stir-fried rice |
| Guam Coconut Chicken Adobo | 🇬🇺 Guam & the Marianas | Vinegar braise over rice |
| Hyderabadi Chicken Biryani | 🇮🇳 India | Layered *dum* pilaf |
| Zereshk Polo ba Morgh | 🇮🇷 Iran | Steamed pilaf + tahdig |
| Chicken Kabsa | 🇸🇦 Saudi Arabia | One-pot pilaf |
| Jollof Rice | 🇳🇬 West Africa | One-pot pilaf |
| Arroz con Pollo | 🇪🇸 Spain / Latin America | One-pot pilaf |
| Arroz con Pollo Norteño | 🇲🇽 Northern Mexico | One-pot *arroz rojo* |
| Arroz con Pollo a la Peruana | 🇵🇪 Peru | Green *arroz verde* |
| Chicken Jambalaya | 🇺🇸 Louisiana, USA | One-pot Creole/Cajun |
| Trinidad Pelau | 🇹🇹 Trinidad & Tobago | Caramelized one-pot |
| Jamaican Curry Chicken over Rice & Peas | 🇯🇲 Jamaica | Curry over coconut rice |
| Greg's Crowd-Pleaser Baked Chicken & Rice | 🏠 The author's kitchen | One-dish oven bake |

Plus **Foundations** chapters (why the pairing works, Rice 101, and a cook's
toolkit of shared techniques) and a **From the Author's Kitchen** capstone.

## Build it yourself

You need [Quarto](https://quarto.org/docs/get-started/) installed.

```bash
# live preview with hot reload (opens in your browser)
quarto preview

# render the website + PDF + EPUB into _book/
quarto render

# render just the website
quarto render --to html
```

> **PDF note:** the PDF format needs a LaTeX toolchain. The easiest route is
> `quarto install tinytex` (a self-contained, no-sudo LaTeX install).

The rendered site lands in `_book/`.

## Project layout

```
_quarto.yml            # book config: chapters, formats, theme
index.qmd              # the landing / welcome page
chapters/              # one .qmd per chapter (foundations + 10 dishes)
assets/                # SCSS themes, cover + favicon (SVG)
references.bib         # sources for the histories
references.qmd         # bibliography + further reading
.github/workflows/     # auto-deploy to GitHub Pages
```

## Contributing

Corrections, regional variations, and whole new dishes are all welcome — see
[chapters/contributing.qmd](chapters/contributing.qmd). The short version: copy an
existing chapter, follow the recipe format, register it in `_quarto.yml`, and open
a pull request.

## Acknowledgments

- **Rebecca Greenwood** — for the idea and the inspiration behind this book. More of
  her own recipes are on the way.
- The mockumentary [***Juan Likes Rice and Chicken***](https://www.youtube.com/watch?v=Fo0sN872oH0)
  — an inspiration for the project, and the affectionate nod behind the title.

## License

- **Content** (text, recipes, images): [CC BY-SA 4.0](LICENSE-CONTENT)
- **Code** (SCSS, config, workflows): [MIT](LICENSE-CODE)
