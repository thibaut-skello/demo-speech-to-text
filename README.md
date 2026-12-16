# Demo speech-to-text

Page de benchmark des solutions de speech-to-text exécutées dans le navigateur, pour choisir celle à intégrer dans l'application.

Deux moteurs comparés :

- **Natif navigateur** : Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`), avec option de reconnaissance sur l'appareil (`processLocally`) sur les Chrome récents.
- **Whisper local** : modèles Whisper (tiny, base, small) exécutés dans le navigateur avec [transformers.js](https://huggingface.co/docs/transformers.js), en WebGPU ou WASM.

La page mesure la latence du premier résultat et de la transcription finale, la confiance, le WER par rapport à un texte de référence, et exporte l'historique des runs en CSV ou JSON.

## Lancer la démo

Le micro n'est accessible qu'en HTTPS ou sur `localhost` :

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.

## Compatibilité

| Navigateur | API native | Whisper local |
|---|---|---|
| Chrome / Chromium | Oui (préfixée `webkit`, serveurs Google sauf en mode local) | Oui (WebGPU) |
| Safari 14.1+ | Partielle (préfixée, Siri requis) | Oui |
| Firefox | Non (derrière un flag `about:config`, non livré) | Oui (WebGPU selon la version et l'OS, sinon WASM) |

Source : [caniuse.com/speech-recognition](https://caniuse.com/speech-recognition).

## Limites connues

- Le moteur natif utilise une implémentation différente par navigateur : seul Chrome permet de comparer natif et Whisper.
- Whisper n'utilise pas la même précision selon le backend (WebGPU : encodeur fp32 + décodeur q4 ; WASM : q8). Pour comparer deux navigateurs, forcer le backend WASM sur les deux.
- La captation audio (annulation d'écho, réduction de bruit, codec) diffère entre navigateurs.
