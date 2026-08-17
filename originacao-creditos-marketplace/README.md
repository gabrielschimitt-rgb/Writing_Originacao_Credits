# Marketplace — originacao-creditos

Este repositório hospeda um marketplace de plugins para o time de **Originação de Créditos**, consumível no Claude / Cowork.

## Estrutura

```
.claude-plugin/
  marketplace.json        # catálogo do marketplace
plugins/
  writing-credits/        # plugin com as skills de UX writing do time
    .claude-plugin/
      plugin.json
    skills/
      aleph-creditos/
        SKILL.md
    README.md
```

## Como instalar (uma vez, por pessoa)

No Claude (chat ou Claude Code), rode:

```
/plugin marketplace add gabrielschimitt-rgb/Writing_Originacao_Credits
/plugin install writing-credits@originacao-creditos
```

Se aparecer a mensagem "Run /reload-plugins to activate.", rode também:

```
/reload-plugins
```

## Como atualizar depois de mudanças no repositório

Quando alguém mergear um PR com uma nova diretriz ou skill, quem já instalou o plugin deve sincronizar a nova versão do marketplace. O comando pode variar de versão para versão do Claude Code — se `/plugin update` não existir na sua versão, remova e adicione o marketplace de novo:

```
/plugin marketplace remove originacao-creditos
/plugin marketplace add gabrielschimitt-rgb/Writing_Originacao_Credits
/plugin install writing-credits@originacao-creditos
```

## Como contribuir com uma nova diretriz

1. Crie uma branch a partir da `main`.
2. Edite `plugins/writing-credits/skills/aleph-creditos/SKILL.md` (ou crie uma nova skill em `plugins/writing-credits/skills/`).
3. Abra um Pull Request para revisão do time.
4. Depois do merge, avise o time para sincronizar (passo "Como atualizar" acima).
