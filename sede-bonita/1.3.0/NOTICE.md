# Sede 3D bonita: origem e licença dos modelos

Todos os modelos deste pacote estão em domínio público, pela **CC0 1.0 Universal**
(<https://creativecommons.org/publicdomain/zero/1.0/>). Foram baixados dos sites oficiais dos autores em 05/12/2026. Os
arquivos de `assets/` foram gerados a partir dos arquivos originais por `scripts/preparar-sede-bonita.mjs`, que junta os
modelos, poda o que não é usado e enxuga as animações. Não há modelo de outra origem.

O corpo de proporção normal e a roupa (camisa, calça e sapato) **não vêm de arquivo**: são calculados no navegador, a partir
do corpo "Superhero" abaixo, por código nosso (`src/motor/roupa.ts`). O corpo "Regular" do mesmo autor não está na versão
livre (*Standard*) do pacote, só na paga (*Source*), e por isso não foi usado.

Os autores não exigem crédito. Mesmo assim, o crédito vai abaixo.

| Arquivo do pacote | Conteúdo | Origem (arquivo original) | Autor e fonte oficial | Licença |
|---|---|---|---|---|
| `assets/corpo-masculino.glb` | corpo humano com esqueleto (proporção "Superhero", afinada no navegador para a proporção normal), olhos e sobrancelha | `Base Characters/Godot - UE/Superhero_Male_FullBody.gltf` | Quaternius, *Universal Base Characters [Standard]*: <https://quaternius.com/packs/universalbasecharacters.html> (download em <https://quaternius.itch.io/universal-base-characters>) | CC0 1.0 (`License_Standard.txt` do pacote) |
| `assets/corpo-feminino.glb` | idem, corpo feminino | `Base Characters/Godot - UE/Superhero_Female_FullBody.gltf` | idem | CC0 1.0 |
| `assets/T_Eye_Brown.png` | textura dos olhos dos dois corpos (fica fora do `.glb`: a página não aceita imagem por `blob:`) | `Base Characters/Godot - UE/T_Eye_Brown.png` | idem | CC0 1.0 |
| `assets/cabelos.glb` | cabelos e barba: `Hair_SimpleParted`, `Hair_Long`, `Hair_Buns`, `Hair_Buzzed`, `Hair_BuzzedFemale`, `Hair_Beard` | `Hairstyles/Origin at 0/glTF (Godot)/<nome>.gltf` | idem | CC0 1.0 |
| `assets/manequim-animacoes.glb` | esqueleto do manequim e os clipes `Idle_Loop`, `Walk_Loop`, `Sitting_Enter`, `Sitting_Exit`, `Sitting_Idle_Loop`, `Sitting_Talking_Loop`, `Idle_Talking_Loop` e `Interact` | `Unreal-Godot/UAL1_Standard.glb` | Quaternius, *Universal Animation Library [Standard]*: <https://quaternius.itch.io/universal-animation-library> (visualizador em <https://quaternius.com/animviewer.html>) | CC0 1.0 (`License.txt` do pacote) |
| `assets/mobilia.glb` | 26 móveis: `desk`, `chairDesk`, `computerScreen`, `computerKeyboard`, `computerMouse`, `laptop`, `pottedPlant`, `plantSmall1`, `plantSmall2`, `bookcaseOpen`, `books`, `loungeSofa`, `loungeChair`, `tableCoffee`, `kitchenBar`, `kitchenCoffeeMachine`, `kitchenFridgeSmall`, `stoolBar`, `rugRectangle`, `rugRound`, `lampRoundFloor`, `trashcan`, `cardboardBoxClosed`, `sideTable`, `speaker`, `coatRackStanding` | `Models/GLTF format/<nome>.glb` | Kenney, *Furniture Kit (2.0)*: <https://kenney.nl/assets/furniture-kit> | CC0 1.0 (`License.txt` do pacote) |

O resto da cena é geometria própria, gerada no navegador, sem arquivo baixado e sem forma copiada de outro projeto: as
ilhas (chão, terra e rocha), a praça, as pontes, as muretas, os pilares e as pérgolas das salas, árvores, arbustos, postes e
lâmpadas, a cúpula do céu, as nuvens e as estrelas, o farol de "esperando você", telões, faixas de estado, sombras de
contato, iluminação e reflexos (`RoomEnvironment` do three), a lanterna de "tem gente trabalhando" sobre as salas, a
roupa dos personagens (casca gerada do próprio corpo), os efeitos dos eventos (anéis, colunas e brilho de luz, o envelope
do pedido), o rack de servidor, a bancada e o painel de ferramentas das salas e a tela do painel dos subagentes (desenhada
num canvas, sem imagem baixada).
