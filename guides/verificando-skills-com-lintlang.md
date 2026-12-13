# Verificando skills com LintLang

O LintLang faz uma análise estática local de instruções e definições de ferramentas. Neste guia, vamos detectar uma diferença entre o nome de uma skill e o nome da pasta, corrigir o exemplo e verificar a pasta `skills/`. A ferramenta é um complemento ao [teste da skill no Hermes](testando-skills-localmente.md): ela não executa a skill nem garante que o agente escolherá ou seguirá suas instruções.

## 1. Prepare um ambiente de teste

Com Python 3.10 ou superior, crie uma pasta nova para o exemplo. A instalação baixa o pacote e sua dependência; as análises abaixo não chamam modelos nem enviam o conteúdo pela rede.

```bash
mkdir -p teste-lintlang
cd teste-lintlang
python3 -m venv .venv
. .venv/bin/activate
python -m pip install lintlang==0.10.0
lintlang --version
```

Use um ambiente virtual separado do Python do Hermes para este teste. O comando `scan` lê arquivos locais pelo caminho informado; ele não instala nem registra a skill no Hermes. Para analisar uma skill já instalada, indique o caminho local do seu `SKILL.md`. Para uso no seu projeto, substitua os caminhos de exemplo pelos da sua cópia local e revise as saídas antes de alterar arquivos.

## 2. Crie uma skill de exemplo

```bash
mkdir -p skills/resumo
cat > skills/resumo/SKILL.md <<'FIM'
---
name: outro-nome
description: Resume um texto quando o usuário solicitar um resumo.
---
# Resumo
Leia o texto e apresente um resumo breve.
FIM
lintlang scan skills/resumo/SKILL.md --fail-on fail
```

Na versão fixada, a saída inclui `H1.9`: `outro-nome` não corresponde à pasta `resumo`. Ela também inclui `H1.8`: o verificador não reconheceu o gatilho escrito apenas em português. Ambos são achados `MEDIUM`, com resultado `REVIEW`. Com `--fail-on fail`, o processo sai com código `0`, pois esse limiar falha em achados `HIGH` ou `CRITICAL`, não em `MEDIUM`. Confira os achados mesmo quando o comando termina sem erro.

O reconhecimento de gatilho é baseado em padrões e pode não reconhecer uma descrição válida em português. Isso não prova que a descrição seja ruim ou que o Hermes não vá carregar a skill. Para este exemplo, uma descrição bilíngue permite conferir o resultado da regra; escolha a redação adequada ao seu público e teste o comportamento no Hermes.

## 3. Corrija e confira novamente

Substitua o conteúdo do arquivo pelo seguinte:

```bash
cat > skills/resumo/SKILL.md <<'FIM'
---
name: resumo
description: Use when the user requests a summary; resume um texto a pedido do usuário.
---
# Resumo
Leia o texto e apresente um resumo breve.
FIM
lintlang scan skills/resumo/SKILL.md --fail-on review
lintlang scan skills --fail-on fail
```

O primeiro comando analisa o arquivo e usa um limiar mais rigoroso, que também falha em `MEDIUM`. O segundo analisa os arquivos reconhecidos dentro da pasta. Com o exemplo acima, ambos apresentam `PASS — 0 findings` e código `0`. A saída também pode mostrar confiança `LOW`: é uma estimativa heurística de cobertura, não uma probabilidade de acerto e não altera o resultado estrutural. Se um arquivo não contiver estruturas reconhecidas, confira a indicação `SKIPPED`; isso não é um `PASS`.

## 4. Uso com Hermes Agent

A integração opcional exige um Hermes Agent que suporte o hook `pre_verify`. Instale o LintLang **no mesmo ambiente Python que executa o Hermes** e use `hermes plugins list` para conferir a descoberta; consulte os controles do host para habilitar o plugin, se necessário. O ambiente separado criado acima não registra o plugin no ambiente do Hermes. Consulte as [instruções de integração](https://github.com/hermes-labs-ai/lintlang/blob/main/docs/integrations.md#hermes-agent) antes de instalar ou alterar a configuração existente.

Na primeira tentativa de verificação de um turno de programação, o hook analisa arquivos alterados elegíveis identificados como instruções, prompts, skills, ferramentas ou configuração de agente. Não cobre todo arquivo alterado. `PASS` e `REVIEW` não interrompem o turno; `FAIL` ou `ERROR` em arquivo elegível solicita uma continuação com comando para reproduzir. Tentativas posteriores não mantêm o turno aberto repetidamente. Para investigar um resultado, execute `lintlang scan CAMINHO --fail-on fail` no arquivo indicado com a mesma versão do LintLang usada pelo plugin.

## 5. Limites e próximo teste

A análise não executa comandos da skill, não verifica todas as propriedades semânticas nem substitui revisão humana. Ela pode ter falsos positivos e omissões; leia o trecho apontado e decida se a sugestão faz sentido. Em CI, fixe a versão e escolha deliberadamente entre os limiares `fail` e `review`; uma análise bem-sucedida não comprova que a skill funciona em execução.

Continue com [Testando skills antes do Pull Request](testando-skills-localmente.md) para inspecionar, instalar com nome temporário e testar pedidos dentro e fora do escopo.

## Referências

- [LintLang: instalação e uso](https://github.com/hermes-labs-ai/lintlang)
- [Integração com Hermes Agent](https://github.com/hermes-labs-ai/lintlang/blob/main/docs/integrations.md#hermes-agent)
