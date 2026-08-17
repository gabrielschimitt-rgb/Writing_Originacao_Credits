# writing-credits

Plugin do time de **Originação de Créditos** com skills de UX writing complementares ao Aleph.

## Skills incluídas

- **aleph-creditos** — diretrizes de nomenclatura da área (seção "Empréstimos" em pt-BR, sección "Créditos" em es-AR/es-MX), termos de domínio (cuotificación, diferimiento, parcelamento) e regras de estilo já validadas com o time. Requer o skill `aleph` instalado para funcionar (o Aleph cuida das foundations, glossários e specs de componentes; este plugin só adiciona as regras específicas do time).

Esse plugin foi estruturado para crescer: novas skills do time podem ser adicionadas em `skills/` seguindo o mesmo padrão (uma pasta por skill, com um `SKILL.md`).

## Adicionar uma nova skill

1. Crie uma pasta em `skills/nome-da-skill/`.
2. Adicione um `SKILL.md` com frontmatter `name` e `description`.
3. Abra um PR.

Não é necessário editar `plugin.json` ou `marketplace.json` para adicionar uma skill nova — plugins descobrem tudo dentro de `skills/` automaticamente.

## Instalar e atualizar

Veja o `README.md` na raiz do repositório para o passo a passo de instalação e atualização via marketplace.
