<p align="center">
  <a href="https://die-zukunft.ch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
      <img alt="avenir: das Zola-Theme von die-zukunft.ch" src=".github/assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

Das Zola-Theme von [die-zukunft.ch](https://die-zukunft.ch) und [the-future.world](https://the-future.world).

- **Aussehen:** ein keramikfarbener Grund mit anthrazitfarbener Schrift, hinter jeder Seite ein durchgehendes Schweizerkreuz als 3D-Drahtgitter, Abschnitte mit Hex-Adressen und Layouts mit feinen Linien.
- **Marke:** der Verlauf «Alpenglühen» (Rosé `#f43f5e` → Magenta `#c026d3` → Violett `#6d28d9` → Indigo `#4338ca`), einmal definiert als `--brand-*`-Variablen in `sass/_theme.scss`.
- **Funktionen:** Pins (Leserinnen und Leser merken sich Abschnitte, gespeichert nur auf ihrem Gerät), eine Startseite in Schichten, ein adressierbares Manifest (`manifest.html`), eine Vision als Stapel (`vision.html`) und ein Kolophon, das das Seitengewicht live misst.
- **Kein Build-Schritt:** reines JavaScript in `templates/base.html`, selbst gehostete Schriften und eine strikte Same-Origin-CSP.

Die Markenquellen (Icon-Generator, OG- und GitHub-Bilder) liegen in [zukunft-ch/assets](https://github.com/zukunft-ch/assets).
