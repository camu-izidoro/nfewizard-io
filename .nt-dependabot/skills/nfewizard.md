---
name: nfewizard-conventions
description: Convenções do nfewizard-io para o agente seguir
---
# Convenções do nfewizard-io

- Biblioteca TypeScript (ESM). Os tipos de entrada da NF-e ficam em `src/core/types/NFEAutorizacao.ts` e espelham a estrutura do XML: o nome de cada propriedade é o nome da tag (por exemplo, `ICMSTot`, `vNF`), e grupos viram tipos próprios.
- Ao adicionar grupos novos da NT, crie tipos novos seguindo o mesmo padrão de nomenclatura do arquivo e referencie-os no tipo pai, na posição correspondente à ordem do XSD.
- Grupos e campos opcionais no XSD (`minOccurs="0"`) devem ser propriedades opcionais (`?`), para não quebrar quem já usa a biblioteca.
- Não altere os schemas em `src/resources/schemas/`: eles já são atualizados a partir do pacote oficial.
- A verificação roda `tsc --noEmit`: o código precisa compilar. Não adicione dependências.
