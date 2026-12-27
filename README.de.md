# Sandklang

[English](README.md) · **Deutsch**

Eine Demo von Hans Schnorrenberger, geschrieben in
[Drachenhauch](https://github.com/HasoSchno70/Drachenhauch): viereinhalb
Minuten Techno, der um den Kopf wandert. Drei Stimmen kreisen um den Hörer, und
die drei Lichter im Bild sind genau dort, wo man sie hört. Wer hinter einem
ist, ist nicht zu sehen, aber zu hören. Jeder Ton und jedes Bild wird
gerechnet: Im Programm steckt keine Aufnahme und keine Bilddatei.

**▶ Im Browser ansehen: https://hasoschno70.github.io/Sandklang/**

**Kopfhörer aufsetzen** und einmal klicken (Browser spielen Ton erst nach
einem Klick), ⛶ für Vollbild. Beim ersten Mal lädt die Seite etwa 20 MB.

![Sandkörner auf einer schwingenden Platte](bilder/04_platte.jpg)

## Die Reise

| | |
|---|---|
| ![Dünen](bilder/01_duenen.jpg) | ![Die Schlucht](bilder/02_schlucht.jpg) |
| **Dünen** in der Abendsonne -- Wind, und die Stimmen einzeln | **Die Schlucht** -- Bass und Schlagzeug setzen ein |
| ![Das Uhrwerk](bilder/03_uhrwerk.jpg) | ![Die Platte](bilder/04_platte.jpg) |
| **Das Uhrwerk** -- das Thema; das Pendel tickt links und rechts, im Bild und im Ohr | **Die Platte** -- Sand auf schwingendem Metall ordnet sich zu Figuren |
| ![Der Kristall](bilder/05_geode.jpg) | ![Der Dom](bilder/06_dom.jpg) |
| **Der Kristall** -- die Ruhe, drei Stimmen in einem großen Raum | **Der Dom** -- der zweite Höhepunkt |
| ![Porzellan](bilder/07_saeulen.jpg) | ![Morgen](bilder/08_morgen.jpg) |
| **Porzellan** -- ein Feld aus Säulen neigt sich vor jedem Licht, das vorbeifliegt | **Morgen** -- wieder die Dünen |

## Wie es gemacht ist

* **Raum:** Ein Regler zwischen links und rechts legt einen Ton nur auf eine
  Linie zwischen den Ohren. Hier wird jede Stimme für jedes Ohr gerechnet: Am
  abgewandten kommt sie bis zu 0,65 ms später an, und der Kopf nimmt ihr dort
  die Höhen. Von hinten klingt sie dumpfer, von weit weg leiser und mit mehr
  Hall, und was vorbeifliegt, fällt im Ton.
* **Musik:** g-Moll, 124 Schläge je Minute. Eine Glocke spielt das Thema, eine
  gezupfte Figur aus zwölf Schritten verschiebt sich gegen die sechzehn des
  Takts, und eine dritte Stimme singt. Oszillatoren, Filter, Hall, Echo,
  Kompressor und Limiter sind in Drachenhauch geschrieben.
* **Bilder:** Jede Szene ist ein Fragment-Shader, und nichts zuckt zur
  Bassdrum. Die Lichter leuchten auf, wenn ihre Stimme klingt.
* **Die Platte** ist ein Versuch und kein gemaltes Bild: Jedes Korn hüpft umso
  weiter, je stärker die Platte unter ihm schwingt. Mehr weiß es nicht. Die
  Figuren entstehen, weil Körner dort liegen bleiben, wo es still ist, wie
  Ernst Chladni es 1787 zeigte.

## Browser und PC

Am PC rechnet die Demo ihre Musik beim ersten Start, auf allen Kernen
zugleich. Ein Browser hat dafür weder die Kerne noch den Maschinencode, darum
bringt diese Seite die fertige Musik mit (`sandklang.mp3`), geschrieben vom
selben Programm. Die Bilder werden auch hier live gerechnet; im Browser liegen
15.000 Körner auf der Platte statt 60.000, und zu langsame Szenen senken ihre
Güte von selbst. Vor dem ersten Bild übersetzt der Browser alle Szenen, das
dauert ein paar Sekunden.

Das Original für den PC gehört zu Drachenhauch (`examples/sandklang`).

## Was in diesem Repository liegt

Die Browser-Fassung: die Drachenhauch-Laufzeit `dhrt` als WebAssembly
(`dhrt.wasm`, `dhrt.js`, `dhrt.data` mit den Shadern), die Musik und der
Quelltext `program.dh`, den die Seite beim Start im Browser übersetzt. Zum
Ausprobieren am eigenen Rechner den Ordner mit einem beliebigen Webserver
ausliefern, zum Beispiel `python -m http.server`, und die Seite öffnen.

Die Lizenzen der Bibliotheken in `dhrt.wasm` stehen in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Lizenz

Wahlweise [MIT](LICENSE-MIT) oder [Apache 2.0](LICENSE-APACHE). Die
Bibliotheken in `dhrt.wasm` behalten ihre eigenen Lizenzen, siehe oben.
