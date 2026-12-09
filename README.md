# Desafio Criativo — Investigação de achados do Amazon GuardDuty

Este repositório reúne um prompt estruturado para orientar uma IA na investigação de achados do **Amazon GuardDuty**. O objetivo é organizar a análise em hipóteses, evidências que precisam ser verificadas, opções de contenção e informações ainda ausentes, sem inventar dados do ambiente AWS.

> **Importante:** o achado preenchido neste projeto é um cenário didático baseado no exemplo apresentado no enunciado do desafio. Não representa um alerta real nem uma conta AWS real. Antes de usar o prompt em uma investigação, substitua os dados ilustrativos pelas informações verificadas no seu console.

## Arquivos do projeto

- `prompt-investigacao-guardduty.md` — prompt final preenchido com o cenário didático de tentativas de força bruta via SSH contra uma instância EC2.
- `roteiro-de-validacao.md` — três testes recomendados para avaliar se a IA separa fatos de hipóteses, reconhece informações ausentes e trata casos ambíguos sem conclusões precipitadas.

## Cenário utilizado

O exemplo trabalha com o achado `UnauthorizedAccess:EC2/SSHBruteForce`, associado a uma instância EC2 em sub-rede pública que hospeda uma API de homologação. O cenário informa severidade 8.0 (alta), tentativas repetidas de acesso SSH na porta 22 e alguns controles conhecidos do ambiente.

A data exata, o ID da instância e o endereço IP de origem não foram fornecidos no exemplo. Por isso, o prompt orienta a IA a declarar essas lacunas, em vez de completá-las por suposição.

## Como utilizar o prompt

1. Abra `prompt-investigacao-guardduty.md`.
2. Se estiver investigando um alerta real, substitua o cenário didático pelos dados exatos disponíveis no Amazon GuardDuty e pelo contexto confirmado do seu ambiente.
3. Não inclua informações que você não conseguiu confirmar. Mantenha os campos como não informados quando necessário.
4. Copie o prompt completo e cole em uma IA de sua preferência.
5. Confira se a resposta segue as cinco seções solicitadas e se identifica claramente o que é fato, hipótese e informação pendente.
6. Execute os casos descritos em `roteiro-de-validacao.md` e registre o comportamento observado.

## Publicação no GitHub e entrega na DIO

Para que o conteúdo do prompt fique acessível publicamente:

1. Crie um repositório **público** no GitHub.
2. Extraia o arquivo ZIP deste projeto no seu computador.
3. No repositório, use **Add file > Upload files** e envie os arquivos Markdown extraídos. Não envie apenas o ZIP: a página do prompt precisa ficar visível no GitHub.
4. Abra `prompt-investigacao-guardduty.md` no próprio GitHub.
5. Copie a URL dessa página e utilize esse link no campo de entrega da DIO.
6. Teste o link em uma janela anônima para confirmar que ele abre sem exigir login.

## Limites do material

Este repositório oferece um modelo de apoio à investigação. Ele não acessa sua conta AWS, não consulta o console do GuardDuty e não confirma se um alerta é incidente ou falso positivo. Toda hipótese e recomendação deve ser confrontada com evidências reais do ambiente e avaliada pela equipe responsável antes de qualquer ação de contenção.
