# 📖 Análise de Requisitos – Site BugBank (Completa e Consistente)

## 1. Visão Geral do Sistema

O **BugBank** é uma aplicação web de banco digital simplificada, projetada para prática de testes de software. Seu principal objetivo é simular transações bancárias (cadastro, login, transferência e extrato) e **apresentar falhas intencionais** para que o profissional de QA as descubra e reporte.

**RESTRIÇÃO CRÍTICA (RNF05):** A aplicação não usa um banco de dados persistente. Todos os dados (contas e saldos) são armazenados na **memória local do navegador (`session storage`)** e são perdidos ao limpar o cache, fechar o navegador completamente ou após um tempo de inatividade.

---

## 2. Perfis de Usuário (Atores)

* **Usuário Visitante (Não Autenticado):** Qualquer pessoa que acesse a página inicial de Login/Registro.
* **Usuário Correntista (Autenticado):** Usuário que criou uma conta e está logado.

---

## 3. Requisitos Funcionais (RF)

### 3.1. RF01: Gestão de Contas (Registro e Login)

| ID | Requisito Funcional | Regras de Negócio (RN) | Implicações para Teste |
| :--- | :--- | :--- | :--- |
| **RF01.1** | **Registro de Nova Conta:** Permitir o registro com Email, Nome, Senha e Confirmação de Senha. | **RN1.1:** Senha e Confirmação de Senha devem **coincidir**. **RN1.2:** Deve ser possível criar a conta com **Saldo Inicial** de R$ 1.000,00 (opcional). **RN1.3:** Sucesso: Exibir **Número da Conta e Dígito**; permanecer na tela de Login. | Testar com valores limite (AVL) para tamanho da senha e validação do formato do Email. |
| **RF01.2** | **Login de Correntista:** Permitir acesso com credenciais válidas. | **RN2.1:** Sucesso: Redirecionar para a página de **Extrato/Saldo**. **RN2.2:** Falha: Exibir **mensagem de erro clara** para credenciais inválidas. | Testar Login Positivo e Negativo (senhas incorretas/usuários inexistentes). |
| **RF01.3** | **Logout:** Opção para encerrar a sessão. | **RN3.1:** Ação deve encerrar a sessão e redirecionar para a página inicial de Login. | Verificar que não é possível acessar as telas restritas após o Logout. |

### 3.2. RF02: Movimentação Bancária (Transferência)

| ID | Requisito Funcional | Regras de Negócio (RN) | Implicações para Teste |
| :--- | :--- | :--- | :--- |
| **RF02.1** | **Realização de Transferência:** Permitir transferir valor para outra conta BugBank. | **RN4.1:** O **Valor** da transferência deve ser um número **positivo** (maior que R$ 0,00). **RN4.2:** O **Saldo** da conta de origem deve ser suficiente. **RN4.3:** A conta de destino deve **existir**. | Testar valores R$ 0,00 e negativos (AVL), e tentar transferir valores maiores que o saldo (Negativo). |
| **RF02.2** | **Consistência:** Atualizar saldos de origem e destino. | **RN5.1:** Valor deve ser **debitado** da origem e **creditado** no destino. | Criar um caso de fluxo para validar os saldos das duas contas após a transferência. |

### 3.3. RF03: Extrato e Saldo

| ID | Requisito Funcional | Regras de Negócio (RN) | Implicações para Teste |
| :--- | :--- | :--- | :--- |
| **RF03.1** | **Visualização do Saldo:** Exibir o saldo atual. | **RN6.1:** Saldo deve refletir o estado atual após qualquer transação. | Verificar se o saldo exibido corresponde ao saldo esperado após transações. |
| **RF03.2** | **Visualização do Extrato:** Listar todas as transações realizadas. | **RN7.1:** Transações de **Saída (débito)** devem ser diferenciadas das **Entradas (crédito)**. | Verificar a formatação (sinais de positivo/negativo) e se o histórico está completo. |

---

## 4. Requisitos Não Funcionais (RNF)

| ID | Categoria | Requisito Não Funcional | Implicações para Teste (Verificação) |
| :--- | :--- | :--- | :--- |
| **RNF01** | **Usabilidade** | O fluxo de Transferência deve ser simples e as mensagens de feedback claras. | Testar se as mensagens de erro (ex: saldo insuficiente) são exibidas de forma clara e orientativa ao usuário. |
| **RNF02** | **Desempenho** | As operações críticas devem ser processadas rapidamente. | Monitorar o tempo de resposta; operações críticas não devem exceder **3 segundos**. |
| **RNF03** | **Compatibilidade** | O sistema deve ser acessível nos navegadores Chrome, Firefox e Edge. | Executar um conjunto básico de testes de funcionalidade em todos os navegadores. |
| **RNF04** | **Segurança** | Páginas restritas só devem ser acessíveis após login. | Tentar acessar a URL de **Extrato** diretamente sem estar logado; o sistema deve forçar o redirecionamento. |
| **RNF05** | **Confiabilidade/Persistência** | Os dados **não persistem** após o fim da sessão do navegador. | **Caso Crítico:** Realizar uma transação e, em seguida, fechar o navegador para confirmar que os dados foram perdidos (comportamento esperado da plataforma de testes). |

---

## 5. Próximos Passos para Testes Manuais

Esta análise serve como o documento de requisitos oficial. As próximas etapas são:

1.  **Elaborar Casos de Teste:** Criar casos Positivos, Negativos e AVL cobrindo todos os **RFs** e **RNs**.
2.  **Executar Testes:** Seguir os passos no site do BugBank e documentar os **Resultados Efetivos**.
3.  **Reportar Bugs:** Abrir relatórios de defeito detalhados (Bug Reports) para todas as falhas encontradas.