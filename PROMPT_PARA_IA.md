# Prompt para Outra IA Integrar as Animações no Jogo

Copie e cole o bloco abaixo na IA que vai integrar este repositório no jogo:

```text
Integre as animações do repositório https://github.com/veov8698-spec/karate-aniamcoes-lutas-.git no meu jogo de luta.

Antes de alterar qualquer arquivo:
1. Leia README.md, ANIMATIONS_MANIFEST.json e MODELS_MANIFEST.json na raiz do repositório.
2. Modelos 3D disponíveis em models/:
   - models/touro_sosay_yoyama.glb (11.37 MB, já rigado com 50 ossos Tripo quadrúpede, sem animações).
   - models/sosai_boss.glb (5.71 MB, 100k tris, texturas 2K, sem rig — otimizado para WebGL/Three.js; precisa de rigging antes de aplicar animações).
   - models/source/SOSAI_BOSS.fbx (109.43 MB via Git LFS — fonte original 1.49M faces / 4K).
3. Separe claramente os 2 formatos de animação:
   - glb/ (5 arquivos prontos para Three.js/GLTFLoader, esqueleto de 66 ossos estilo UE4: root, pelvis, spine_01..03, neck_01, Head...).
     Nota: glb/finalizacao.glb contém internamente o clipe "Block_-_right_low" (2.867s) — confirme visualmente antes de usá-lo como finalização.
   - ueanim/ (92 arquivos UEFORMAT/UEANIM do FreeflowCombatSystem). Use Blender + add-on UEFormat (io_scene_ueformat) para convertê-los para GLB/FBX ou para o banco binário de quatérnios do jogo antes do runtime.
3. Evite duplicações:
   - Use apenas os arquivos AS_* (AnimSequence) ou apenas AM_* (AnimMontage), nunca os dois juntos.
4. Pares sincronizados:
   - Em ueanim/combat_counters/ e ueanim/combat_finishers/unarmed/, _A é o atacante e _B é o defensor. Reproduza ambos sincronizados no mesmo frame inicial, ajustando a distância frontal entre os lutadores.
   - Em ueanim/combat_ground_takedown/, combine AM/AS_GroundTakedown* com os correspondentes *Reaction em ueanim/combat_hit_reactions/.
5. Retargeting e física:
   - Mapeie os ossos do esqueleto UE4 para o rig dos lutadores usando delta retargeting em espaço de mundo (preservando T-pose vs A-pose).
   - Atenção às mãos/dedos: se o modelo 3D não tiver dedos alinhados com os ossos index/middle/ring/pinky/thumb, não aplique pesos de dedo nos ossos desalinhados para evitar esticamento da malha.
   - Extraia root motion de pelvis/root nos ataques de avanço (strikes_long_range/, Lunge) e aplique colisão sólida entre os corpos para impedir atravessamento.
   - Defina janelas de hit (startup, active, recovery) e osso atacante real (hand_l/r, lowerarm_l/r, calf_l/r, foot_l/r, ball_l/r) para cada clipe integrado.
6. Valide tudo:
   - Teste cada animação visualmente (locomoção em 8 direções, idle, chutes GLB, counters, takedown, finisher e hit reactions).
   - Garanta build limpo sem erros e relate exatamente quais clipes foram integrados e quais precisaram de ajuste.
```
