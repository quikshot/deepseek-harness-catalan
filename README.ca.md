# DeepSeek Harness

[English](README.md) | [中文](README.zh.md) | Català

DeepSeek Harness (`dsh`) és un *harness* d'agents de codi obert desenvolupat per [DeepSeek AI](https://deepseek.com).

S'assenta sobre una arquitectura **tot és un connector** i l'alimenta [Cordis](https://github.com/cordiverse/cordis), el disseny del qual es descriu a [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512).

Documentació: [https://deepseek-harness.github.io/deepseek-harness/](https://deepseek-harness.github.io/deepseek-harness/)

## Previsualització per a desenvolupadors

DeepSeek Harness és en _previsualització per a desenvolupadors_ i evoluciona ràpidament. **HI HAURÀ CANVIS QUE TRENCARAN LA COMPATIBILITAT.**

Llegeix l'[avís de seguretat](SAFETY.md) abans d'executar el projecte.

## Execució

### Execució des d'`npm`

Instal·la `Node.js` i executa:

```sh
npx @deepseek-ai/dsh web
```

L'ordre arrenca la interfície web a `http://127.0.0.1:3080` de manera predeterminada i l'obre al navegador predeterminat quan s'inicia localment. Un inici per SSH només imprimeix la URL de l'amfitrió perquè el client SSH o l'editor són els propietaris de l'adreça local reenviada. Passa `--no-open` per executar el servidor sense obrir un navegador. Consulta la [guia de la interfície web](docs/user/guide/index.md).

### Execució des del codi font

Per executar-lo des d'una còpia del repositori:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` prepara els artefactes del repositori. `pnpm dsh web` utilitza els artefactes ja compilats sense tornar-los a compilar.

## Comunitat i suport

- Fes arribar comentaris o informes d'errors a través de [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Afegeix el tema [`dsh-plugin`](https://github.com/topics/dsh-plugin) al teu repositori de connectors perquè sigui més fàcil de trobar.
- Uneix-te a la <a href="https://discord.gg/4MrtZUhpxg">comunitat Discord del DeepSeek Harness</a>.

## Contribució

Consulta [CONTRIBUTING.md](CONTRIBUTING.md).

## Desenvolupament

Comença per la [guia de desenvolupament](docs/development.md) i la [documentació d'arquitectura](docs/architecture.md).

`pnpm run dev:web` compila, dona servei i recompila els paquets del client quan es modifica el codi font en un sol terminal, i `make help` llista els objectius Make equivalents per a la web i l'escriptori; la secció d'ordres d'aplicació de la guia conté la taula completa.

Per als agents, segueix [AGENTS.md](AGENTS.md).

## Citació

```bibtex
@misc{deepseek-harness2026,
  title={DeepSeek Harness: Everything is a Plugin},
  author={DeepSeek-AI},
  year={2026},
  publisher={GitHub},
  howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}},
}
```

## Llicència

[MIT](LICENSE)

Les dependències de tercers i les seves llicències es detallen a [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
