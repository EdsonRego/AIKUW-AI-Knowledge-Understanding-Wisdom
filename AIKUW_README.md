# AIKUW — AI Knowledge, Understanding, Wisdom

**Trilha autodidata de engenharia de inteligência artificial e portfólio técnico.**

> Objetivo: ir além do uso de assistentes de IA, compreender fundamentos, projetar e implementar sistemas confiáveis com modelos, RAG, MCP e agentes, e demonstrar competência com código, testes, avaliações e decisões arquiteturais.

## Estrutura da trilha

O arquivo `curriculum/AIKUW_Plano_de_Estudos_IA_2027.xlsx` contém:

- **COMECE AQUI**: instruções e limites de uso.
- **PAINEL**: acompanhamento automático da evolução.
- **TRILHA AIKUW**: 352 conceitos ordenados em 18 módulos, definições, exercícios e campos de evidência.
- **PROJETOS**: 12 projetos graduais, com critérios de aceite.
- **PLANO 2027**: programação mensal sugerida.
- **PUC x AIKUW**: correspondência com as 15 disciplinas públicas do curso da PUC Minas para 2027.
- **FONTES GRATIS**: documentação e materiais públicos.
- **RUBRICA AIKUW**: critérios K/U/W.

A trilha foi elaborada de maneira independente. **Não é afiliada à PUC Minas e não concede título acadêmico.**

## Domínio AIKUW

| Nível | Pergunta de controle | Evidência mínima |
| --- | --- | --- |
| **K — Knowledge** | Consigo definir o conceito corretamente? | Nota técnica autoral com exemplos e limitações. |
| **U — Understanding** | Sei explicar como funciona, por que usar e quando falha? | Comparação, diagrama e teste controlado. |
| **W — Wisdom** | Consigo aplicar com segurança, medir resultados e justificar escolhas? | Implementação, testes, benchmarks e ADR. |

**Regra de conclusão:** ler ou assistir a uma aula não equivale a concluir o tópico. Preencher a coluna de evidência com um resultado verificável e um link do repositório.

## Registro-padrão de evidência

Crie um arquivo `docs/evidencias/AIKUW-NNN-nome-do-conceito.md`:

```markdown
# AIKUW-NNN — Conceito

## Hipótese / objetivo
O que quero compreender ou comparar?

## Implementação
Links para arquivos, commits e testes.

## Experimento
Ambiente, versões, configuração, dados e procedimento.

## Resultado observável
Métricas, outputs e falhas encontradas.

## Decisão técnica e limites
Por que escolhi esta alternativa? O que ainda não sei?

## Referências
Documentação ou material original consultado.
```

## Estrutura sugerida do repositório

```text
aikuw/
├── README.md
├── curriculum/
│   └── AIKUW_Plano_de_Estudos_IA_2027.xlsx
├── projects/
│   ├── p01-foundations/
│   ├── p02-ml-from-scratch/
│   ├── p03-transformer-lab/
│   ├── p04-java-llm-gateway/
│   ├── p05-document-rag-java/
│   ├── p06-evals-harness/
│   ├── p07-mcp-java-server/
│   ├── p08-agent-with-approval/
│   ├── p09-skills-subagents-harness/
│   ├── p10-adaptation-lab/
│   ├── p11-multimodal-proof/
│   └── p12-enterprise-copilot/
├── docs/
│   ├── evidencias/
│   ├── adr/
│   └── arquiteturas/
├── evals/
├── security/
├── .github/
│   ├── workflows/
│   └── skills/
├── .gitignore
└── LICENSE
```

## Ordem de execução recomendada

1. Priorizar os itens classificados `2027 • foco` na planilha; não estudar 352 conceitos simultaneamente.
2. Começar pelos fundamentos matemáticos necessários para compreender modelos sem exigir pesquisa acadêmica em todos os assuntos.
3. Explorar Python para ML e **Java 21 / Spring Boot / Spring AI** para engenharia de aplicações empresariais.
4. Construir uma aplicação que consuma modelo local, evoluir para RAG, acrescentar servidor MCP, ferramentas e agentes.
5. Antes de publicar portfólio, implementar suíte de avaliação, controles de segurança e observabilidade.
6. Documentar decisões arquiteturais, limitações e métricas de qualidade/latência/custo.

A aba `PLANO 2027` é um guia. O tempo estimado por conceito e por projeto **se sobrepõe**; não deve ser somado mecanicamente.

## Primeira entrega viável

Criar o **P04 — Java LLM Gateway** com:

- API REST Spring Boot;
- contrato JSON estruturado e validação;
- integração a um modelo local via Ollama, quando o hardware permitir;
- adaptador mock para testes sem API paga;
- streaming opcional;
- tratamento de timeout e falha;
- testes automatizados e GitHub Actions;
- README com instruções de reprodução e resultado mensurado.

Depois, integrar o **P05 — Document RAG Java**, que é a primeira entrega com valor claro para sistemas empresariais.

## Privacidade, licenças e custos

- **Não publique** informações, endpoints privados, repositórios, credenciais, prompts internos nem dados de clientes/empregadores.
- Use somente dados sintéticos, próprios ou com licença compatível. Na dúvida, mantenha privado.
- O estudo da documentação é gratuito, mas APIs, GPU em nuvem e serviços hospedados podem gerar cobrança.
- Sempre versionar fontes, modelos e datasets, e conferir a licença de uso.
- Antes de rodar agente com efeitos externos, impor privilégios mínimos, testes e aprovação humana.

## Fonte de inspiração curricular

Programa público da pós-graduação **IA Generativa e Aplicações com LLMs — PUC Minas, turma 2027**:
https://vemprapuc.pucminas.br/ia-generativa-e-aplicacoes-com-llms-ead-com-aulas-ao-vivo

Documentações adicionais: Spring AI, Hugging Face, Model Context Protocol, Microsoft Learn, GitHub Copilot, OWASP e NIST. Links na planilha.

*Versão 1.0 — 17 de dezembro de 2026.*
