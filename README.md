# YGO Combo Duel

Projeto independente de simulador de Yu-Gi-Oh! para navegador, adaptado para iPhone/Safari e desktop.

## O que esta versão já faz

- Busca cartas e imagens pela API pública YGOPRODeck.
- Construtor simples de Deck Principal e Deck Extra.
- Campo manual com zonas, mão, LP, fases, Cemitério e Banidas.
- Salva o deck localmente no navegador.
- Importa e exporta arquivos `.ydk` (Main e Extra; Side Deck é ignorado nesta versão).
- Simula uma mão inicial de 5 cartas.
- Calcula a chance de comprar pelo menos uma cópia de uma carta na mão inicial.
- PWA básica: pode ser adicionada à tela inicial e os arquivos principais ficam em cache.
- Deploy automático no GitHub Pages a cada atualização na branch `main`.

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub, por exemplo `ygo-combo-duel`.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **GitHub Actions**.
5. Aguarde o workflow `Deploy to GitHub Pages` terminar.
6. Abra o endereço publicado que aparece em **Settings → Pages**.
7. No iPhone, abra o endereço no Safari, toque em Compartilhar e escolha **Adicionar à Tela de Início**.

## Limites importantes desta versão

Este ainda é um simulador manual com ferramentas de treino, não um duelo automático completo. Efeitos, correntes, invocações e decisões do oponente ainda não são resolvidos por um motor de regras. O próximo grande módulo é integrar um motor compatível com OCGCore/WebAssembly, o banco de dados de cartas e os scripts Lua correspondentes; depois disso será possível construir uma IA que jogue usando o estado real do duelo. Não é correto apresentar uma IA simples de JavaScript como se fosse o motor completo do YGO Lab.

Referências técnicas para a próxima etapa:
- EDOPro / Project Ignis: https://github.com/edo9300/edopro
- OCGCore em WebAssembly: https://github.com/n1xx1/ocgcore-wasm
- Scripts de cartas Project Ignis: https://github.com/ProjectIgnis/CardScripts

Antes de redistribuir componentes externos, confira e preserve as licenças de cada projeto. O EDOPro e a coleção de scripts Project Ignis têm licenças próprias; este projeto não é afiliado à Konami nem ao Project Ignis.
