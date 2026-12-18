# Sexenia

Guía interactiva para decidir qué indicadores poner en cada aportación de un sexenio de investigación: dónde mirar, qué apuntar y cuándo parar.

**Abrir la guía:** https://wences91.github.io/sexenia/

## Cómo funciona

1. Eliges tu área y el tipo de aportación.
2. La guía te lleva por cuatro apartados: impacto del trabajo, relevancia del medio, impacto social y ciencia abierta.
3. En cada paso te propone una sola fuente. Si el dato aparece y es positivo, te quedas con él y pasas al siguiente apartado; si no, te ofrece la siguiente alternativa.
4. Al final obtienes una receta con un indicador por apartado y una frase modelo.

## Editar el contenido

Todo está en `index.html`, sin dependencias. Los textos, enlaces y el orden de las fuentes están al principio del `<script>`:

- `S`: las fuentes y qué mirar en cada una.
- `route()`: el orden de las fuentes según área y tipo de aportación.
- `SHOTS`: el esquema de dónde aparece cada dato.

Para sustituir un esquema por una captura real, guarda la imagen como `capturas/<id>.png` (por ejemplo `capturas/scopus.png`).

Los logos se cargan del icono público de cada sitio. Si alguno no aparece (Scopus, Dialnet, MIAR o ICORE no lo ofrecen), se muestran sus letras; para poner el logo, guarda `logos/<id>.png`.

## Aviso

Es una guía orientativa. Los umbrales («mayor que 1», «Q1 o Q2»…) son reglas prácticas, no criterios oficiales: revisa siempre la convocatoria vigente de ANECA.

Basada en *Minimalismo bibliométrico: contra el abuso y la banalización de las métricas* (Arroyo-Machado, 2025), https://doi.org/10.3145/thinkepi.2025.e19a06
