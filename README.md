# mTags

[![Paper](https://img.shields.io/badge/Paper-1.20.2%2B-white?style=flat-square)](https://papermc.io)
[![Folia](https://img.shields.io/badge/Folia-supported-green?style=flat-square)](https://papermc.io/software/folia)
[![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square)](https://adoptium.net)
[![PacketEvents](https://img.shields.io/badge/PacketEvents-2.x-purple?style=flat-square)](https://github.com/retrooper/packetevents)
[![Version](https://img.shields.io/badge/version-1.6.11-blue?style=flat-square)](#)

Nametags totalmente personalizáveis, renderizadas **por pacote** com entidades `TextDisplay`. Sem scoreboard, sem armor stand, sem gambiarra: a tag é montada como passageira do jogador e cada cliente recebe exatamente o que deve ver.

| Com mTags | Sem mTags |
|---|---|
| <img width="288" alt="Com mTags" src="https://github.com/user-attachments/assets/c4e26a2c-987e-4058-ac91-ba2fac5adf3a" /> | <img width="359" alt="Sem mTags" src="https://github.com/user-attachments/assets/a4733ed2-594d-4ed7-b2d2-2bedb0af17ab" /> |

---

## Recursos

### Nametags
- Tag por **permissão**: a primeira entrada de `nameTags` que o jogador tiver é aplicada; `permission: null` vale para todos; fallback automático para `default`.
- **Múltiplas linhas** por tag, agrupadas em `linesGroups`.
- **Fundo** `hex` ou `integer` (RGB) com opacidade, sombra e transparência.
- **Escala**, **offset vertical**, **distância de visão** e **billboard** (`CENTER`, `HORIZONTAL`, `VERTICAL`, `FIXED`).
- **Opacidade ao agachar** (`sneakOpacity`) e transparência condicional.
- **Ver apenas apontando** (`showWhileLooking`).
- **Ver a própria nametag** (`showCurrentNameTag`, estilo Lunar Client), inclusive durante o uso de câmera/elytra.
- **Placeholders relacionais**: o mesmo jogador pode ver valores diferentes por viewer.
- **Cache de placeholders e componentes** para servidores grandes.
- Remove a nametag vanilla interceptando pacotes `TEAMS`, com modo forçado que ignora o cache de times.
- **Vanish**: integração plugável; o padrão lê metadata `vanished` e `Player#canSee`.
- Esconder/mostrar tags por comando ou API, incluindo "esconder nametags dos outros" por jogador.

### Item flutuante
- Item ou ícone acima da tag, por nametag.
- Material, `customModelData`, `itemModel` (1.21.2+), textura de cabeça (URL ou base64) e **label** em texto.
- **Variantes**: a primeira cujos modificadores passarem é usada (ex.: top 1 = diamante, top 2 = ouro, top 3 = ferro).
- Animações: `NONE`, `SPIN` (gira e balança), `SPIN_ONLY` (só gira) e `ROLL` (rola de ponta a ponta).
- **Regras de altura por capacete** (`advanced.yml`): sobe a tag conforme material, CMD, faixa de CMD ou modelo equipável, com filtros de mundo e permissão.
- Hooks de altura para **Nexo**, **Oraxen**, **ItemsAdder** e **HMCCosmetics**, lendo o modelo 3D do resource pack.

### Animações de linha
- `<anim:NOME>` em qualquer linha da tag.
- `SCROLL`: troca instantânea entre linhas.
- `SHRINK_GROW`: a linha encolhe para o centro e a próxima cresce do centro.
- `ROLL`: a linha colapsa fisicamente (caracteres externos somem, sem padding) e o display encolhe verticalmente.
- Aceita MiniMessage, PlaceholderAPI e todas as formatações do `config.yml`.

### Condições e placeholders
- Linhas condicionais com **JEXL3** (`parameter`, `condition`, `value`).
- Substituições de placeholder: mapeia valor → texto (ex.: `Yes` → ` &7[V]&r`).
- Expansão PlaceholderAPI própria com identifier `st`.
- Fases animadas internas para gradientes e cores em movimento.

### Compatibilidade
- **Paper**: rastreia viewers com `PlayerTrackEntityEvent` / `PlayerUntrackEntityEvent`.
- **Spigot**: fallback por varredura de entidades rastreadas a cada 5 ticks (1.20.2+).
- **Folia**: agendamento via UniversalScheduler.
- **Geyser/Floodgate**: detecção de jogador Bedrock.
- **ViaVersion**: clientes antigos sem suporte a `TextDisplay`.
- **LibsDisguises**: esconde a tag enquanto o jogador está disfarçado.
- **Feather**: bloqueia o mod de nametag do cliente para evitar duplicidade.
- **MiniPlaceholders**: placeholders globais dentro do MiniMessage.
- **TypeWriterMC**: esconde/mostra tags durante cinemáticas.

---

## Requisitos

| Requisito | Versão |
|---|---|
| Servidor | Paper ou Spigot **1.20.2+** |
| Java | **21** (17 funciona, 21 recomendado) |
| PacketEvents | **2.x** (obrigatório) |
| Folia | Suportado |

Opcionais: PlaceholderAPI, ViaVersion, ViaBackwards, ViaRewind, Geyser, Floodgate, Oraxen, Nexo, ItemsAdder, HMCCosmetics, LibsDisguises, FeatherServerAPI, MiniPlaceholders, TypeWriterMC.

---
