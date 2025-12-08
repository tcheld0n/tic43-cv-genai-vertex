## Sistema multi-agente completo combinando MCP e A2A:

### Conceitos Aplicados:
- **MCP**: Ferramentas como serviços HTTP reutilizáveis
- **A2A Real**: Agentes como microsserviços independentes
- **Pydantic**: Validação automática de dados estruturados
- **Threading**: Execução paralela de servidores HTTP

### Arquitetura Implementada:
- 1 Servidor MCP (4 ferramentas)
- 4 Agentes Especializados (Classificador, Priorizador, Estimador, Recomendador)
- 1 Coordenador (orquestra todos os agentes)
- Interface em linguagem natural

### Habilidades Desenvolvidas:
- Criação de servidores MCP com FastMCP
- Implementação de agentes A2A com python-a2a
- Comunicação entre serviços via HTTP/JSON
- Prompts estruturados para LLMs
- Arquitetura de microsserviços para IA

### 🐛 Troubleshooting - Problemas Comuns

#### **"Connection refused" ou "Cannot connect to agent"**
- **Causa:** Servidor ainda não iniciou ou falhou ao iniciar
- **Solução:**
  - Aguarde 5-10 segundos após iniciar os agentes
  - Verifique se não houve erros de exceção no output
  - Reinicie o notebook e execute as células novamente

#### **"Port already in use" ou "Address already in use"**
- **Causa:** Porta já ocupada por outro processo (possivelmente de execução anterior)
- **Solução:**
  ```bash
  # Linux/Mac - Encontrar processo usando porta 8000 (substitua o número)
  lsof -i :8000
  # Matar processo (substitua PID)
  kill -9 PID
  ```
  - Ou reinicie o notebook kernel (opção no menu)
  - Ou mude as portas no código

#### **"Timeout error" durante triagem**
- **Causa:** LLM muito lento ou muitas issues sendo processadas
- **Solução:**
  - Aumente o timeout em `A2AClient(url, timeout=180)`
  - Reduza o número de issues no `ISSUES.md` para testar
  - Verifique sua conexão de internet

#### **"JSON parsing error" ou "Invalid JSON"**
- **Causa:** LLM retornou formato inválido
- **Solução:**
  - Verifique se está usando `query_llm_structured()` corretamente
  - Confira se os modelos Pydantic têm todos os campos obrigatórios
  - Tente novamente (LLMs podem ter variação)

#### **Agente não responde ou trava**
- **Causa:** Erro no `handle_task()` do agente
- **Solução:**
  - Adicione `print()` statements para debug
  - Verifique se o `handle_task()` retorna o `task` modificado
  - Confirme que `task.status` está sendo setado para `COMPLETED`

#### **"OPENROUTER_API_KEY not found"**
- **Causa:** Variável de ambiente não configurada
- **Solução:**
  - Execute a célula de configuração de ambiente novamente
  - Verifique se inseriu a API key corretamente
  - Confirme que a key está ativa no OpenRouter

#### **Servidor MCP não responde**
- **Causa:** Servidor MCP não iniciou ou está em porta diferente
- **Solução:**
  - Verifique se executou a célula de inicialização do MCP
  - Confirme que está usando porta 8005
  - Teste acessar http://localhost:8005 no navegador
