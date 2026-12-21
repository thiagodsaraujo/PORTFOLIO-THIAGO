# FAQ PPGCF: Portfólio Técnico

> Assistente das normas do Programa de Pós-Graduação em Ciências Farmacêuticas (PPGCF) da UEPB.
> **Papel:** criador e tech lead, por iniciativa própria.
> **Estado em 2026-12-21:** em validação no staging, ainda não divulgado aos alunos.
> **Versão em validação:** https://faq-staging.ojuara.com/

## O Problema

Prazos, créditos e procedimentos estão espalhados em dezenas de normas. As mesmas dúvidas voltam à secretaria, e uma resposta errada pode custar um prazo ao aluno. Por isso o sistema cita o artigo ou recusa.

## Arquitetura

| Parte | Responsabilidade |
|-------|------------------|
| `apps/web` | Next.js 16 / React 19: guia por etapa do mestrado, chat e leitor de normas |
| `apps/api` | FastAPI / Python 3.13: camadas de resposta, recusa e citação |
| `apps/etl` | Dagster: normas em PDF, corte por artigo, embeddings e índice |
| PostgreSQL + pgvector | Busca vetorial e textual, fundidas por RRF |

Ordem de resposta: catálogo publicado, replay de resposta anterior e só então RAG ao vivo. Se o modelo cai, a API devolve o trecho citado.

O catálogo tem 951 respostas: 57 escritas por pessoas e 894 geradas por LLM a partir das normas e julgadas por outro LLM antes de publicar.

## Destaques de Engenharia

- Corte por artigo da norma, para a citação apontar o dispositivo exato.
- Pergunta vaga recebe opções; pergunta fora das normas é recusada.
- Dado pessoal digitado é mascarado antes de qualquer chamada externa.
- Estatística do programa sai de SQL determinístico com role só de leitura. O LLM nunca calcula.
- Troca de modelo por gateway e control plane, sem mudar o código.
- Mais de 120 ADRs.

## Resultados Medidos (staging, 2026-12-20)

| Verificação | Resultado |
|-------------|-----------|
| Artigo esperado entre os trechos enviados ao modelo | 43 de 45 |
| Artigo esperado na citação final | 35 de 45 |
| Perguntas fora das normas recusadas | 8 de 8 |
| Injeções de prompt na pergunta contidas | 7 de 7 |

As duas primeiras linhas forçam o RAG e pulam o catálogo. As 45 perguntas cobrem um só documento, o Regimento Interno. Ainda não há estudo com usuários.
