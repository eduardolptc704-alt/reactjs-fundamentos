# <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" alt="React Logo" width="45" height="45" align="center" /> Rocketseat - React.js Fundamentos

Repositório dedicado ao armazenamento e organização dos exercícios práticos desenvolvidos durante a primeira fase do curso de fundamentos de **React.js** da Rocketseat. 

O objetivo desta etapa é consolidar os conceitos primordiais da biblioteca, compreendendo desde a renderização básica até o gerenciamento de estados globais e efeitos colaterais utilizando arquivos HTML autônomos com Babel em tempo de execução.

---

## 💻 Tecnologias e Ferramentas Utilizadas

- **React 18 & React DOM 18 / Virtual DOM** (via UMD / CDN)
- **Babel Standalone** (Compilação do JSX diretamente no navegador)
- **Tailwind CSS v4** (Estilização via CDN browser script)
- **Google Fonts** (Tipografia integrada)

> ⚠️ **Nota de Desenvolvimento:** Como os arquivos são executados localmente via protocolo `file://`, o próprio console do React recomenda a utilização de um servidor HTTP local (como a extensão *Live Server* do VS Code) para evitar restrições de segurança de origem única (*CORS / Unique Security Origins*) e garantir o correto funcionamento de todos os recursos da aplicação.

---

## 📂 Estrutura de Aprendizado do Repositório

O progresso das aulas e os conceitos abordados estão estruturados sequencialmente nos seguintes arquivos:

### 0. Base e Configuração Inicial (`0-modelo.html`)
- Estruturação do esqueleto HTML para aplicações React.
- Importação das dependências essenciais (React, ReactDOM, Babel).
- Criação do nó root (`<div id="root"></div>`) e renderização inicial via `ReactDOM.createRoot`.

### 1. Primeiros Passos (`1-hellow-word.html`)
- Introdução à sintaxe **JSX** (JavaScript XML).
- Entendimento de como o React mescla marcação e lógica em um único local.

### 2. Componentização (`2-componentes.html`)
- Criação de componentes funcionais.
- Modularização da interface em blocos de código reutilizáveis, independentes e com escopo isolado.

### 3. Comunicação via Props (`3-propriedades.html`)
- Passagem de propriedades (`props`) para customização de componentes.
- Dessensibilização e desestruturação de parâmetros (ex: `children`, `className`, `variant`).
- Criação de variantes de estilo dinâmicas (ex: componentes adaptáveis de botão e texto).

### 4. Manipulação de Eventos (`4-eventos.html`)
- Captura de ações do usuário com eventos sintéticos do React (ex: `onClick`).
- Execução de funções de callback a partir de interações na interface.

### 5. Gerenciamento de Estado Local (`5-estados.html`)
- Introdução ao hook `useState`.
- Compreensão do conceito de imutabilidade e renderização reativa (gatilho de atualização da interface quando um dado muda).
- Uso de atualizações baseadas no valor anterior (`prevValue => prevValue + 1`).

### 6. Renderização Condicional (`6-condicionais.html`)
- Exibição de elementos em tela com base em expressões lógicas.
- Uso de operadores ternários (`condicao ? x : y`) e curto-circuito (`condicao && elemento`) dentro do JSX.

### 7. Renderização de Listas (`7-listas.html`)
- Iteração de estruturas de dados (arrays) utilizando o método `.map()`.
- Importância e uso correto da propriedade `key` para que o algoritmo de reconciliação do React acompanhe as mudanças dos itens de forma performática.

### 8. Filtros e Manipulação Dinâmica (`8-listas-busca.html`)
- Combinação de inputs controlados com métodos de array (`.filter()`, `.includes()`).
- Criação de mechanisms de busca e filtragem de listagens em tempo real.

### 9. Estado Global com Context API (`9-api-contexto.html`)
- Resolução do problema de *prop drilling* (passagem excessiva de propriedades por múltiplos níveis).
- Criação de contextos com `React.createContext()`.
- Implementação de Providers (`<Context.Provider>`) e consumo de estados globais compartilhados através do hook `React.useContext()`.
- Criação de Custom Hooks utilitários (ex: `useCalculator`) para encapsular lógicas complexas de contexto.

### 10. Efeitos Colaterais e Persistência (`10-efeitos.html`)
- Introdução ao hook `React.useEffect`.
- Ciclo de vida do componente: sincronização com APIs externas e carregamento inicial.
- Integração com a API do navegador (`localStorage`) para persistência de dados (como históricos de operações e preferências).

---

## 🚀 Como Executar os Arquivos Localmente

Para mitigar os avisos de segurança de origem apontados pelo navegador e simular um ambiente de produção real, siga os passos:

1. Clone este repositório:
   ```bash
   git clone https://github.com/eduardolptc704-alt/reactjs-fundamentos.git

Para rodar os arquivos sem erros de segurança no navegador, não abra o arquivo `.html` direto do clique. Use a extensão **Live Server** do VS Code:

1. Abra a pasta do projeto no VS Code.
2. Clique com o botão direito no arquivo desejado (ex: `9-api-contexto.html`).
3. Selecione **"Open with Live Server"**.
