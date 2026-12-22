# T3 Code — MAGI System Theme

Tema dark per **T3 Code** ispirato al sistema **MAGI / NERV** di *Neon Genesis Evangelion*: CRT nero profondo, fosforo ambra NERV, A.T. Field esagonale responsivo, schema `MAGI-01` su *New thread*, telemetria live stile *Synchro Rate* su *Thread Details*, oscilloscopio *Harmonics* con split cromatico organico e modalità *Terminale Ibrido*.

## Installazione rapida

1. Copia il contenuto di [`magi-system.json`](./magi-system.json).
2. In **T3 Code** vai su **Settings → Themes → Import theme** e incolla il JSON.

In alternativa, copia direttamente il file nella cartella temi:

```bash
cp magi-system.json ~/.t3/userdata/themes/magi-system.json
```

## Rollback a una versione precedente

```bash
git tag -l
git checkout v9.1 -- magi-system.json
cp magi-system.json ~/.t3/userdata/themes/magi-system.json
```

## Licenza

MIT — vedi [LICENSE](./LICENSE).
