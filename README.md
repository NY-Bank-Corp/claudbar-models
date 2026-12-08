# claudbar-models
Modelos ONNX de Claudbar (descarga bajo demanda)

## Releases
- `models-v1`: u2net (quitar fondo), htdemucs_embedded y UVR_MDXNET_KARA (separar voces). Ver licencias en cada modelo de origen.
- `tts-v1`: voces de lectura en voz alta en español (se ejecutan en el dispositivo del usuario).

### tts-v1 — fuentes, licencias y atribución
| Modelo | Archivos (prefijo) | Origen | Licencia |
|---|---|---|---|
| Supertonic 2 (voces F3, F5, M2, M3) | `supertonic2-*` | https://huggingface.co/Supertone/supertonic-2 (Supertone Inc.) | Código MIT (`supertonic-code-LICENSE-MIT.txt`); pesos BigScience OpenRAIL-M (`supertonic2-LICENSE-OpenRAIL-M.txt`) |
| Canora Spanish (voz `mateo`, fp32) | `canora-es-*` | https://huggingface.co/empiriolabsai/canora-spanish (EmpirioLabs AI LLC) | Apache-2.0 (`canora-es-LICENSE-Apache-2.0.txt`, `canora-es-NOTICE.txt`); modificación de hexgrad/Kokoro-82M (Apache-2.0) |

Notas:
- Los archivos no se han modificado; solo se renombraron con prefijo.
- OpenRAIL-M obliga a trasladar a los usuarios sus restricciones de uso (p. ej. no suplantar personas, no generar contenido engañoso sin indicar que es sintético) y a conservar los avisos.
- Supertonic 2 es el motor compartido por F3/F5/M2/M3 (~263 MB). Canora solo se descarga si el usuario elige `mateo` (~326 MB).
