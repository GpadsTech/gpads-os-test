# Validação — Atividade (Consulta do Dashboard e Estados)

- **Responsável:** Maria Alane Oliveira de Arruda Câmara
- **Célula:** `plataforma-engenharia-dados-aplicacoes`
- **Status:** Concluído

## 1. Serviço de Consulta e Ausência de Dados Fictícios em Produção
O frontend utiliza o serviço centralizado (`apiClient.js`) integrado à autenticação existente via Firebase Auth (`accounts:lookup`), consumindo diretamente os endpoints reais `/api/me/` e `/api/dashboard/` (`200 OK`) sem uso de respostas fictícias (*mocks*) em produção.

![API Real e Sem Sprint](./semsprint-200ok_2.png)

## 2. Cobertura dos Cenários Previstos

### 2.1 Pessoa Sem Sprint Ativa
Quando o usuário possui célula vinculada e nenhuma sprint em andamento, o card **Status da jornada** exibe `"Sua próxima conquista"` com o indicador `"PRONTO PARA COMEÇAR"`.
- **Evidência:** `./semsprint-200ok_2.png`

### 2.2 Pessoa Com Sprint Ativa
Quando há sprint ativa retornada pela consulta, o card **Status da jornada** exibe o título da sprint (`Sprint 01`) e o status `"EM ANDAMENTO"`.

![Pessoa Com Sprint](./statusjornada.png)

### 2.3 Pessoa Sem Vínculo de Célula
Quando o perfil não possui célula associada, o card **Minha célula** exibe o estado de fallback `"Célula não vinculada"`.

![Pessoa Sem Vínculo](./celulanaovinculada.png)

### 2.4 Tratamento de Erro na Consulta
Ao simular indisponibilidade no endpoint `/api/dashboard/` (bloqueio de requisição no DevTools), a interface exibe o alerta `"Failed to fetch"` sem interromper a renderização dos demais componentes da página.

![Cenário de Erro](./blockdashboard_2.png)
