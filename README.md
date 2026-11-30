# Cubo de madeira com mapeamento UV no OpenCV

Protótipo de visualização de embalagens feito com OpenCV, NumPy e Matplotlib. A partir de duas texturas de madeira e de dois rótulos com fundo, o código recorta os rótulos, organiza as seis faces de um cubo em um atlas UV e desenha o cubo montado em três vistas, para comparar com a planificação. Em qualquer ponto da imagem final é possível refazer o caminho imagem fonte → texel → coordenada UV → pixel.

Trabalho desenvolvido para a disciplina **Computação gráfica e realidade virtual**, **Universidade Salvador(UNIFACS)**, sob orientação do professor **Joberto Sergio Barbosa Martins**.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://github.com/Pedrohxxz/Cubo_UV/blob/main/src/cubo_uv.ipynb)

## Equipe

- PEDRO HENRIQUE DE OLIVEIRA CARVALHO
- PEDRO HENRIQUE FERNANDES SANTOS
- FELIPE BORGES DOS SANTOS
- MATEUS REBOUÇAS GUIRRA
- JORGE EDUARDO PINHEIRO OLIVEIRA FILHO
- VICTOR LEÔNCIO DOS SANTOS PEREIRA

## O que o projeto faz

O notebook segue as fases do enunciado:

| Fase | Conteúdo |
|---|---|
| 1 | Coordenadas dos 8 vértices e das 6 faces do cubo em NumPy; duas madeiras procedurais (carvalho e nogueira) com variantes de tonalidade em HSV; tratamento da transparência |
| 2 | Segmentação dos rótulos preservando os recortes internos (furos), com conferência por Canny e contornos |
| 3 | Atlas UV com as seis ilhas, colagem dos rótulos (posição, rotação e escala), comparação dos modos repeat, clamp e mirror e quadriculado de orientação |
| 4 | Projeção 3D → 2D com transformações compostas, calculada em NumPy e conferida com `cv2.projectPoints` |
| 5 | Renderização com `warpPerspective` e `fillConvexPoly`, descarte de faces ocultas, algoritmo do pintor e dois sombreamentos (Lambert flat e Blinn-Phong) |
| 6 | Verificação dos centros dos texels, comparação entre nearest e bilinear e diferença de cor (ΔE) nas arestas |
| 7 | Resumo, conclusões e geração dos arquivos de saída |  

## Como executar

**No Google Colab (mais simples).** Clique no botão "Abrir no Colab" acima, vá em *Ambiente de execução → Executar tudo* e aguarde. Nenhum arquivo precisa ser enviado, porque as texturas e os rótulos são gerados pelo próprio código. Ao final, a última célula salva tudo na pasta `saidas/` e inicia o download de um `.zip`.

**Localmente.** São necessários Python 3 e as bibliotecas abaixo:

```bash
pip install opencv-python numpy matplotlib pandas jinja2 ipython jupyter
jupyter notebook cubo_uv.ipynb
```

O notebook foi executado com OpenCV 4.10 e 5.0. O trecho de download do `.zip` só funciona no Colab; fora dele, os arquivos ficam apenas na pasta `saidas/`.

## Rótulos sintéticos e fotos reais

Por padrão, os dois rótulos são imagens desenhadas pelo próprio código, com fundo, furos internos e transparência. Isso dá um gabarito exato e permite medir o recorte com IoU e distância chamfer. Para usar fotos reais, basta indicar os caminhos no início do notebook:

```python
FOTOS_ROTULOS = {"A": "caminho/foto_a.jpg", "B": "caminho/foto_b.jpg"}
```

Com fotos não há gabarito, então o IoU e o chamfer não são calculados e o recorte é avaliado visualmente.

## Principais resultados

Valores da execução entregue, com os rótulos sintéticos:

| Verificação | Resultado |
|---|---|
| IoU do recorte com os furos preservados | 0,982 (rótulo A) e 0,981 (rótulo B) |
| IoU usando só o contorno externo | 0,882 (A) e 0,906 (B) |
| Diferença entre NumPy e `cv2.projectPoints` | da ordem de 10⁻¹³ px |
| ΔE médio nas 12 arestas, madeira sólida (bake 3D) | 1,71 |
| ΔE médio nas 12 arestas, mesma imagem colada em cada face | 10,49 |
| Erro nos centros dos texels (nearest e bilinear) | 0 |

A paleta de cores extraída por k-means pode variar um pouco de uma execução para outra, porque os centros iniciais são aleatórios. Isso não afeta o recorte.

## Arquivos gerados

Dentro de `saidas/` o notebook salva, entre outros:

- as texturas de madeira e suas variantes (`f1_*`);
- as máscaras, os contornos e as versões RGBA dos rótulos (`f2_*`);
- o atlas UV, a planificação e a comparação de repeat, clamp e mirror (`f3_*`);
- as três vistas do cubo com os dois sombreamentos e a comparação com a planificação (`f5_*`);
- a comparação de filtros, a verificação das arestas e o rastreamento pixel → UV → texel (`f6_*`);
- `metricas.json`, com todas as métricas e os parâmetros do cubo e da câmera.

## Limitações

- A segmentação foi testada apenas em rótulos sintéticos, com fundo de cor suave. Em fotos com sombras ou textura de papel o resultado pode ser pior.
- O algoritmo do pintor, com a profundidade média de cada face, só é seguro para objetos convexos como o cubo.
- A iluminação não inclui sombras projetadas, e o ΔE usado é o de 1976, o mais simples.

