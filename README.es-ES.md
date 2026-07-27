# transcriber

Una herramienta sencilla que genera (y traduce) transcripciones.

## Aspectos destacados

- [WhisperX](https://github.com/m-bain/whisperX), con [faster-whisper](https://github.com/guillaumekln/faster-whisper) como backend
- Traducción basada en aprendizaje profundo ejecutada localmente, impulsada por [DL Translate](https://github.com/xhluca/dl-translate)
- Designación de CPU/GPU a través del flag `-d` (`--device=cpu/cuda`)
- Ejecución con un solo clic a través de `workflow_dispatch` de [GitHub Actions](https://github.com/135e2/transcriber/actions)
- [Imagen de docker](https://github.com/135e2/transcriber/pkgs/container/transcriber) preconstruida

---

![Python Version](https://img.shields.io/github/pipenv/locked/python-version/135e2/transcriber)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Docker Image](https://ghcr-badge.egpl.dev/135e2/transcriber/latest_tag)](https://github.com/135e2/transcriber/pkgs/container/transcriber)
