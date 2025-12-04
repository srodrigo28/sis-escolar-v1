# 🏫 SIGE - Sistema Integrado de Gestão Escolar (Frontend)

> **Versão:** 1.0.0-alpha
> **Status:** Em Desenvolvimento
> **Classificação:** Software de Gestão Pública / Educacional

## 📋 Visão Geral do Projeto

Este repositório contém o código-fonte do *Frontend* do Sistema Integrado de Gestão Escolar (SIGE). O projeto foi arquitetado para atender aos requisitos de **alta disponibilidade, acessibilidade (WCAG 2.1)** e **segurança de dados (LGPD)**, conforme exigido no Termo de Referência da licitação.

A interface foi construída visando uma Experiência de Usuário (UX) intuitiva, utilizando componentes modulares e responsivos para acesso via desktop, tablets e smartphones.

---

## 🛠️ Stack Tecnológica

A escolha tecnológica visa longevidade, manutenção e performance:

*   **Linguagem:** TypeScript (Tipagem estática para robustez).
*   **Framework:** React.js (ou Next.js para SSR e SEO otimizado).
*   **Estilização:** TailwindCSS (Utility-first para padronização visual).
*   **Gerenciamento de Estado:** Redux Toolkit ou Context API.
*   **Validação de Formulários:** React Hook Form + Zod.
*   **Comunicação API:** Axios (Interceptors para gestão de tokens JWT).
*   **Ícones:** Heroicons / Lucide React.

---

## 🚀 Instalação e Execução

### Pré-requisitos
*   Node.js v18+
*   NPM ou Yarn

### Passo a Passo

1.  **Clonar o Repositório:**
    ```bash
    git clone https://gitlab.com/organizacao/sige-frontend.git
    cd sige-frontend
    ```

2.  **Instalar Dependências:**
    ```bash
    npm install
    ```

3.  **Configurar Variáveis de Ambiente:**
    Crie um arquivo `.env.local` na raiz:
    ```env
    REACT_APP_API_URL=https://api.sige-homologacao.gov.br/v1
    REACT_APP_SSO_KEY=chave_publica_sso
    ```

4.  **Executar em Modo de Desenvolvimento:**
    ```bash
    npm start
    ```

---

## 🔐 Sequência: Autenticação e Cadastro (Onboarding)

O fluxo de entrada no sistema foi desenhado para maximizar a segurança sem comprometer a usabilidade.

### 1. Tela de Login (`/login`)
*   **Interface:** Layout centralizado, limpo, com identidade visual da instituição.
*   **Campos:** E-mail Institucional (CPF ou Matrícula) e Senha.
*   **Funcionalidades:**
    *   Validação em tempo real (formato de e-mail/CPF).
    *   Botão "Esqueci minha senha" (Fluxo de recuperação via token/email).
    *   Integração com Captcha (se configurado).
    *   **Botão "Primeiro Acesso / Cadastrar":** Aciona o Modal de Cadastro.

### 2. Modal de Cadastro de Usuário (Overlay)
*   **Comportamento:** Ao clicar em "Cadastrar", um modal com efeito *fade-in* e *backdrop blur* é aberto sobre a tela de login (sem recarregar a página).
*   **Campos Obrigatórios:**
    *   Nome Completo.
    *   CPF (Validação algorítmica obrigatória).
    *   E-mail Institucional.
    *   Senha e Confirmação de Senha (força mínima exigida: 8 caracteres, símbolo, número).
    *   Perfil Solicitado (Secretaria, Professor, ou Responsável - sujeito a aprovação).
*   **Feedback:** Animação de *loading* durante o envio e mensagem de sucesso (*Toast Notification*) após registro.

### 3. Tela de Boas-vindas / Dashboard Inicial
*   Após o login bem-sucedido, o usuário é redirecionado para o Dashboard correspondente ao seu perfil (RBAC - Role Based Access Control).

---

## 🗺️ Mapeamento de Telas e Funcionalidades

O sistema é modular. Abaixo estão listadas as telas principais e suas respectivas funções de negócio.

### 🏢 Módulo 1: Administrativo (Secretaria/Direção)

| Tela / Rota | Funcionalidade Principal | Detalhes Técnicos |
| :--- | :--- | :--- |
| **Dashboard Admin** (`/admin/dashboard`) | Visão geral da escola. | Gráficos de matrículas ativas, evasão escolar, alertas de pendências. |
| **Gestão de Alunos** (`/admin/alunos`) | CRUD de Alunos. | Listagem com filtros avançados, cadastro de ficha completa, upload de documentos. |
| **Enturmação** (`/admin/turmas`) | Alocação de alunos. | Interface *Drag-and-Drop* para mover alunos entre turmas, gestão de vagas. |
| **Corpo Docente** (`/admin/professores`) | Gestão de RH escolar. | Atribuição de aulas, carga horária, gestão de substituições. |
| **Calendário Escolar** (`/admin/calendario`) | Gestão de datas. | Definição de dias letivos, feriados, reuniões pedagógicas e eventos. |

### 🎓 Módulo 2: Pedagógico (Professores)

| Tela / Rota | Funcionalidade Principal | Detalhes Técnicos |
| :--- | :--- | :--- |
| **Diário de Classe** (`/professor/diario`) | Registro de aula. | Chamada online (frequência), registro de conteúdo lecionado do dia. |
| **Lançamento de Notas** (`/professor/notas`) | Avaliação. | Tabela editável (estilo Excel) para inserção de notas por bimestre/trimestre. Cálculo automático de média. |
| **Ocorrências** (`/professor/ocorrencias`) | Disciplina. | Registro de ocorrências disciplinares ou observações pedagógicas do aluno. |
| **Planejamento** (`/professor/planos`) | Planos de aula. | Editor de texto rico para submissão de planos de ensino para aprovação da coordenação. |

### 🏠 Módulo 3: Portal do Aluno/Responsável

| Tela / Rota | Funcionalidade Principal | Detalhes Técnicos |
| :--- | :--- | :--- |
| **Boletim Online** (`/portal/boletim`) | Consulta de desempenho. | Visualização de notas e faltas com opção de download em PDF. |
| **Financeiro** (`/portal/financeiro`) | Gestão de pagamentos. | (Se aplicável) Emissão de 2ª via de boletos, histórico de pagamentos. |
| **Rematrícula** (`/portal/rematricula`) | Renovação anual. | Wizard passo-a-passo para atualização cadastral e confirmação de vaga. |

### ⚙️ Módulo 4: Configurações e Auditoria

| Tela / Rota | Funcionalidade Principal | Detalhes Técnicos |
| :--- | :--- | :--- |
| **Perfis de Acesso** (`/config/acl`) | Segurança. | Definição granula de permissões (Leitura, Escrita, Exclusão) por cargo. |
| **Logs de Auditoria** (`/config/logs`) | Compliance. | Tabela imutável registrando "Quem", "Quando" e "O que" foi alterado no sistema. |

---

## ♿ Acessibilidade e Padrões (Requisitos Não-Funcionais)

Este frontend segue estritamente as diretrizes para contratação de software público:

1.  **WCAG 2.1 (Nível AA):**
    *   Navegação completa via teclado.
    *   Contraste de cores validado.
    *   Uso correto de tags ARIA para leitores de tela.
2.  **Design Responsivo:**
    *   Grid fluído (Tailwind Breakpoints) adaptável a monitores 4K, Laptops, Tablets e Smartphones.
3.  **Feedback Visual:**
    *   Todas as ações destrutivas (Excluir/Cancelar) exigem confirmação via Modal.
    *   Estados de *Loading*, *Empty States* e *Error Boundaries* implementados em todas as telas.

---

## 📄 Licença

Este software é desenvolvido sob a licença definida no edital nº XX/202X - **Propriedade da [Nome da Instituição/Prefeitura]**.
