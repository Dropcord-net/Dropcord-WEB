# Dropcord-WEB

Statický web projektu [Dropcord](https://github.com/Dropcord-net/Dropcord), hostovaný na GitHub Pages.

- **Web:** https://www.dropcord.net (adresa `dropcord.net` na něj přesměruje)
- **Dřívější adresa:** `dropcord.localinference.eu`, vede na stejné stránky tady

## Úpravy

- Každé nahrání do větve `main` web hned vystaví, postup je v `.github/workflows/pages.yml`.
- Web je čisté HTML a CSS, jen úvodní stránka má malý skript `site.js`. Z cizí adresy se načítá jen měření návštěvnosti Umami (`navstevnost.pikapod.net`). Vkládá ho sestavení webu, místní náhled se nepočítá a část adresy za `#` se neposílá.
- **Stránky HTML, `sitemap.xml` a `robots.txt` neupravujte ručně.** Vytváří je `web/build.mjs` ve vývojovém repozitáři, příští sestavení by změny přepsalo. Ručně se upravuje jen `style.css`, `site.js` a `img`.
