# Próxima etapa: motor automático e IA

A interface atual foi mantida separada do futuro motor para não misturar movimentação visual com regras oficiais.

Integração planejada:
1. Adicionar `ocgcore-wasm` como dependência de build e confirmar compatibilidade no navegador Safari/iOS.
2. Empacotar uma versão compatível do banco de dados de cartas e dos scripts Lua, respeitando licenças e avisos.
3. Criar um adaptador JS para `createDuel`, `startDuel`, `duelProcess`, leitura de mensagens e respostas do motor.
4. Mapear mensagens do motor para a interface: compra, invocação, seleção, corrente, batalha, dano e fim do duelo.
5. Implementar um bot separado que escolha respostas legais usando apenas as informações que o oponente pode ver.
6. Testar cartas e interações por formato/banlist; não presumir que uma IA genérica conhece todos os combos de todos os decks.

O motor WASM não é, sozinho, a IA: ele executa as regras e scripts; o bot precisa decidir quais ações tomar.
