# Adaptador: entrada livre

Lê uma entrada que não vem da exportação do Lumora (sem Funcionalidades, Requisitos e Histórias estruturados) e preenche o formato canônico (`formato-canonico.md`). Depois da leitura, as histórias são geradas ou validadas por `gerador-historias.md` e agrupadas em funcionalidades aqui mesmo.

Se a entrada tiver Requisitos R1 a Rn e Histórias US01 a USnn estruturados, use `adaptador-lumora.md`.

## Tipos de entrada

| Tipo | Como reconhecer | Tratamento |
|---|---|---|
| Visão, usuários e ações | Os três campos estão no texto | Caminho principal |
| Só a ideia | Apenas a descrição do produto | Proponha perfis e ações [I] em uma mensagem única (modelo em `gerador-historias.md`) e siga quando o usuário corrigir ou disser "ok" |
| Notas de entrevista ou conversa | Texto corrido, falas, diálogo com cliente | Extraia o que está abaixo |
| Histórias soltas | Lista "Como..., quero...", de qualidade variável | Valide e reescreva |
| Mistura | Mais de um dos acima | Trate cada parte pelo seu tipo |

## Mapeamento

| Elemento da entrada | Vai para | Tratamento |
|---|---|---|
| Descrição do produto | Projeto · Contexto | Até 3 linhas: o que é, para quem, onde e quando é usado |
| Quem usa | Projeto · Perfis | Mesma regra do adaptador do Lumora: nomes diferentes para a mesma pessoa viram um perfil só, marcado [I] |
| Ação de um perfil | História | Pelo gerador; origem [P] |
| História solta | História | Mantenha a intenção e o ID (se tiver; senão numere na ordem recebida). Reescreva no template. Origem [P] |
| Dor ou motivo ("hoje faço na mão") | "Para que" da história | Resultado vindo da fala, não deduzido |
| Regra dita ("só a bibliotecária confirma") | Regras da história ou do projeto | [P] |
| Restrição dita ("tem que funcionar no celular") | Projeto · Restrições técnicas | [P] |
| Falas que se contradizem | Pendências | Não escolha por ele |
| Conversa sem relação com o produto | Descarte | Não registre |
| Identidade visual | Projeto · Identidade visual | Se não vier, registre como pendente. Não pergunte agora; ofereça em "O que li" |

Notas de entrevista: quem fala "eu preciso..." ou "hoje eu faço..." é um perfil com uma ação. Anote o perfil pelo papel, não pelo nome da pessoa.

## Das histórias às funcionalidades

Sem o Lumora, ninguém definiu as funcionalidades. Agrupe as histórias assim:

- Reúna histórias que compartilham a mesma entidade principal e o mesmo objetivo (criar, editar e cancelar evento formam "Eventos").
- Entre 2 e 6 histórias por funcionalidade. Acima disso, divida por objetivo.
- Uma funcionalidade deve caber em um prompt, cerca de 60 linhas. É o teste de tamanho.
- História que depende de outra para fazer sentido fica na mesma funcionalidade dela.
- Nome em linguagem do negócio, não técnica. Objetivo em 1 a 2 frases.
- Funcionalidade formada só por histórias [I] é [I] e vira pergunta de importância.
- Não crie requisitos. O campo `Cobre` lista as histórias, e Requisitos fica omitido.

## "O que li" (resumo para o usuário)

Até 6 linhas:

- Tipo de entrada reconhecido.
- Quantos perfis, ações e histórias soltas encontrou.
- Quantas histórias gerou, quantas reescreveu e quantas dividiu.
- Quantas extras sugeriu (e que estão fora dos prompts até ele confirmar).
- O que deduziu que ele pode querer corrigir.
- Uma linha sobre identidade visual: "Se tiver cores, logotipo ou referências de visual, me passe depois; sem isso o kit sai sem identidade visual."

## Cobertura e lacunas

Cruze perfis, ações e histórias:

- Perfil sem nenhuma história.
- Ação citada na entrada que não virou história.
- História que não coube em nenhuma funcionalidade.
- Coisa citada só na visão ou nas notas, sem perfil dono (ex.: "relatório mensal" sem dizer quem lê).

Não preencha em silêncio. Detalhe vira [I] com valor concreto; o que muda dados, permissões ou fluxo vira pergunta (`catalogo-perguntas.md`).

## Observações

- Foi escrito a partir do protocolo do PDF e de uma entrada simulada; ainda não foi testado com entradas reais de usuários. Ajuste o mapeamento quando aparecerem formatos novos (planilha de requisitos, áudio transcrito, documento de visão).
