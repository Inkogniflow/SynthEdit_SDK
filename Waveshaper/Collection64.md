# SXE Waveshaper – Collection (64 Funktionen)

Table = **Collection** (Eintrag hinter „Custom“, damit gespeicherte Patches ihre Tabelle behalten). Position 0…10 V durchläuft alle 64, zwischen Nachbarn wird linear gemorpht.

A–D stehen in der Formel als `A(lo,hi)`: −5 V → lo, 0 V → Mitte, +5 V → hi. Ein unbelegter Pin steht auf 0 V und ergibt die Bereichsmitte. Rollen: A Intensität, B Lage und Form, C Zusatzmorphologie, D Mischung. Einzelne Funktionen weichen davon ab; die Spalte „A–D“ zeigt, was jeder Pin tatsächlich tut.

## Geprüft (Test 28.11.2026, echter Parser, DSP und Oversampler)

- Alle 64 Formeln kompilieren. Über alle Kombinationen der verwendeten A–D-Pins (−5, −2,5, 0, +2,5, +5 V) und 401 Eingangswerte: kein NaN/Inf, |y| ≤ 1,00, y(0) = 0.
- Modultest: Position-Sweep, alle vier A–D-Pins mit Audio-Rate und injizierten NaN/Inf-Werten bei Off/2x/4x/8x: Ausgang endlich, Spitze 5,5 V bei nominal 5 V, nie über ±20 V.
- Klangliche Unterscheidung: Oberton-Spektren (bis zur 16. Harmonischen) bei 14 Einstellungen verglichen. Kleinster mittlerer Abstand eines Paares: 2,8 dB (Dist Soft Drive ↔ Clip Sine Clip). Glatte Sättigungskurven bleiben einander von Natur aus ähnlich.
- Oversampling-Empfehlung: Abstand des 2x- und 4x-Ergebnisses zum 8x-Ergebnis, 1337-Hz-Sinus bei 4,5 V, A–D bei 0 V und +4 V. 2x bei ≤ −50 dB, sonst 4x bei ≤ −40 dB, sonst 8x. Ergebnis: 39 × 2x, 18 × 4x, 7 × 8x. Reproduzierbar mit `WS_ALIAS=<Liste> ./harness .` im Ordner `test`.
- **Nicht geprüft:** Hörtest, Eingangspegel über ±5 V, Betrieb in SynthEdit selbst.

## Einschränkungen

- Sprünge in der Kurve: Digi-Funktionen und Exp Triple Morph. Dort langsame A–D-Modulation oder 8x.
- DC = ja: Bei symmetrischem Eingang entsteht ein Gleichanteil, DC Block eingeschaltet lassen (18 Funktionen).
- Position morpht per Überblendung der Ausgänge, A–D wirken auf beide Nachbarn gleichzeitig.

## Dist (1–8)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 1 | Soft Drive | `tanh(x*A(1,12))` | A 1…12 | tanh-Sättigung, der neutrale Allrounder; Pegel steigt mit A bis ±1 | nein | 2x (-85 / -100 dB) |
| 2 | Shaped Drive | `spow(tanh(x*A(1,10)),B(0.4,2))` | A 1…10, B 0.4…2 | tanh, dann Potenz B: B<1 füllt die Mitte auf, B>1 macht die Kurve spitzer | nein | 2x (-53 / -72 dB) |
| 3 | Asym Drive | `tanh(x*A(1,12)*(1+B(0,0.8)*sign(x)))` | A 1…12, B 0…0.8 | tanh mit unterschiedlichem Drive je Polarität: gerade Obertöne, DC | ja | 4x (-43 / -57 dB) |
| 4 | Dynamic Drive | `tanh(x*A(1,6)*(1+C(0,4)*abs(x)))` | A 1…6, C 0…4 | Drive wächst mit dem Betrag von x; Spitzen werden härter verzerrt als leise Anteile | nein | 2x (-68 / -87 dB) |
| 5 | Crossover Drive | `tanh(sign(x)*max(abs(x)-B(0,0.3),0)/(1-B(0,0.3))*A(1,10))/tanh(A(1,10))` | A 1…10, B 0…0.3 | Totzone B um Null (Übernahmeverzerrung), danach tanh; stetig | nein | 4x (-43 / -56 dB) |
| 6 | Exponential Drive | `sign(x)*(1-exp(-abs(x)*A(1,10)))/(1-exp(-A(1,10)))` | A 1…10 | 1−exp-Kurve: weiche Mitte, rundes Knie, klingt anders als tanh | nein | 2x (-62 / -81 dB) |
| 7 | Quintic Drive | `hard(x*A(1,3))*(15-10*hard(x*A(1,3))^2+3*hard(x*A(1,3))^4)/8` | A 1…3 | Polynom fünfter Ordnung mit flachem Ende: Clip ohne Knick, obertonarm | nein | 2x (-88 / -99 dB) |
| 8 | Cross-Mod Drive | `tanh(x*A(1,8)+B(0,3)*sin(x*C(1,6)*pi))` | A 1…8, B 0…3, C 1…6 | Sinus im Argument von tanh: B Tiefe, C Frequenz verändern die Kurvenform selbst | nein | 4x (-29 / -52 dB) |

## Clip (9–16)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 9 | Threshold | `hard(x/A(0.05,1))` | A 0.05…1 | harter Clip mit verschiebbarer Schwelle 0,05…1 | nein | 2x (-61 / -74 dB) |
| 10 | Soft Knee | `sign(x)*if(abs(x*A(1,8))<B(0.1,0.9), abs(x*A(1,8)), B(0.1,0.9)+(1-B(0.1,0.9))*tanh((abs(x*A(1,8))-B(0.1,0.9))/(1-B(0.1,0.9))))` | A 1…8, B 0.1…0.9 | linear bis zur Schwelle B, darüber weicher tanh-Übergang | nein | 2x (-55 / -76 dB) |
| 11 | Asymmetric | `clamp(x*A(1,6),-B(0.2,1),C(0.2,1))` | A 1…6, B 0.2…1, C 0.2…1 | Clip mit getrennten Grenzen −B und +C: asymmetrisch, DC | ja | 4x (-50 / -64 dB) |
| 12 | Moving Window | `B(-0.45,0.45)+clamp(x*A(1,4)-B(-0.45,0.45),-(1-abs(B(-0.45,0.45))),1-abs(B(-0.45,0.45)))` | A 1…4, B -0.45…0.45 | Clip-Fenster wandert mit B; DC | ja | 2x (-52 / -65 dB) |
| 13 | Two Slope | `sign(x*A(1,4))*(min(abs(x*A(1,4)),B(0.1,0.8))+C(0,0.5)*clamp(abs(x*A(1,4))-B(0.1,0.8),0,0.5))/(B(0.1,0.8)+C(0,0.5)*0.5)` | A 1…4, B 0.1…0.8, C 0…0.5 | zwei Steigungen mit Knie B; C regelt die Außensteigung | nein | 2x (-56 / -67 dB) |
| 14 | Folded | `fold(clamp(x*A(1,4),-B(0.3,1.5),B(0.3,1.5))*C(1,2.5)/B(0.3,1.5))` | A 1…4, B 0.3…1.5, C 1…2.5 | geclippt, dann gefaltet: Clip mit zusätzlichem Oberton-Gerüst | nein | 4x (-35 / -48 dB) |
| 15 | Soft Hard Morph | `lerp(tanh(x*A(1,8)),hard(x*A(1,8)),D(0,1))` | A 1…8, D 0…1 | D blendet von tanh nach hard | nein | 2x (-51 / -62 dB) |
| 16 | Sine Clip | `if(abs(x*A(1,6))<1, sin(x*A(1,6)*pi/2), sign(x))` | A 1…6 | Sinus-Kurve bis zur Sättigung, danach hart; Knick am Übergang | nein | 2x (-66 / -86 dB) |

## Sat (17–24)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 17 | Analog | `x*A(1,8)/pow(1+pow(abs(x*A(1,8)),B(1.5,4)),1/B(1.5,4))` | A 1…8, B 1.5…4 | Rapp-Kurve: B stellt das Knie von weich bis fast hart | nein | 2x (-86 / -99 dB) |
| 18 | Triode | `if(x*A(0.5,5)>0, 1-exp(-x*A(0.5,5)), -(1-exp(x*A(0.5,5)*B(0.3,1.5))))` | A 0.5…5, B 0.3…1.5 | positive Hälfte sättigt exponentiell, negative anders; Knick bei 0; DC | ja | 2x (-63 / -76 dB) |
| 19 | Tape Warm | `tanh(x*A(0.7,4))*(1+B(0,0.4)*(1-tanh(x*A(0.7,4))^2))` | A 0.7…4, B 0…0.4 | tanh mit zurückgenommener Spitze: warme, gerundete Verzerrung | nein | 2x (-89 / -98 dB) |
| 20 | Transformer | `(tanh(x*A(1,6))+B(0,0.3)*cheb(3,hard(x)))/(1+B(0,0.3))` | A 1…6, B 0…0.3 | tanh plus 3. Chebyshev-Harmonische (B): der Kern-Oberton eines Trafos | nein | 2x (-85 / -94 dB) |
| 21 | Soft Cubic | `1.5*(hard(x*A(0.5,1.5))-hard(x*A(0.5,1.5))^3/3)` | A 0.5…1.5 | kubische Sättigung, wenig Obertöne, endet flach | nein | 2x (-88 / -96 dB) |
| 22 | Warm Even | `(tanh(x*A(1,6))+B(0,0.5)*tanh(x*A(1,6))^2)/(1+B(0,0.5))` | A 1…6, B 0…0.5 | tanh plus Quadratterm: gerade Obertöne, DC | ja | 2x (-90 / -99 dB) |
| 23 | Multi-Stage | `tanh(B(1,5)*sat(x*A(1,8)))/tanh(B(1,5))` | A 1…8, B 1…5 | zwei Stufen: rationale Sättigung, dann tanh | nein | 4x (-40 / -61 dB) |
| 24 | Sag | `tanh(x*A(1,8))*(1+D(0,1))/(1+D(0,1)*abs(tanh(x*A(1,8))))` | A 1…8, D 0…1 | tanh, dessen Spitzen mit D zurückgenommen werden (Sag) | nein | 2x (-55 / -74 dB) |

## Fold (25–32)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 25 | Triangle | `fold(x*A(1,8))` | A 1…8 | klassischer Dreieck-Wavefolder | nein | 4x (-35 / -46 dB) |
| 26 | Sine | `sin(x*A(0.5,8)*pi/2)` | A 0.5…8 | Sinus-Folder: glatte Faltung, wenig Alias | nein | 2x (-72 / -81 dB) |
| 27 | Multi | `fold(fold(x*A(1,4))*B(1,4))` | A 1…4, B 1…4 | zweifach gefaltet: dichte Obertonstruktur | nein | 8x (-24 / -37 dB) |
| 28 | Asymmetric | `fold(x*A(1,6)*if(x>0,1,B(0.3,1)))` | A 1…6, B 0.3…1 | Faltung mit anderem Drive für negative Hälfte; DC | ja | 4x (-39 / -52 dB) |
| 29 | Moving | `(fold(x*A(1,6)+B(-0.5,2.5))-fold(B(-0.5,2.5)))/(1+abs(fold(B(-0.5,2.5))))` | A 1…6, B -0.5…2.5 | Arbeitspunkt B wandert durch die Falten; DC | ja | 4x (-39 / -52 dB) |
| 30 | Ripple | `fold(x*A(1,5)+C(0,2)*sin(x*D(1,6)*pi))` | A 1…5, C 0…2, D 1…6 | Faltung mit überlagerter Welle (C Tiefe, D Frequenz) | nein | 8x (-15 / -28 dB) |
| 31 | Feedback | `fold(x*A(1,5)+B(0,1.5)*fold(x*C(1,5)))` | A 1…5, B 0…1.5, C 1…5 | zwei verschachtelte Faltungen wie eine Rückkopplung | nein | 4x (-28 / -42 dB) |
| 32 | Complex | `sin(fold(x*A(1,6))*B(1,3)*pi/2+C(0,2)*x)` | A 1…6, B 1…3, C 0…2 | Faltung, danach Sinusfaltung | nein | 4x (-29 / -42 dB) |

## Harm (33–40)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 33 | Even | `(x+A(0,1)*(cheb(2,hard(x))+1)*0.5+B(0,1)*(1-cheb(4,hard(x)))*0.25)/(1+A(0,1)+B(0,1))` | A 0…1, B 0…1 | gerade Harmonische (2. und 4.); DC | ja | 2x (-86 / -95 dB) |
| 34 | Odd | `(x+A(0,1)*cheb(3,hard(x))+B(0,1)*cheb(5,hard(x))+C(0,1)*cheb(7,hard(x)))/(1+A(0,1)+B(0,1)+C(0,1))` | A 0…1, B 0…1, C 0…1 | ungerade Harmonische (3., 5., 7.) über Chebyshev-Polynome | nein | 2x (-71 / -80 dB) |
| 35 | Exciter | `(x+A(0,1)*(x^3+B(0,1)*x*x))/(1+A(0,1)*(1+B(0,1)))` | A 0…1, B 0…1 | Obertöne wachsen mit dem Pegel; leise Anteile bleiben sauber; DC | ja | 2x (-83 / -92 dB) |
| 36 | Chebyshev Glide | `lerp(cheb(2*floor(A(0,6))+1,hard(x)),cheb(2*floor(A(0,6))+3,hard(x)),frac(A(0,6)))` | A 0…6 | stufenloses Gleiten zwischen ungeraden Chebyshev-Ordnungen | nein | 2x (-68 / -77 dB) |
| 37 | Polynomial | `(x+A(0,1)*x*x+B(-0.5,1)*x^3+C(-0.5,1)*x^4)/(1+abs(A(0,1))+abs(B(-0.5,1))+abs(C(-0.5,1)))` | A 0…1, B -0.5…1, C -0.5…1 | freies Polynom bis 4. Ordnung; DC | ja | 2x (-82 / -91 dB) |
| 38 | Dynamic | `lerp(lerp(hard(x),cheb(3,hard(x)),A(0,1)*abs(hard(x))),cheb(5,hard(x)),B(0,1)*hard(x)^2)` | A 0…1, B 0…1 | Anteile der 3. und 5. Harmonischen hängen vom Pegel ab | nein | 2x (-66 / -77 dB) |
| 39 | Sweep | `(max(0,1-abs(1-A(1,7))/B(1.2,4))*cheb(1,hard(x))+max(0,1-abs(3-A(1,7))/B(1.2,4))*cheb(3,hard(x))+max(0,1-abs(5-A(1,7))/B(1.2,4))*cheb(5,hard(x))+max(0,1-abs(7-A(1,7))/B(1.2,4))*cheb(7,hard(x)))/(max(0,1-abs(1-A(1,7))/B(1.2,4))+max(0,1-abs(3-A(1,7))/B(1.2,4))+max(0,1-abs(5-A(1,7))/B(1.2,4))+max(0,1-abs(7-A(1,7))/B(1.2,4)))` | A 1…7, B 1.2…4 | gewichteter Überblick über Ordnungen 1/3/5/7; A schiebt den Schwerpunkt, B die Breite | nein | 2x (-75 / -84 dB) |
| 40 | Sine Stack | `(sin(x*A(0.5,4)*pi/2)+B(0,1)*sin(x*A(0.5,4)*pi)+C(0,1)*sin(x*A(0.5,4)*pi*1.5))/(1+B(0,1)+C(0,1))` | A 0.5…4, B 0…1, C 0…1 | drei Sinusanteile als Fourier-Stapel | nein | 2x (-71 / -80 dB) |

## Digi (41–48)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 41 | Bit Reduction | `hard(quant(x,2^A(1,8)))` | A 1…8 | Quantisierung auf 2^A Stufen; Sprünge | nein | 4x (-40 / -46 dB) |
| 42 | Soft Quantize | `hard(lerp(x,quant(x,A(2,32)),B(0,1)))` | A 2…32, B 0…1 | Blende zwischen Original und Quantisierung | nein | 4x (-41 / -44 dB) |
| 43 | Smooth Steps | `x-B(0,1)*sin(2*pi*A(2,12)*x)/(2*pi*A(2,12))` | A 2…12, B 0…1 | Treppe, die sich über B zur Rampe glättet | nein | 4x (-42 / -94 dB) |
| 44 | Digital Fold | `fold(quant(x*A(1,4),B(4,32)))` | A 1…4, B 4…32 | Quantisierung, dann Faltung | nein | 8x (-33 / -38 dB) |
| 45 | Level Quantize | `hard(quant(x,A(2,16)+B(0,16)*abs(x)))` | A 2…16, B 0…16 | Quantisierung, deren Stufenzahl mit dem Pegel wächst | nein | 8x (-31 / -39 dB) |
| 46 | mu-Law Quantize | `sign(x)*min(1,(exp(min(1,quant(log(1+abs(x)*A(5,255))/log(1+A(5,255)),B(2,16)))*log(1+A(5,255)))-1)/A(5,255))` | A 5…255, B 2…16 | komprimierte Quantisierung: feine Stufen bei leisen Signalen | nein | 8x (-30 / -37 dB) |
| 47 | Wrap Fold Morph | `lerp(wrap(x*A(1,4)),fold(x*A(1,4)),B(0,1))` | A 1…4, B 0…1 | Überlauf (Sprung) blendet in Faltung | nein | 8x (-17 / -23 dB) |
| 48 | Crushed Sat | `quant(tanh(x*A(1,8)),2^B(2,8))` | A 1…8, B 2…8 | tanh, dann Quantisierung | nein | 4x (-48 / -54 dB) |

## Asym (49–56)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 49 | Positive Bend | `pow(max(x,0),A(0.25,1.5))+min(x,0)` | A 0.25…1.5 | positive Hälfte gebogen, negative linear; DC | ja | 2x (-66 / -79 dB) |
| 50 | Negative Bend | `max(x,0)-(exp(max(-x,0)*A(0.5,4))-1)/(exp(A(0.5,4))-1)` | A 0.5…4 | negative Hälfte exponentiell gedehnt; DC | ja | 2x (-64 / -77 dB) |
| 51 | Half-Wave Clip | `hard(max(x,0)*A(1,4))+B(0,1)*min(x,0)` | A 1…4, B 0…1 | positive Halbwelle, negative Hälfte mit B einblendbar; DC | ja | 2x (-55 / -66 dB) |
| 52 | Positive Saturation | `tanh(max(x,0)*A(1,8))/tanh(A(1,8))+min(x,0)` | A 1…8 | positive Hälfte gesättigt, negative linear; DC | ja | 2x (-51 / -64 dB) |
| 53 | Negative Saturation | `max(x,0)-sin(pi/2*hard(max(-x,0)*A(1,4)))` | A 1…4 | negative Hälfte sinusförmig begrenzt; DC | ja | 2x (-54 / -66 dB) |
| 54 | Moving Bias | `(tanh((x+B(-0.3,0.9))*A(1,8))-tanh(B(-0.3,0.9)*A(1,8)))/(1+abs(tanh(B(-0.3,0.9)*A(1,8))))` | A 1…8, B -0.3…0.9 | Arbeitspunkt B verschoben, Offset abgezogen; DC | ja | 2x (-79 / -88 dB) |
| 55 | Dynamic | `tanh(x*A(1,8)*(1+B(-0.15,0.45)*x))` | A 1…8, B -0.15…0.45 | Asymmetrie wächst mit dem Pegel; DC | ja | 2x (-90 / -99 dB) |
| 56 | Alternating | `tanh(x*A(1,6)+B(-1,1)*sin(x*C(1,5)*pi)^2)` | A 1…6, B -1…1, C 1…5 | wechselnde Asymmetrie über die Kurve (B Tiefe, C Frequenz); DC | ja | 4x (-48 / -95 dB) |

## Exp (57–64)

| Nr | Name | Formel | A–D | Charakter | DC | Oversampling |
|---|---|---|---|---|---|---|
| 57 | Logistic Chaos | `sign(x)*A(2.8,4)*(A(2.8,4)*abs(x)*(1-abs(x)))*(1-A(2.8,4)*abs(x)*(1-abs(x)))` | A 2.8…4 | zweifache logistische Abbildung auf |x|; wirkt chaotisch bei A nahe 4 | nein | 2x (-54 / -74 dB) |
| 58 | Feedback Loop | `tanh(x*A(1,6)+B(0.5,3.2)*tanh(x*A(1,6)+B(0.5,3.2)*tanh(x*A(1,6))))` | A 1…6, B 0.5…3.2 | dreifach verschachteltes tanh mit Rückkopplung B | nein | 4x (-30 / -46 dB) |
| 59 | Interference | `(sin(x*A(1,8)*pi/2)+C(0,1)*sin(x*A(1,8)*B(1.05,2.5)*pi/2))/(1+C(0,1))` | A 1…8, B 1.05…2.5, C 0…1 | zwei verstimmte Sinus: Schwebungsmuster, C = Anteil des zweiten | nein | 2x (-70 / -79 dB) |
| 60 | Fractal Sum | `(sin(x*A(0.5,4)*pi/2)+B(0.3,0.8)*sin(x*A(0.5,4)*pi)+B(0.3,0.8)^2*sin(x*A(0.5,4)*2*pi)+B(0.3,0.8)^3*sin(x*A(0.5,4)*4*pi))/(1+B(0.3,0.8)+B(0.3,0.8)^2+B(0.3,0.8)^3)` | A 0.5…4, B 0.3…0.8 | Sinusoktaven mit geometrisch fallenden Anteilen | nein | 2x (-69 / -78 dB) |
| 61 | Recursive Sine | `sin(A(0.3,1.8)*pi*sin(B(0.3,1.8)*pi*sin(x*C(0.5,2.5)*pi/2)))` | A 0.3…1.8, B 0.3…1.8, C 0.5…2.5 | verschachtelter Sinus | nein | 4x (-12 / -42 dB) |
| 62 | Phase Warp | `sin(C(0.5,2.5)*pi/2*(x+A(-0.6,0.6)*x*(1-abs(x))+B(-0.4,0.4)*x*abs(x)*(1-abs(x))))` | A -0.6…0.6, B -0.4…0.4, C 0.5…2.5 | phasenverzerrter Sinus (FM auf der Kurve) | nein | 2x (-83 / -92 dB) |
| 63 | Triple Morph | `max(0,1-abs(B(0,2)))*tanh(x*A(1,6))+max(0,1-abs(B(0,2)-1))*fold(x*A(1,6))+max(0,1-abs(B(0,2)-2))*wrap(x*A(1,6))` | A 1…6, B 0…2 | B 0…2 blendet tanh → fold → wrap; wrap springt | nein | 8x (-14 / -22 dB) |
| 64 | Quad Mixer | `(A(0,1)*tanh(x*3)+B(0,1)*fold(x*3)+C(0,1)*sin(x*3*pi/2)+D(0,1)*hard(x*3))/(A(0,1)+B(0,1)+C(0,1)+D(0,1)+0.05)` | A 0…1, B 0…1, C 0…1, D 0…1 | A tanh, B fold, C sin, D hard als Mischer | nein | 2x (-54 / -67 dB) |
