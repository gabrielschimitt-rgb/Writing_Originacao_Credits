---
name: aleph-creditos
description: Diretrizes complementares ao skill Aleph para copy da área de Créditos/Empréstimos (lending) do Mercado Pago/Mercado Libre. Usar sempre em conjunto com o skill "aleph" ao escrever ou revisar textos sobre cuotificación, diferimiento, parcelamento, crédito ou empréstimo.
---

# Aleph — Diretrizes de Créditos/Empréstimos

Este skill complementa o skill **aleph** (UX writer do Mercado Libre / Mercado Pago). Sempre que for gerar, revisar ou traduzir copy relacionado à área de crédito/empréstimo (cuotificación, diferimiento, parcelamento, límite de crédito, contratación, etc.), siga este processo:

1. Invoque o skill `aleph` normalmente (foundations, componente, glosário, self-evaluation) para toda a base de UX writing.
2. Aplique, por cima das regras do Aleph, as diretrizes de terminologia abaixo, específicas do time de Créditos/Empréstimos. Essas diretrizes têm prioridade sobre qualquer termo genérico do Aleph quando houver conflito relacionado ao nome da área.

## Nomenclatura da área por país/idioma

- **pt-BR (Brasil):** a área se chama **seção "Empréstimos"** — sempre com "seção" (não "área", não "sección") e "Empréstimos" com E maiúsculo, entre aspas.
  - Exemplo: `Revise mais na seção "Empréstimos".`
- **es-AR (MLA — Argentina) e es-MX (MLM — México):** a área se chama **sección "Créditos"** — sempre "sección" (não "seção", não "área") e "Créditos" entre aspas.
  - Exemplo: `Revisá más en la sección "Créditos".`
  - Exemplo MX: `Revisa más en la sección "Créditos".`

## Termos do domínio (referência rápida)

- **es-AR:** cuotificar / cuotificación / cuota(s) / crédito
- **es-MX:** diferir / diferimiento / crédito
- **pt-BR:** parcelar / parcelamento / empréstimo (não usar "crédito" no lugar de "empréstimo" em pt-BR — confirmado com o time)

## Notas de estilo já validadas com o time (aplicar quando relevante)

- Preferir **"revisar"** a **"verificar"** para ações de checar informação (mais natural, menos formal).
- Sempre usar artigo antes do termo da operação: "para la cuotificación" / "para el diferimiento" / "para o parcelamento" (nunca "para cuotificación" sem artigo).
- "Se quiser" (pt-BR) / "si querés" (AR) / "si quieres" (MX): usar quando há **uma única ação opcional** sendo oferecida.
- "Se preferir" (pt-BR) / "si preferís" (AR) / "si prefieres" (MX): usar quando há **duas ou mais opções** reais disponíveis na tela (ex.: dois botões, como "ir ao detalhe" vs "ir ao início").
- Futuro perifrástico é obrigatório em es-AR ("vamos a avisarte", nunca "te avisaremos"); em es-MX o futuro simples é natural ("te avisaremos").

## Como usar este skill

Sempre que o pedido envolver copy de crédito/empréstimo, gere o conteúdo seguindo o Aleph e depois confira o resultado contra as regras acima antes de entregar. Se novas diretrizes específicas desse time forem definidas no futuro, este arquivo deve ser atualizado (via pull request) para incorporá-las.

## Como o time pode manter isso atualizado

1. Faça um fork ou branch deste repositório.
2. Edite este `SKILL.md` com a nova diretriz, seguindo o mesmo formato das seções acima.
3. Abra um PR para revisão do time de conteúdo/UX writing.
4. Depois do merge, quem já instalou o plugin `writing-credits` a partir deste marketplace sincroniza a nova versão (ver README do plugin).
