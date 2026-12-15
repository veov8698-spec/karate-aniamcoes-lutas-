# Karate — Animações de Luta

Pacote organizado com **97 arquivos de animação** (**17.53 MB**), pronto para integração por outra IA ou desenvolvedor em jogos de luta (Three.js, Unreal Engine, Unity ou Godot).

- Catálogo de animações (JSON): [`ANIMATIONS_MANIFEST.json`](./ANIMATIONS_MANIFEST.json)
- Catálogo de modelos 3D (JSON): [`MODELS_MANIFEST.json`](./MODELS_MANIFEST.json)
- Prompt pronto para outra IA integrar: [`PROMPT_PARA_IA.md`](./PROMPT_PARA_IA.md)

## Modelos 3D (`models/`)

| Arquivo | Origem | Formato | Tamanho | Rig | Detalhes |
|---|---|---|---:|---|---|
| `models/touro_sosay_yoyama.glb` | `touro sosay yoyama.glb` | GLB | 11.37 MB | 50 ossos (Tripo quadrúpede) | `11.717` verts, `3` texturas PBR embutidas, sem animações |
| `models/sosai_boss.glb` | `SOSAI BOSS.fbx` (otimizado) | GLB | 5.71 MB | Sem rig | `100.000` tris (`121.016` verts), texturas `2048×2048` embutidas — pronto para rig/WebGL |
| `models/source/SOSAI_BOSS.fbx` | `SOSAI BOSS.fbx` (original) | FBX (Git LFS) | 109.43 MB | Sem rig | `1.492.908` faces (`935.476` verts), texturas `4096×4096` (requer `git lfs pull`) |

> **Nota sobre `SOSAI BOSS.fbx`**: por ter `109.43 MB` (acima do limite de `100 MB` do GitHub), o FBX original está armazenado em **Git LFS** (`models/source/SOSAI_BOSS.fbx`), e uma versão pronta para jogos (`models/sosai_boss.glb`, `5.71 MB`, `100k` tris, texturas `2K`) foi incluída diretamente para uso imediato.

## Estrutura de Pastas

```text
glb/                                 # 5 animações prontas para Three.js / WebGL (glTF binário)
ueanim/                              # 92 animações FreeflowCombatSystem (formato UEFORMAT / UEANIM)
├── combat_counters/                 # Contra-ataques 4 direções (Back/Front/Left/Right, pares _A / _B)
├── combat_enemy_attack/             # Soco na guarda (GuardPunch)
├── combat_finishers/                # Avanço (Lunge) + finalização desarmada (_A / _B)
├── combat_ground_takedown/          # Queda no chão / soco montado (Jump + Punch)
├── combat_heavy_throw/              # Arremesso de objeto pesado
├── combat_hit_reactions/            # Quedas, loop no chão, levantar e hit react leve
├── movement_combat/                 # Idle de combate e caminhada em 8 direções
├── strikes_long_range/              # Golpes de longa distância (back/front/left/right)
├── strikes_off_the_wall/            # Golpes saindo da parede (left/right)
└── locomotion_mannequin_demo/       # Idle, Walk, Run e Jump (Start/Loop/End)
```

## Contagem por Categoria

| Categoria | Arquivos |
|---|---:|
| `counters` | 16 |
| `enemy_attack` | 2 |
| `finishers` | 6 |
| `glb_block_or_finisher` | 1 |
| `glb_kicks` | 4 |
| `ground_takedown` | 4 |
| `heavy_object_throw` | 2 |
| `hit_reactions` | 11 |
| `locomotion_demo` | 7 |
| `movement_combat` | 10 |
| `strikes_long_range_back` | 6 |
| `strikes_long_range_front` | 4 |
| `strikes_long_range_left` | 8 |
| `strikes_long_range_right` | 8 |
| `strikes_off_the_wall_left` | 4 |
| `strikes_off_the_wall_right` | 4 |

## Animações `.glb` (Prontas para Three.js / WebGL)

| Arquivo | Clipe interno | Duração | Ossos | Tamanho | Observação |
|---|---|---:|---:|---:|---|
| `glb/Kick.glb` | `Kick` | 1.067s | 66 | 2.39 MB | Ataque de chute/joelhada (Three.js/WebGL direto) |
| `glb/Kick_-_crescent_left.glb` | `Kick_-_crescent_left` | 2.7s | 66 | 2.46 MB | Ataque de chute/joelhada (Three.js/WebGL direto) |
| `glb/Kick_-_knee_strike.glb` | `Kick_-_knee_strike` | 0.8s | 66 | 2.38 MB | Ataque de chute/joelhada (Three.js/WebGL direto) |
| `glb/Kick_-_lead_roundhouse_right.glb` | `Kick_-_lead_roundhouse_right` | 3.267s | 66 | 2.48 MB | Ataque de chute/joelhada (Three.js/WebGL direto) |
| `glb/finalizacao.glb` | `Block_-_right_low` | 2.867s | 66 | 2.46 MB | Nome original: 'finalizacao .glb' (tinha espaço no fim). Nome interno do clipe glTF: 'Block_-_right_low'. |

> **Atenção:** `glb/finalizacao.glb` foi renomeado de `"finalizacao .glb"` (tinha espaço antes de `.glb`, o que gera 404 em URLs web). O clipe interno se chama `Block_-_right_low` (`2.867s`) — confira visualmente antes de mapear como finalização.

## Como usar os arquivos `.ueanim`

Todos os `92` arquivos `.ueanim` usam o cabeçalho binário `UEFORMAT` / `UEANIM`:

1. **Blender**: instale o add-on gratuito **UEFormat** (`io_scene_ueformat`), importe o esqueleto base UE4 Mannequin e depois importe os `.ueanim` desejados para exportar em `.glb`, `.fbx` ou banco compacto de quatérnios.
2. **Pares `AM_*` vs `AS_*`**: o pacote original traz pares `AM_*` (*AnimMontage*) e `AS_*` (*AnimSequence*) com tamanhos idênticos. Ao integrar no jogo, **escolha apenas os `AS_*`** (ou `AM_*`) para não duplicar clipes.
3. **Pares `_A` / `_B`**: em `combat_counters/`, `combat_finishers/unarmed/` e reações de takedown, `_A` é o **atacante** e `_B` (ou `*Reaction`) é o **defensor/vítima**. Dispare ambos sincronizados no mesmo frame e distância relativa.
4. **Orientação e Root Motion**: verifique deslocamento horizontal do osso `pelvis`/`root` e aplique extração de root-motion em golpes de longa distância (`strikes_long_range/`) e `Lunge` para que os personagens não deslizem nem atravessem um ao outro.
