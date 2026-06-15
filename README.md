# natdesigner Design Pack

Pacote de skills de design para o Claude Code, por [@natdesigner](https://instagram.com/natdesigner).

Inclui 4 skills:

| Skill | O que faz |
|---|---|
| **emil-design-eng** | Filosofia de polish de UI, design de componentes e detalhes de animação (Emil Kowalski). |
| **impeccable** | Refino completo de interfaces frontend: audit, polish, layout, tipografia, motion, design systems. |
| **ui-ux-pro-max** | Inteligência de UI/UX para web e mobile — 50+ estilos, 161 paletas, 57 pares de fontes, 10 stacks. |
| **design-taste-frontend-v1** | Design anti-genérico para landing pages, portfolios e redesigns — infere a direção certa e entrega interfaces que não parecem template. |

## Como instalar

No Claude Code, adicione o marketplace e instale o plugin:

```
/plugin marketplace add natdesigner/natdesigner-design-pack
/plugin install design-pack@natdesigner-design-pack
```

### Instalação local (sem GitHub)

Se você só quer testar a partir desta pasta:

```
/plugin marketplace add /caminho/para/natdesigner-design-pack
/plugin install design-pack@natdesigner-design-pack
```

## Já tem alguma dessas skills instalada?

Instalar o plugin **não quebra nada** — é seguro. Mas se você já tinha uma destas
skills solta em `~/.claude/skills/` (instalada na mão ou via `npx skills add`), ela
vai ficar **duplicada**: o Claude Code passa a ver duas skills com o mesmo nome
(uma sua + uma do plugin) e pode avisar de conflito, escolhendo uma delas pra usar.

Não dá erro, mas pra evitar confusão escolha uma fonte só. O mais prático é manter
pelo plugin e remover a versão solta:

```
rm -rf ~/.claude/skills/NOME-DA-SKILL
```

Assim você atualiza tudo de uma vez com `/plugin marketplace update`.

## Como atualizar

```
/plugin marketplace update natdesigner-design-pack
```

## Estrutura

```
natdesigner-design-pack/
├── .claude-plugin/
│   └── marketplace.json      ← lista de plugins deste marketplace
├── plugins/
│   └── design-pack/
│       ├── .claude-plugin/
│       │   └── plugin.json   ← metadados do plugin
│       └── skills/           ← as 4 skills, intactas
└── README.md
```
