# YGO Combo Duel — Master Edition

Simulador independente de Yu-Gi-Oh! para navegador com layout inspirado no *Yu-Gi-Oh! Master Duel*, adaptado para iPhone/Safari e desktop.

## Funcionalidades principais

- **Tabuleiro Oficial Completo:** Zonas Extra Monster (EMZ esquerda e direita), Zonas de Campo, 5 Zonas de Monstros Principais, 5 Zonas de Magia/Armadilha, Deck, Deck Extra, Cemitério (GY) e Banidas.
- **Inspetor de Cartas:** Visualização de arte ampliada, ATK/DEF, Nível/Rank/Link, Atributo, Tipo e texto completo do efeito.
- **Menu Contextual Rápido:** Invocar em Ataque/Defesa, Baixar (Set), mudar posição (ATK/DEF), virar (Flip), adicionar marcadores (Counters), anexar materiais Xyz (Overlay) e mover entre zonas.
- **Cálculo de Batalha e LP:** Resolução automática de combates entre monstros ou ataques diretos com desconto automático de Pontos de Vida.
- **Construtor de Deck & .ydk:** Suporte completo a Main, Extra e Side Deck com persistência local, importação e exportação `.ydk`.
- **Ferramentas de Treino:** Simulador de mão inicial de 5 cartas, gerador de Tokens, moeda/dado D6, invocação de monstro alvo no campo oponente e cálculo exato de probabilidade hipergeométrica.
- **PWA & GitHub Pages:** Instalável na tela inicial (iOS/Android/Desktop) com deploy automático via GitHub Actions.

## Como publicar no GitHub Pages

1. Extraia o conteúdo deste ZIP e envie todos os ficheiros (incluindo a pasta oculta `.github`) para a raiz do seu repositório no GitHub na branch `main`.
2. No repositório, acesse **Settings → Pages**.
3. Em **Build and deployment → Source**, selecione **GitHub Actions**.
4. Aguarde o workflow `Deploy to GitHub Pages` concluir e abra o link publicado.

## Aviso legal

Imagens e dados das cartas fornecidos pela API pública YGOPRODeck. Projeto independente de fã, sem vínculo oficial com a Konami.
