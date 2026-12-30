# Specification-Translator

## Contexto
Sistema web que transforma a descrição ou o protótipo de uma pessoa leiga em especificação e kit de desenvolvimento. A especificação completa está em `especificacao.md`.

## Tecnologia
- Python com Django, templates HTML e CSS próprio. Banco SQLite.
- IA: SDK oficial `anthropic`. Modelo na constante MODELO_IA, padrão `claude-sonnet-5-6`.
- A chave vem da variável de ambiente ANTHROPIC_API_KEY (arquivo `.env`, fora do Git). Ela nunca vai para o código nem para o navegador.
- Toda chamada ao modelo fica em um único módulo (`tradutor/ia.py`).
- MODO_SIMULADO=1 devolve respostas de exemplo sem chamar a API. Os testes usam sempre esse modo.
- As instruções do tradutor ficam em `tradutor_skill/` (SKILL.md e references/) e são lidas pelo servidor.

## Perfis e dados
- Visitante: boas-vindas, criar conta, entrar.
- Usuário: tudo sobre as próprias especificações. Toda consulta filtra pelo dono.
- Entidades: Conta, Especificação, Arquivo enviado (só nome, tipo, tamanho e texto extraído), Pergunta, Saída.

## Interface
- Português do Brasil, frases curtas, sem jargão. Funciona no celular.
- Cores: #563B74 (botões e títulos), #9B7DBD (destaques), #DDA333 (ações secundárias), #F7F0E5 (fundo), #49301F (texto).
- Mascote SpecT em `static/spect/`. Não redesenhe nem altere as imagens. Use texto alternativo.
  boas-vindas: tela inicial | pensando: análise | trabalhando: geração | comunicacao: perguntas e ajuda | ideia: sugestões | sucesso: concluído | resultado: entrega | apresentando-interface: visão geral | descansando: espera e listas vazias
- Antes de avançar de etapa, mostre um resumo com "Confirmar" e "Voltar".
- Ação demorada mostra progresso e desabilita o botão. Erro explica o motivo e permite tentar de novo.

## Como trabalhar
- Faça só o que o prompt pede.
- Valores ajustáveis ficam em constantes nomeadas em `settings.py`.
- Escreva testes para os critérios de aceite e rode-os.
- Ao terminar, liste cada critério como atendido ou não atendido e explique como rodar o app.
