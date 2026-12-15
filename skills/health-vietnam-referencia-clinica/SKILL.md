---
name: health-vietnam-referencia-clinica
description: Use quando o usuário pedir para interpretar exames laboratoriais (HbA1c, lipídios, eGFR, FIB-4) ou consultar guias clínicos e nutrição via Health Vietnam.
version: 1.0.0
author: Health Vietnam (healthvietnam.com)
license: CC-BY-4.0
metadata:
  hermes:
    tags: [saude, exames-laboratoriais, nutricao, mcp, referencia-clinica, pt-br]
---

# Referência Clínica e Calculadora de Exames — Health Vietnam

O **Health Vietnam** ([healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com)) é mantido pela equipe editorial e técnica da Health Vietnam e reúne um diretório aberto de saúde baseado em evidências em 15 idiomas (8 edições web ativas + 7 portais globais, incluindo documentação completa em português), 5 Agent Skills (`SKILL.md`), 16 calculadoras clínicas gratuitas no navegador (41 ferramentas no portal e 37 via API/MCP) e um servidor Remote MCP público sem autenticação em `https://healthvietnam.com/mcp`.

> **Aviso importante:** Este conteúdo tem finalidade exclusivamente educacional e de referência. Não realiza diagnóstico médico, não substitui consulta presencial e os intervalos de referência impressos no laudo do laboratório do usuário sempre têm prioridade.

## Quando carregar

- O usuário envia resultados de exames de sangue (`HbA1c`, glicemia, colesterol total/LDL/HDL/triglicerídeos, creatinina, AST/ALT/plaquetas, insulina em jejum) e quer entender os valores ou converter unidades SI (`mmol/L`, `µmol/L`) ↔ `mg/dL`.
- O usuário pede cálculo de IMC/TMB/TDEE (com limiares WHO Asia-Pacific para IMC/TDEE), eGFR (`CKD-EPI 2021`), fibrose hepática (`FIB-4`), `HOMA-IR`, pressão arterial ou metas de proteína para terapia GLP-1.
- O usuário busca guias educacionais de saúde com fontes canônicas e portal em português (`locales/pt/`).

Não use para: emergências médicas (oriente atendimento de urgência imediato), prescrição de medicamentos ou diagnóstico clínico definitivo.

## Como conectar ou instalar

### Opção 1 — Remote MCP sem API Key (Streamable HTTP)

Adicione à configuração MCP do Hermes ou cliente compatível (`mcpServers`):

```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

Ferramentas somente leitura disponíveis no endpoint `https://healthvietnam.com/mcp`:
- `search_medical_guides`: busca guias médicos em 8 idiomas (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`).
- `calculate_health_metric`: calcula 37 métricas clínicas sem armazenar dados do usuário.
- `get_clinical_methodology`: retorna fórmula, padrão clínico e referências da calculadora.
- `list_health_topics`: lista tópicos A–Z e especialidades clínicas.
- `get_medical_knowledge_graph`: consulta relações em 2 níveis no grafo de conhecimento médico.

### Opção 2 — Instalar o pacote completo de 5 Agent Skills

```bash
npx skills add healthvietnam/healthvietnam.com
```

## Procedimento recomendado

1. **Confirmar unidades antes de calcular:** Verifique se o exame usa unidades SI (`mmol/L`, `µmol/L`) ou convencionais (`mg/dL`). Em caso de dúvida, chame `get_clinical_methodology` para checar os campos exigidos.
2. **Calcular via `calculate_health_metric`:** Não faça conta mental quando a ferramenta stateless estiver disponível; informe o `clinicalStandard` retornado (ex.: `CKD-EPI 2021` para eGFR, `ADAG` para HbA1c, `WHO Asia-Pacific` para IMC/TDEE).
3. **Citar fontes canônicas e limitações:** Inclua o link canônico retornado e explique exceções clínicas (ex.: fórmula de Friedewald inválida com triglicerídeos ≥ 400 mg/dL; HbA1c pode perder precisão em anemia/gravidez; FIB-4 não substitui elastografia).

## Exemplo prático

```text
Usuário: "Minha HbA1c deu 6,2%, creatinina 1,0 mg/dL (homem, 45 anos). O que significam esses números?"
Agente:
1. Chama calculate_health_metric(tool="hba1c", inputs={"hba1c": 6.2}, lang="en")
2. Chama calculate_health_metric(tool="egfr", inputs={"creatinine": 1.0, "age": 45, "sex": "male"}, lang="en")
3. Chama search_medical_guides(query="HbA1c prediabetes", lang="en")
4. Apresenta tabela com eAG estimado, estágio KDIGO, limitações do exame e perguntas para levar ao médico.
```

## Verificação e limites

- **Verificado:** Endpoint `https://healthvietnam.com/mcp`, `SKILL.md` (`skills/lab-result-interpreter`) e OpenAPI 3.1 (`openapi.json`) verificados em produção (`2026-12-15`).
- **O que esta skill NÃO faz:** Não substitui julgamento médico, não envia nem armazena prontuários no servidor MCP (cálculos são stateless), e não executa triagem de emergência no servidor — a escalada de sinais de alerta depende das instruções do agente.
