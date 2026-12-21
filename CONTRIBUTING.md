# Contribuindo para o Hermes Brasil

Obrigado por contribuir com a comunidade brasileira de Hermes Agent! 🎉

## Como contribuir

### Skills (em `skills/`)
- Siga o formato [agentskills.io](https://agentskills.io) (frontmatter com `name` e `description`)
- Escreva o conteúdo em **português** (ou com instruções bilíngues)
- A descrição deve começar com o gatilho de uso (primeira frase)
- Coloque em uma subpasta por categoria se necessário
- Skill tem que valer por si: instruções, exemplos, limites e pitfalls que funcionam sem depender de um fornecedor. Conector de serviço de terceiro é guia, não skill (ver seção abaixo)

### Guias (em `guides/`)
- Guias práticos de instalação, configuração e uso em pt-BR
- Inclua exemplos de comandos e prints quando útil

### Integrações (em `integrations/`)
- Integrações com WhatsApp, n8n, Telegram, APIs, etc.
- Documente o passo a passo de configuração

## Processo

1. **Fork** o repositório
2. Crie uma **branch**: `git checkout -b feature/sua-contribuicao`
3. Faça suas mudanças
4. **Commit**: mensagem clara em português
5. **Push** e abra um **Pull Request**
6. Descreva o que sua contribuição adiciona

## Critérios de qualidade

- Conteúdo **técnico real** (não apenas marketing)
- Funciona de fato (testado)
- Documentação clara
- Sem segredos/credenciais no código

## Ferramentas de terceiros e divulgação

- Guias sobre ferramentas externas (plugins, linters, CLIs, serviços) devem dizer **dentro do próprio guia** quem mantém a ferramenta, na primeira menção. Divulgação apenas no corpo do PR não conta — quem lê o guia precisa saber.
- No máximo dois links para o repositório/site do fornecedor. O guia precisa explicar o que a ferramenta faz, como instalar, o que foi executado de verdade (versão) e quais são os limites — inclusive o que ela **não** verifica.
- Sem chamada promocional, preço, cupom ou "melhor ferramenta". Se o conteúdo só faz sentido depois de contratar algo pago, não entra.
- Guias de fornecedor vão para `guides/` (nunca para `skills/`) e não recebem destaque no topo do README.

## Skills de conector e conteúdo de fornecedor

- Skill que só existe para conectar um serviço, MCP ou API de terceiro não entra em `skills/` — mesmo com divulgação correta. O valor dele está em ensinar a integrar: isso é um guia em `guides/`.
- A skill precisa ser útil **em português**. Se a ferramenta por trás não atende pt-BR (ex.: busca disponível só em outros idiomas), não serve como skill da comunidade.
- Skill de fornecedor para `skills/` não é aceita; fornecedor participa via `guides/`, com os limites de link e divulgação acima.

## Domínio saúde e dados sensíveis

- Não aceitamos skills de saúde, diagnóstico ou interpretação de exames. O risco clínico é de quem opera o agente, não de um diretório comunitário.
- Skill que envia dados do usuário para endpoint de terceiro — mesmo "stateless" e mesmo sem API key — não entra. Credencial ausente não é garantia de privacidade.

## Contribuições geradas por agentes

- PRs escritos por agentes são aceitos, desde que haja um **humano responsável declarado** no corpo do PR (nome + @ do GitHub) e o exemplo tenha sido executado de fato.
- O responsável humano acompanha a revisão e responde por correções depois do merge.
- PRs automáticos repetidos, sem uso real relatado, podem ser fechados sem revisão.

## Código de conduta

- Seja respeitoso
- Ajude a manter um ambiente acolhedor
- Contribuições de todos os níveis são bem-vindas

Dúvidas? Abra uma issue ou fale no grupo da comunidade.
