# Hitman: Blood Money — Tradução PT-BR

Tradução de Hitman: Blood Money para português do Brasil. Este repositório reúne materiais do projeto e uma release com o pacote instalável para a edição GOG 1.2.

## Conteúdo da tradução

A tradução abrange menus, controles, mapas, objetivos, briefings, tutoriais, inventário, equipamentos, fichas, créditos e jornais, além de legendas nativas de vídeo e datas nas cenas. Foram conferidas 262 entradas de legendas e datas.

O pacote inclui legendas para 590 falas em 174 cenas das 13 missões: 582 pelo complemento e oito com legendas preexistentes. As vozes originais em inglês são preservadas.

## Compatibilidade

Os arquivos foram verificados na edição GOG 1.2, build 52046562530013066. A compatibilidade com a versão Steam não foi confirmada.

## Download e instalação

Baixe o ZIP da [release GOG 1.2](https://github.com/OneRim/hitman-blood-money-pt-br/releases/tag/gog-1.2). Os arquivos de código-fonte gerados pelo GitHub não são o pacote instalável.

1. Feche o jogo e extraia o ZIP.
2. Abra a pasta raiz do jogo, onde estão `HitmanBloodMoney.exe` e `Scenes`.
3. Faça backup dos arquivos que serão substituídos, incluindo `binkw32.dll` e `binkw32_real.dll` se já existirem.
4. Copie `Scenes`, `bink32hook`, `binkw32.dll` e `binkw32_real.dll` para a raiz do jogo; mescle as pastas e substitua os arquivos quando solicitado.
5. Inicie o jogo e ative a opção Legendas.

Para desinstalar, restaure os backups e remova os arquivos adicionados pela tradução. Consulte também o Leia-me incluído no ZIP.

## Organização do repositório

- `lotes/` — arquivos de trabalho da tradução em lotes.
- `estilo.md` — orientações de estilo.
- `glossario.jsonl` — glossário do projeto.

## Créditos

- **Projeto, direção da localização e revisão em jogo:** Romoaldo Cordeiro dos Santos Júnior (OneRim).
- **Apoio à tradução, processamento e validação:** Codex da OpenAI.
- **Complemento de legendas nas missões:** AophMiSaki — [projeto no GitHub](https://github.com/AophMiSaki/Hitman-BloodMoney-utf8-support-and-LOC_Translator).
