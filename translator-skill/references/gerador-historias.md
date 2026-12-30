# Gerador de histórias

Etapa 1b. Produz histórias de usuário bem formadas a partir de entrada livre e serve de régua de qualidade para qualquer história que passe pelo Tradutor, venha de onde vier. Fica entre a leitura (adaptador) e o enriquecimento (`formato-canonico.md`).

Adaptado do protocolo "US-Prompt for User Story Generation" (ver Fonte). O original precisa de 7 turnos de conversa com resposta "Understood" porque o chat não guarda instruções. Aqui o template, os critérios e os exemplos moram na skill, e o usuário só informa os dados do produto.

## Quando usar

| Entrada | O que fazer |
|---|---|
| Visão, usuários e ações, ou notas de entrevista, sem histórias | Gere as histórias |
| Histórias soltas (lista "Como..., quero...", de qualidade variável) | Valide e reescreva; não crie outras além das extras |
| Histórias vindas do Lumora | Não regere. Mantenha o texto; só divida as compostas e registre ambiguidades em Regras [I] |

## O que a entrada precisa ter

Três campos, que são os mesmos dados que o protocolo original pede ao usuário:

1. **Produto:** o que é, em 1 a 3 frases.
2. **Quem usa:** os perfis.
3. **O que cada um faz:** as ações de cada perfil.

Se faltar algum, pergunte tudo em uma mensagem só, já com sugestões tiradas do que o usuário disse, para ele só corrigir:

~~~
Para escrever as histórias, preciso confirmar três coisas. Responda só o que estiver diferente:
1. Produto: {frase sugerida}
2. Quem usa: {perfil}, {perfil}
3. O que cada um faz:
   - {perfil}: {ação sugerida}, {ação sugerida}
   - {perfil}: {ação sugerida}
Se estiver certo, responda "ok".
~~~

Se o usuário trouxe só a ideia, proponha perfis e ações com base nela e marque tudo como [I] até ele confirmar. Se trouxe notas de entrevista, extraia os três campos delas (veja `adaptador-entrada-livre.md`).

## Template

~~~
US{nn} · {NOME DA HISTÓRIA}
Como {TIPO DE USUÁRIO},
quero {AÇÃO},
para que {RESULTADO ESPERADO}.
Origem: [P | I | V]
~~~

- Nome curto, com verbo no infinitivo e o objeto ("Cadastrar livro").
- Numeração US01, US02... na ordem em que aparecem. Divisão de uma história gera US03.1, US03.2.
- Se só o resultado foi deduzido, escreva `Origem: [P] · resultado [I]`.
- Um papel, uma ação, um ou mais resultados. Nada de detalhe de tela, regra de negócio ou solução técnica: isso entra na etapa 2.

## Critérios de qualidade

Baseados no framework Quality User Story (QUS, Lucassen et al., 2016), como o PDF original os adota. Toda história precisa passar nos sete antes de seguir.

| Critério | Passa quando | Se falhar |
|---|---|---|
| Bem formada | Tem um papel (quem pede) e uma ação (o que o sistema deve oferecer) | Atribua o papel pelo perfil da entrada; sem perfil, pergunte |
| Atômica | Trata uma única funcionalidade | Divida (veja abaixo) |
| Mínima | Um papel, uma ação e um ou mais resultados, sem informação extra | Mova o excesso para Regras ou Interação da etapa 2 |
| Conceitualmente sólida | A ação é uma funcionalidade e o resultado explica o motivo dela | Reescreva: o resultado não repete a ação nem é outra ação |
| Sem ambiguidade | Não usa termo com mais de uma leitura ("rápido", "fácil", "vários", "etc.", "informações", "gerenciar") | Troque por termo concreto. Se for valor numérico, deixe para a etapa 2 como constante [I] |
| Frase completa | Lê-se sozinha, com contexto suficiente | Complete o que falta |
| Estimável | Não é um bloco grande, difícil de planejar e priorizar | Divida por fluxo ou por ação concreta |

## Atomicidade

- Dois ou mais verbos de ação ligados por "e" na parte do "quero" indicam duas funcionalidades: divida, cada uma com o seu "para que".
- Verbos depois de "para que" são resultado, não ação. "Quero ver meu histórico de pedidos para conferir compras passadas e repetir pedidos" é uma história só.
- Verbo genérico ("gerenciar", "administrar", "cuidar de") é um épico: abra em ações concretas que o verbo cobre (criar, ver, editar, remover, conforme o produto). As que o usuário citou ficam [P]; as demais, [I].

## Como gerar

1. **Base.** Para cada perfil e cada ação da entrada, escreva ao menos uma história. Origem [P] (ou [V], se o usuário já corrigiu ou confirmou).
2. **Resultado.** Complete o "para que" a partir da visão do produto. Quando a entrada não der o motivo, escreva o mais provável e marque `resultado [I]`.
3. **Validação.** Confira cada história nos sete critérios e reescreva até passar.
4. **Segunda leitura.** Releia todas só quanto a atomicidade e ambiguidade, que são as que mais falham. Divida o que ainda tiver duas ações.
5. **Extras.** Gere as histórias extras (seção abaixo).
6. **Entrega.** As histórias entram direto na especificação (etapa 2), agrupadas em funcionalidades conforme `adaptador-entrada-livre.md`. O resumo vai em "O que li".

## Histórias extras

O protocolo original manda gerar histórias adicionais que melhorem a experiência e a eficiência, sinalizadas como adicionais. Aqui isso fica sob controle, para não inflar a primeira versão:

- **O que sugerir:** só lacunas que um bom analista apontaria para este produto: entrar na conta (quando há ações por pessoa), recuperar acesso, editar ou excluir o que a pessoa criou, buscar ou filtrar quando há listas, ver histórico, receber aviso, administrar usuários.
- **Limite:** uma extra para cada três histórias da entrada (arredonde para cima), no máximo oito.
- **Marcação:** Origem [I], em lista separada ("Sugeridas"), cada uma com uma linha dizendo por que foi sugerida.
- **Confirmação:** extra que corresponde a uma decisão do catálogo (login, moderação) vira a pergunta do catálogo. As demais viram perguntas de importância na tabela da etapa 3. Sugerido "Sim" só para a que o produto não funciona sem; as outras, "Não".
- **Efeito:** extra não confirmada não gera critério de aceite nem prompt. Recusada, vai para "Não inclui" da funcionalidade.

## Exemplos

Bem formadas (feira de troca de livros da escola):

~~~
US01 · Cadastrar livro para troca
Como aluno,
quero cadastrar um livro que posso trocar,
para que outros alunos encontrem o livro e proponham uma troca.
Origem: [P]

US02 · Propor troca
Como aluno,
quero propor a troca de um livro meu por um livro de outro aluno,
para que a gente combine a troca sem depender de conversas soltas.
Origem: [P] · resultado [I]
~~~

Composta e ambígua, antes e depois:

~~~
Antes:
Como organizador, quero gerenciar os eventos de forma rápida.

Problemas: "gerenciar" é um épico (não atômica, não estimável); "rápida" é ambíguo; falta o motivo.

Depois:
US07.1 · Criar evento
Como organizador, quero criar um evento, para que os participantes vejam data e local.
US07.2 · Editar evento
Como organizador, quero editar um evento, para que as informações fiquem corretas quando algo mudar.
US07.3 · Cancelar evento
Como organizador, quero cancelar um evento, para que os participantes saibam que ele não vai acontecer.

"Rápida" não é mantido na história. Se o usuário disser que importa, vira regra com valor na etapa 2.
~~~

Divisão por "e":

~~~
Antes: Como participante, quero votar e ver o ranking, para que eu escolha melhor.
Depois: US04.1 · Votar (quero votar em um item, para que minha preferência conte)
        US04.2 · Ver ranking (quero ver o ranking, para que eu saiba quais itens estão na frente)
~~~

## Entregável só de histórias

Quando o usuário pede só as histórias, entregue `historias-{app}.md` e pare, oferecendo o próximo passo em uma linha:

~~~markdown
# Histórias · {Nome do app}
Versão {n} · {data}

## Contexto
{até 3 linhas}

## Perfis
{lista}

## Histórias
### {Perfil}
{histórias no template, com origem}

## Sugeridas (não confirmadas)
{histórias [I], cada uma com "Por que sugiro: ..."}

## Pendências
{o que ficou sem resposta}
~~~

## Fonte

Protocolo "US-Prompt for User Story Generation" (US-Prompt for User Story.pdf), material suplementar de um estudo sobre histórias geradas por IA, em github.com/Reine66/Supplementary-Material, consultado em 12/12/2026. O PDF adota os critérios QUS de Lucassen et al. (2016). O conteúdo foi adaptado e traduzido, não copiado. O PDF não declara licença: confira o repositório antes de redistribuir esta skill.
