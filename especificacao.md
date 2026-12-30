# Especificação · Specification-Translator
Versão 3 · 29/12/2026

Origem: [P] dito por você · [I] sugerido pelo Tradutor · [V] confirmado por você

## PROJETO

### Contexto
Sistema web que transforma a descrição ou o protótipo de uma pessoa leiga em especificação e kit para desenvolver o software. Já existe como skill; agora ganha telas próprias. O mascote SpecT orienta o usuário. [P]

### Perfis
| Perfil | Pode | Não pode | Origem |
|---|---|---|---|
| Visitante | ver boas-vindas, criar conta, entrar | enviar entrada, ver histórico | [I] |
| Usuário | enviar entrada, responder, baixar, ver o próprio histórico, sair | ver especificações de outras pessoas | [P] · limite [I] |

### Entidades
| Entidade | Campos principais | Relações | Origem |
|---|---|---|---|
| Conta | nome, e-mail, senha | tem várias especificações | [I] |
| Especificação | título, etapa, data, versão inicial e final | de uma conta | [I] |
| Arquivo enviado | nome, tipo, tamanho | de uma especificação | [I] |
| Pergunta | texto, sugestão, resposta | de uma especificação | [I] |
| Saída | tipo (especificação, Knowledge, skill, prompt), conteúdo | de uma especificação | [I] |

### Regras do projeto
- Cada etapa pede confirmação antes de avançar. [P]
- Cada pessoa vê somente as próprias especificações. [I]
- Interface em português. [I]
- O usuário escolhe o destino do kit: Lovable ou Claude. [V]
- Os arquivos originais não são guardados; ficam o texto extraído, as respostas e os resultados. [V para os originais, I para o texto extraído]

### Restrições técnicas
- Sistema web. [P]
- Desenvolvimento em Python. [V]
- O sistema é construído com uma ferramenta de código como o Claude Code, não no Lovable. [V]
- A análise usa um modelo de IA: API do Claude, com a chave no servidor. [V]
- TAMANHO_MAXIMO_ARQUIVO = 10 MB. [I]

### Identidade visual
- Roxo escuro #563B74 (botões e títulos), lilás #9B7DBD (destaques), dourado #DDA333 (ações secundárias), creme #F7F0E5 (fundo), marrom #49301F (texto). Cores [P], distribuição [I].
- Tom acolhedor e eficiente. [P]
- SpecT por tela [I, a partir do guia]: boas-vindas = acenando; análise = pensando; geração = digitando; perguntas = balões de conversa; sugestões = lâmpada; concluído = polegares; resultado = painel holográfico.
- O desenho do SpecT não é alterado; só muda a pose. [P]
- Imagem com as 9 poses recebida. [P] Cada pose será recortada em um arquivo próprio, sem redesenho. [I]

## FUNCIONALIDADES

### F1 · Acesso
Cobre: US01 a US04 · Depende de: base
Objetivo: apresentar o sistema e controlar a entrada de cada pessoa.
Não inclui: login social, recuperação de senha (sugerida).

- US01 · Conhecer o sistema: como visitante, quero ver uma tela de boas-vindas com o SpecT, para que eu entenda o que o sistema faz. [P] · resultado [I]
- US02 · Criar conta: como visitante, quero criar uma conta, para que minhas especificações fiquem guardadas. [P]
- US03 · Entrar: como usuário, quero entrar na minha conta, para que eu acesse meu histórico. [P]
- US04 · Sair: como usuário, quero sair da conta, para que ninguém use meu acesso no mesmo aparelho. [P] · resultado [I]

Regras: os critérios da conta aparecem antes do envio [P]; senha com SENHA_MINIMA = 8, uma letra e um número [I]; senha digitada duas vezes [P]; um e-mail por conta [I].

Aceite:
- A1 (US01) Dado um visitante, quando abre o sistema, então vê o SpecT acenando, uma frase sobre o sistema e os botões Entrar e Criar conta.
- A2 (US02) Dado dados válidos, quando confirma a criação, então a conta é criada.
- A3 (US02) Dado senhas diferentes, quando confirma, então aparece o aviso e a conta não é criada.
- A4 (US03) Dado e-mail ou senha errados, quando tenta entrar, então aparece um aviso sem dizer qual está errado.
- A5 (US04) Dado um usuário logado, quando clica em Sair e confirma, então volta às boas-vindas.

### F2 · Envio da entrada
Cobre: US05 a US07 · Depende de: F1
Objetivo: receber o que a pessoa tem sobre o projeto.
Não inclui: áudio, imagens soltas, links.

- US05 · Descrever por texto: como usuário, quero escrever a descrição do meu projeto em uma caixa de texto, para que o sistema a traduza em especificação. [P]
- US06 · Anexar arquivo: como usuário, quero anexar um arquivo .zip, .pdf ou .docx, para que o sistema use o material que já tenho. [P]
- US07 · Entender a recusa: como usuário, quero saber por que minha entrada foi recusada, para que eu consiga corrigi-la. [P]

Regras: texto, arquivo ou os dois [I]; entradas inválidas são formato fora da lista, arquivo acima do limite, arquivo ilegível ou vazio e texto que não descreve um software [I].

Aceite:
- A6 (US05) Dado um texto preenchido, quando confirma o envio, então a análise começa.
- A7 (US06) Dado um .pdf válido, quando anexa, então vê o nome do arquivo e pode removê-lo.
- A8 (US07) Dado um .xlsx, quando anexa, então vê "Formato não aceito" e a lista dos formatos aceitos.
- A9 (US07) Dado um texto sem relação com software, quando envia, então vê o motivo e um exemplo de entrada válida.

### F3 · Perguntas e especificação
Cobre: US08 a US11 · Depende de: F2
Objetivo: gerar a primeira versão, tirar dúvidas e gerar a versão final.
Não inclui: edição manual do texto da especificação.

- US08 · Ver especificação inicial: como usuário, quero ver uma primeira especificação, para que eu confira se o sistema me entendeu. [P] · resultado [I]
- US09 · Responder perguntas: como usuário, quero responder perguntas com sim ou não, para que as dúvidas do meu projeto sejam decididas. [P]
- US10 · Ver especificação final: como usuário, quero receber a especificação atualizada com minhas respostas, para que eu a use no desenvolvimento. [P]
- US11 · Confirmar etapa: como usuário, quero confirmar antes de avançar, para que nada siga sem minha concordância. [P]

Regras: cada pergunta tem botões Sim, Não e Não sei, com a sugestão visível [I]; "Não sei" usa a sugestão [I].

Aceite:
- A10 (US08) Dado um envio aceito, quando a análise termina, então vê a especificação inicial formatada.
- A11 (US09) Dado perguntas abertas, quando toca em uma opção, então ela fica destacada e o contador de respondidas atualiza.
- A12 (US09) Dado uma pergunta sem resposta, quando tenta avançar, então ela é apontada.
- A13 (US10) Dado todas respondidas e confirmadas, quando a geração termina, então a especificação mostra as decisões.
- A14 (US11) Dado o fim de uma etapa, quando clica em avançar, então vê um resumo com Confirmar e Voltar.

### F4 · Kit e downloads
Cobre: US12 e US13 · Depende de: F3
Objetivo: entregar o material para desenvolver.
Não inclui: envio automático para a ferramenta de destino, todos os prompts liberados de uma vez.

- US12 · Receber o kit: como usuário, quero receber o kit de desenvolvimento, para que eu construa o app na ferramenta de destino. [P]
- US19 · Escolher o destino: como usuário, quero escolher entre Lovable e Claude, para que o kit sirva à ferramenta que vou usar. [V]
- US20 · Liberar o próximo prompt: como usuário, quero confirmar que o prompt anterior funcionou, para que eu receba o próximo. [V]
- US13 · Baixar saídas: como usuário, quero baixar cada saída separadamente, para que eu use e guarde os arquivos. [P]

Regras: saídas em .md [P para a especificação, I para as demais].

Aceite:
- A15 (US12) Dado a especificação final confirmada, quando gera o kit, então vê a configuração do projeto, as skills, o plano dos prompts e somente o primeiro prompt.
- A16 (US13) Dado uma saída, quando clica em Baixar, então recebe o arquivo .md dela.
- A19 (US19) Dado a especificação final, quando escolhe Claude, então o kit vem no formato do Claude.
- A20 (US20) Dado um prompt liberado, quando confirma que funcionou, então o próximo aparece.
- A21 (US20) Dado um prompt sem confirmação, então os seguintes continuam bloqueados.

### F5 · Histórico
Cobre: US14, US17 · Depende de: F1, F3
Objetivo: acompanhar especificações anteriores.
Não inclui: compartilhar com outras pessoas, excluir especificação.

- US14 · Ver histórico: como usuário, quero ver minhas especificações anteriores, para que eu as consulte e baixe de novo. [P] · resultado [I]
- US17 · Retomar especificação: como usuário, quero continuar uma especificação incompleta, para que eu não recomece do zero. [V]

Aceite:
- A17 (US14) Dado especificações salvas, quando abre o histórico, então vê título, data e etapa, da mais recente à mais antiga.
- A18 (US14) Dado nenhuma especificação, quando abre o histórico, então vê o SpecT e o botão Nova especificação.
- A22 (US17) Dado uma especificação incompleta, quando clica em Continuar, então volta à etapa em que parou, com as respostas salvas.

## FORA DA PRIMEIRA VERSÃO [V]
- Recuperar senha.
- Excluir especificação.
- Mudar respostas depois da especificação final.

## PENDÊNCIAS
- Nenhuma.
