# content-creator

## Donos do processo
- Superpowers conduz spec, plano, TDD e fechamento do branch. Não usar plan mode.
- backend-design é só checklist técnico durante plano e código; não inicia processo próprio.
- Só uma skill de design visual ativa por vez.
- Revisão final do branch: /code-review, depois /security-review, antes de merge ou PR.

## Arquitetura
- Clean Architecture: dependências apontam para dentro (adaptadores → aplicação → domínio).
- Domínio e aplicação não importam framework, SDK, banco nem rede.
- Interfaces (portas) só para dependências externas; ficam na aplicação.
- Validar entradas externas nos adaptadores; regras de negócio e autorização ficam no domínio e na aplicação.
- Segredos são lidos só na composição e nunca vão para log.
- Não criar camada, interface ou DTO sem uso concreto.
