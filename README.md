# Triagem de Processo Seletivo (n8n)

Automação desenvolvida no **n8n** para otimizar a triagem de candidatos em processos seletivos. O fluxo lê os inscritos diretamente de uma planilha do Google Sheets, aplica critérios de aprovação, notifica os aprovados individualmente e envia um relatório consolidado dos reprovados para o recrutador.

## 📸 Visão geral do fluxo
![Fluxo completo no n8n](fluxo-n8n-processo-seletivo.png)

## ⚙️ Como funciona
1. **Schedule Trigger (`Dispara no dia 12/10/26 ás 9AM`):** Gatilho agendado que inicia o processo automaticamente na data e hora definidas.
2. **Google Sheets (`Candidatos`):** Lê todos os registros da planilha de inscritos (no exemplo testado, 32 candidatos).
3. **If (`Aprovado?`):** Realiza a triagem combinando duas regras (`AND`):
   - **Anos de Experiência** maior que `5`
   - **Grau de Escolaridade** igual a `Superior`
4. **Ramo de Aprovados (`true`):**
   - **Loop (`Para cada candidato`):** Percorre a lista de aprovados um por um.
   - **Send Email (`Envia email de aprovação`):** Dispara o e-mail de aprovação para cada candidato.
   - **Wait (`Aguardar 5s`):** Faz uma pausa de 5 segundos entre cada envio para evitar bloqueios ou marcação como spam.
5. **Ramo de Reprovados (`false`):**
   - **Aggregate (`Gera array de nomes`):** Reúne os dados dos candidatos não aprovados em um único item.
   - **Send Email (`Envia lista de candidatos reprovados`):** Encaminha um único e-mail em formato de relatório/relação para o recrutador.

![Regra de triagem no nó If](filtro-aprovados.png)

## 🛠️ Ferramentas e conceitos utilizados
- **n8n** (orquestração e automação de workflows)
- **Google Sheets API (OAuth2)** (leitura de base de dados)
- **SMTP / Gmail** (envio de e-mails automatizados)
- **Lógica condicional (`If` com operador `AND`)**
- **Estruturas de repetição (`Loop` / `Split in Batches`)** e controle de fluxo (`Wait`)
- **Agregação de dados (`Aggregate`)** e expressões **JSON**

## 🚀 Como testar este fluxo
1. Baixe o arquivo `workflow-processo-seletivo.json` deste repositório.
2. No seu **n8n**, crie um novo workflow, clique nos três pontinhos (canto superior direito) e selecione **Import from File**.
3. Configure suas credenciais nos nós:
   - **Google Sheets:** conecte sua conta Google e aponte para uma planilha com as colunas `Nome`, `Email`, `Anos de Experiência ` e `Grau de Escolaridade`.
   - **Send Email:** configure sua conta SMTP e substitua os e-mails genéricos pelos endereços desejados.
4. Ajuste a data no nó inicial ou clique em **Execute workflow** para testar manualmente.
