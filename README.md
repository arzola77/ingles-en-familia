# Inglés en familia

App web para que toda la familia aprenda inglés hablando: niños, vida diaria y trabajo. La app habla, explica en español qué contestar, escucha por el micrófono y responde hablando.

**Abrirla:** https://arzola77.github.io/ingles-en-familia/ (en Chrome, con micrófono)

Todo vive en `index.html`: diseño, frases y lógica. No necesita instalación ni usa IA de paga.

## Sonidos

La música y varios efectos los genera la propia app. Las grabaciones de animales son de dominio público (CC0), de Freesound, tomadas de los clips CC0 de [ESC-50](https://github.com/karolpiczak/ESC-50) y recortadas:

- dog: "dogbark.wav" de ipears1, http://www.freesound.org/people/ipears1/sounds/118072/
- cat: "Cat meowing x5" de peridactyloptrix, http://www.freesound.org/people/peridactyloptrix/sounds/214759/
- cow: "Cow mooing in south of France (Limousin)" de felix.blume, http://www.freesound.org/people/felix.blume/sounds/163727/
- pig: "Pig_Grunts_Snorts_Breathing_Hackney_City_Farm.wav" de tompallant, http://www.freesound.org/people/tompallant/sounds/257858/
- rooster: "Cock-a-doodle-doo" de cocoricosound, http://www.freesound.org/people/cocoricosound/sounds/208021/
- chicken: "Chickens in the hen house, in a farm in the south of Patagonia" de felix.blume, http://www.freesound.org/people/felix.blume/sounds/187549/
- sheep: "Sheep_in_field.aiff" de zwier, http://www.freesound.org/people/zwier/sounds/200329/
- frog: "file0306_pond_frog_bird_3.wav" de maphill, http://www.freesound.org/people/maphill/sounds/187201/
- bird: "Song thrush (pevchiy drozd)" de urupin, http://www.freesound.org/people/urupin/sounds/122616/
- baby: "More baby noises..." de k3pp, http://www.freesound.org/people/k3pp/sounds/187207/

## Publicar

La página se publica desde la rama `gh-pages`. Después de cada cambio hay que subirlo a las dos ramas:

```
git push origin main main:gh-pages
```

## ¿Cómo se dice?

El recuadro de preguntas traduce dentro del celular, sin servicio de paga. Los archivos están en `traductor/` y se bajan una sola vez (unos 18 MB) al hacer la primera pregunta:

- Motor: [Bergamot](https://github.com/browsermt/bergamot-translator) 0.4.9 y el modelo español-inglés de Firefox Translations, licencia MPL-2.0. Sin cambios; el modelo está comprimido.
- `pron.txt`: pronunciación escrita como se lee en español, generada a partir de [CMUdict](https://github.com/cmusphinx/cmudict) (ver `LICENSE-cmudict.txt`).

Las palabras de México que el traductor no conoce se agregan en `MX` (respuesta fija) y `SW` (sinónimo) dentro de `index.html`.
