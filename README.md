# Teorema de Kleene

<p align="center">
  <img src="docs/preview.jpg" alt="Vista previa de Teorema de Kleene" width="900">
</p>

Teorema de Kleene: de expresión regular a autómata, dibujado paso a paso (Tkinter + Flask).  
*Kleene's theorem: regex ↔ automata, drawn step by step.*

## Español

Aplicativo que lleva una expresión regular a un autómata finito y de vuelta, dibujando cada paso: construcción de Thompson (ER → AFN-ε), AFN-ε → AFD, AFD mínimo, autómata → ER y prueba de cadenas. Tiene versión de escritorio y versión web.

### Qué incluye
- Figuras básicas de Kleene
- Paso a paso con anterior / siguiente
- Alfabetos {a,b,c} y {0,1}
- Prueba de cadenas

### Tecnologías
`Python` · `Flask` · `Tkinter` · `SVG`

### Cómo verlo
```bash
pip install -r requirements.txt
python app_escritorio.py   # versión de escritorio (Tkinter)
python app_web.py          # versión web en http://127.0.0.1:5000
python pruebas.py          # pruebas
```

## English

App that turns a regular expression into a finite automaton and back, drawing every step: Thompson's construction (RE → ε-NFA), ε-NFA → DFA, minimal DFA, automaton → RE and string testing. Available as a desktop app and a web app.

### Features
- Kleene's basic figures
- Step-by-step navigation
- Alphabets {a,b,c} and {0,1}
- String testing

### Tech stack
`Python` · `Flask` · `Tkinter` · `SVG`

### Run it
```bash
pip install -r requirements.txt
python app_escritorio.py
python app_web.py
python pruebas.py
```

---

Diseño y desarrollo: **Gabriella Wakil** · [GW Studios](https://www.instagram.com/gw.studios_/)  
Design & development: **Gabriella Wakil** · [GW Studios](https://www.instagram.com/gw.studios_/)
