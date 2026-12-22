# Sexenia

Guía interactiva para decidir qué indicadores poner en cada aportación de un sexenio de investigación: dónde mirar, qué apuntar y cuándo parar.

**Abrir la guía:** https://wences91.github.io/sexenia/

## Cómo funciona

1. Arranca con un aviso: es una guía orientativa, no sustituye a la convocatoria.
2. Eliges tu área y el tipo de aportación.
3. La guía te lleva por cuatro apartados, en el orden del baremo de la convocatoria 2026: citas y uso, medio (ambos dentro del impacto científico, 60 %), impacto social (10 %) y ciencia abierta (10 %).
4. En cada paso te propone una sola fuente. Si el dato aparece y es positivo, te quedas con él y pasas al siguiente apartado; si no, te ofrece la siguiente alternativa.
5. Al final obtienes el esquema de la narrativa, con un indicador por apartado, una frase modelo y la lista de lo que resta puntos según el baremo.

## Convocatoria 2026

La carpeta `convocatoria/` reúne los documentos en los que se apoya la guía: criterios de evaluación (BOE-A-2026-26168), convocatoria (BOE-A-2026-26651), baremo de los comités y preguntas frecuentes de ANECA. Solicitudes: del 8 al 29 de enero de 2027.

Vídeo explicativo: [Consejos para la preparación del Sexenio de Investigación 2026](https://youtu.be/_Nn6si2jSOg).

## Editar el contenido

Todo está en `index.html`, sin dependencias. Los textos, enlaces y el orden de las fuentes están al principio del `<script>`:

- `S`: las fuentes y qué mirar en cada una.
- `route()`: el orden de las fuentes según área y tipo de aportación.
- `SHOTS`: el esquema de dónde aparece cada dato.
- `CHECKS`, `REFS` y `VIDEO`: la lista final, los documentos de la convocatoria y el vídeo.

Para sustituir un esquema por una captura real, guarda la imagen como `capturas/<id>.png` (por ejemplo `capturas/scopus.png`).

Los logos se cargan del icono público de cada sitio. Si alguno no aparece (Scopus, Dialnet, MIAR o ICORE no lo ofrecen), se muestran sus letras; para poner el logo, guarda `logos/<id>.png`.

## Aviso

Es una guía orientativa. Los umbrales («mayor que 1», «Q1 o Q2»…) son reglas prácticas, no criterios oficiales: revisa siempre la convocatoria vigente de ANECA.

Basada en *Minimalismo bibliométrico: contra el abuso y la banalización de las métricas* (Arroyo-Machado, 2025), https://doi.org/10.3145/thinkepi.2025.e19a06
