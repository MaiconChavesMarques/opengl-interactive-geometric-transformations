# opengl-interactive-geometric-transformations
Interactive OpenGL scene with multiple 2D and 3D objects applying geometric transformations (translation, rotation, scaling) via keyboard input.

<p align="center">
  <img src="https://github.com/MaiconChavesMarques/opengl-interactive-geometric-transformations/blob/main/Imagens/foto.png">
</p>

# Manipulação de Objetos

## Seleção do Objeto

Pressione um número no teclado para selecionar o objeto que deseja manipular:

| Tecla | Objeto |
|-------|--------|
| `0` | Parede de Fundo |
| `1` | Chão |
| `2` | Paredes Laterais |
| `3` | Teto |
| `4` | Bateria |
| `5` | Pessoa |
| `6` | Microfone |
| `7` | Caixa de Som |
| `8` | Guitarra |

---

## Comandos de Transformação

Após selecionar o objeto, use as teclas abaixo:

### Translação (mover)
| Tecla | Ação |
|-------|------|
| `→` / `←` | Move no eixo X (direita/esquerda) |
| `↑` / `↓` | Move no eixo Y (cima/baixo) |
| `K` / `L` | Move no eixo Z (frente/trás) |

### Escala
| Tecla | Ação |
|-------|------|
| `S` | Aumenta o tamanho |
| `A` | Diminui o tamanho |

### Rotação
| Tecla | Ação |
|-------|------|
| `Z` / `X` | Rotaciona no eixo X |
| `C` / `V` | Rotaciona no eixo Y |
| `B` / `N` | Rotaciona no eixo Z |

---

## Comandos Globais

| Tecla | Ação |
|-------|------|
| `P` | Alterna entre modo sólido e modo aramado (*wireframe*) |
| `R` | Recarrega todos os objetos para os valores iniciais |
| `I` | Imprime no terminal o estado atual de todos os objetos (posição, ângulos e escala) |
