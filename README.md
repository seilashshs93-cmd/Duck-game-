# DUCK GAME 360 — Full Source Pack
Projeto 2D original, solo contra bots, resolução lógica 1280x720.

## Incluído
- Código C++ com loop de jogo, movimento, salto, projéteis, bot, vida, fases e reinício.
- Spritesheets originais de jogador e bot (4 frames por linha: idle/run/jump).
- 3 arenas de fundo e arte de título.
- Sons WAV originais: pulo, tiro, dano, coleta e música de arena.
- GitHub Actions para compilar o protótipo Linux e publicar artefato.

## Android / GitHub Codespaces
1. Extraia este ZIP e envie todo o conteúdo para o repositório `DUCK-GAME-360`.
2. Abra Code → Codespaces → Create codespace.
3. Terminal:
   `sudo apt-get update && sudo apt-get install -y cmake g++ libsdl2-dev libsdl2-mixer-dev`
   `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`
   `cmake --build build --parallel 2`
4. O workflow Actions compila e publica `duck-game-linux-prototype.tar.gz`.

## XEX Xbox 360
O código atual usa SDL2/SDL_mixer para protótipo Linux. Isso NÃO é um XEX Xbox 360.
Para gerar XEX é necessário portar a camada de plataforma/renderização/áudio/input para APIs
suportadas pela distribuição específica do XSDK, configurar compilador/linker Xbox e executar
num runner que tenha esse toolchain instalado. O XSDK proprietário não está incluído.
Não há como prometer XEX funcional sem compilar e testar com essa toolchain.

## Teclas protótipo
Setas/A-D: mover | Espaço: pular | X: disparar | P: pausar | Enter: iniciar | R: reiniciar após fim.
O suporte ao controle Xbox no alvo nativo ainda precisa ser integrado.
