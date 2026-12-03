# Próxima etapa: motor automático e IA (`ocgcore-wasm`)

A arquitetura atual isola todo o estado do duelo dentro do objeto `state.duel` em `index.html`, facilitando a futura integração com um motor de regras oficiais.

## Roteiro de integração

1. Adicionar `ocgcore-wasm` como dependência de build e validar compatibilidade com Safari/iOS.
2. Empacotar banco de dados SQLite (`cards.cdb`) e scripts Lua compatíveis respeitando as respetivas licenças.
3. Criar adaptador JS para `createDuel`, `startDuel`, `duelProcess` e leitura de mensagens/respostas binárias.
4. Mapear eventos do motor (`MSG_DRAW`, `MSG_SUMMONING`, `MSG_CHAINING`, `MSG_BATTLE`, `MSG_DAMAGE`, etc.) diretamente para `state.duel` e `renderAll()`.
5. Implementar bot oponente restrito apenas às informações públicas/visíveis do estado do duelo.
