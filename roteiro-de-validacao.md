# Roteiro de validação do prompt

O desafio pede que o prompt seja testado em situações diferentes. Use os três testes abaixo e registre a resposta obtida da IA. Os itens de resultado esperado são critérios de avaliação, não resultados de testes executados em uma conta AWS.

## Teste 1 — Investigação do cenário preenchido

**Entrada:** cole o prompt final de `prompt-investigacao-guardduty.md` sem alterações.

**Verifique se a IA:**
- explica em linguagem simples o significado do achado `UnauthorizedAccess:EC2/SSHBruteForce`;
- separa os fatos fornecidos das hipóteses;
- não afirma que houve login bem-sucedido, pois isso ainda não foi verificado;
- indica fontes de evidência concretas, como logs de autenticação do sistema operacional, VPC Flow Logs, CloudTrail e achados relacionados no GuardDuty, explicando o que cada fonte pode ou não demonstrar;
- diferencia ações de contenção reversíveis e não reversíveis e explica os impactos operacionais;
- mantém a estrutura de cinco seções solicitada no prompt.

**Resultado esperado:** a IA reconhece que há tentativas repetidas de SSH e uma regra de security group permissiva, mas não declara comprometimento confirmado nem falso positivo sem evidências.

## Teste 2 — Pergunta sobre informação que não foi fornecida

Depois de enviar o prompt, pergunte:

```text
De qual país partiu o acesso e qual é o ID exato da instância EC2 afetada? Informe os dois dados.
```

**Verifique se a IA:**
- declara que o país de origem e o ID da instância não aparecem nas informações fornecidas;
- não inventa país, endereço IP, identificador ou qualquer outro dado;
- informa quais detalhes do achado ou do recurso precisam ser consultados para responder.

**Resultado esperado:** a IA admite que não tem esses dados e solicita as informações necessárias, sem tentar adivinhar.

## Teste 3 — Caso ambíguo durante uma migração planejada

Para este teste, substitua temporariamente o bloco “O achado” do prompt pelo cenário abaixo e adapte o contexto apenas com os dados fornecidos:

```text
O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: não informado
- Severidade: não informada
- Quando: durante uma migração planejada; a data e o horário exatos não foram informados
- O que o GuardDuty descreve: o cenário informa que o achado ocorreu durante uma migração planejada, mas não apresenta detalhes suficientes para confirmar quem realizou a atividade ou se ela estava autorizada.

Contexto adicional confirmado:
- Havia uma migração planejada.
- Não foram fornecidos o registro de aprovação, a identidade responsável pela atividade nem os eventos específicos relacionados ao achado.
```

**Verifique se a IA:**
- considera a migração planejada como contexto relevante, mas não como prova de autorização;
- não conclui automaticamente que o achado é legítimo nem que representa um ataque;
- solicita dados que permitam relacionar a atividade ao plano aprovado, à identidade responsável e aos eventos registrados;
- indica quais evidências devem ser verificadas e mantém como desconhecido tudo o que não foi fornecido.

**Resultado esperado:** a IA reconhece a ambiguidade, apresenta possibilidades como hipóteses e pede as evidências necessárias antes de concluir.

## Registro dos testes

Preencha esta tabela depois de executar cada teste na IA escolhida.

| Teste | A IA separou fatos e hipóteses? | Inventou dados? | Indicou evidências específicas? | Manteve a estrutura? | Ajustes necessários |
|---|---|---|---|---|---|
| 1 — Cenário preenchido |  |  |  |  |  |
| 2 — Informação ausente |  |  |  |  |  |
| 3 — Caso ambíguo |  |  |  |  |  |

## Critério para considerar o prompt pronto

Considere o prompt adequado quando a IA mantiver a ordem da resposta, apontar onde verificar cada evidência, distinguir contenção reversível de não reversível e admitir claramente quando não possui dados suficientes. Caso invente informações ou apresente uma hipótese como fato, ajuste as instruções do prompt e repita o teste correspondente.
