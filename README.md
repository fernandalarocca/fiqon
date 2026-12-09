
<!-- HEADER -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=220&section=header&text=Fiqon%20Technical%20Challenge&fontSize=38&fontColor=F8FAFC&animation=fadeIn&fontAlignY=35&desc=Integração%20de%20Sistemas%20e%20Consumo%20de%20APIs%20com%20Python&descAlignY=55&descSize=16"/>

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-2563EB?style=for-the-badge&logo=swagger&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)

![Tipo](https://img.shields.io/badge/Projeto-Desafio_Técnico-2563EB?style=flat-square)
![Categoria](https://img.shields.io/badge/Categoria-Integração_de_Sistemas-7C3AED?style=flat-square)
![Autenticação](https://img.shields.io/badge/Autenticação-HTTP_Basic_Auth-06B6D4?style=flat-square)
![Codificação](https://img.shields.io/badge/Codificação-Base64-64748B?style=flat-square)

</div>

## 📖 Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio técnico do processo seletivo da Fiqon para o cargo de Implantador.

A proposta consistiu na implementação de um fluxo de integração com uma API externa, envolvendo autenticação, obtenção de token de acesso, recuperação de informações paginadas, processamento de dados e envio de uma resposta codificada.

A solução foi desenvolvida em Python, utilizando a biblioteca Requests para comunicação HTTP e o Google Colab como ambiente de desenvolvimento e execução.

O projeto representa uma experiência prática em integração de sistemas, manipulação de dados e resolução de problemas relacionados à comunicação entre aplicações.

## 🎯 Objetivos

- Implementar a comunicação com uma API externa.
- Realizar autenticação por meio de HTTP Basic Auth.
- Obter e utilizar tokens de acesso.
- Recuperar informações distribuídas em múltiplas páginas.
- Processar e consolidar os dados retornados pela API.
- Aplicar técnicas de codificação de informações.
- Implementar o envio de dados por requisições HTTP.
- Identificar e tratar falhas durante o processo de integração.

## ⚙️ Etapas do desafio

### Etapa 1 — Autenticação

Implementação de uma função responsável pela autenticação junto à API.

- Envio de requisição HTTP POST.
- Utilização de HTTP Basic Auth.
- Verificação do código de status HTTP.
- Extração do token de acesso da resposta JSON.
- Tratamento de exceções durante a comunicação.

### Etapa 2 — Recuperação de informações

Implementação de uma rotina para recuperar os pilares culturais disponibilizados pela API.

- Envio de requisições HTTP GET.
- Utilização do token de acesso.
- Processamento de respostas JSON.
- Navegação entre páginas de resultados.
- Identificação da próxima página.
- Consolidação das informações recuperadas.
- Tratamento de falhas nas requisições.

### Etapa 3 — Processamento e envio

Implementação de uma função destinada ao processamento das informações recuperadas e ao envio da resposta final.

- Concatenação dos dados obtidos.
- Conversão de strings em bytes.
- Codificação utilizando Base64.
- Construção do payload da requisição.
- Envio dos dados por HTTP POST.
- Análise da resposta retornada pela API.

## 📊 Resultado do desafio

| Etapa | Resultado |
|---|---|
| Autenticação | Concluída |
| Obtenção do token | Concluída |
| Recuperação dos dados | Concluída |
| Paginação dos resultados | Concluída |
| Processamento das informações | Implementado |
| Codificação Base64 | Implementada |
| Envio da resposta | Implementado |
| Validação final pela API | Pendente de correção |

As etapas de autenticação e recuperação das informações foram realizadas com sucesso.

Embora a etapa de envio tenha sido implementada e a requisição tenha retornado um status HTTP de sucesso, a API não validou o conteúdo da resposta final.

Essa situação permitiu identificar a importância de verificar não apenas os códigos de status HTTP, mas também o conteúdo das respostas e os requisitos de formatação esperados pelo serviço externo.

## 🛠️ Tecnologias utilizadas

### Linguagem e bibliotecas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal do projeto |
| Requests | Comunicação com APIs HTTP |
| HTTPBasicAuth | Autenticação HTTP |
| Base64 | Codificação de informações |
| JSON | Processamento e intercâmbio de dados |

### Integração de sistemas

| Tecnologia | Aplicação |
|---|---|
| REST API | Comunicação com o serviço externo |
| HTTP | Protocolo de comunicação |
| HTTP Basic Auth | Autenticação inicial |
| API Token | Autorização das requisições |
| Query Parameters | Envio de parâmetros |
| Paginação | Recuperação sequencial de informações |

### Ferramentas de desenvolvimento

| Tecnologia | Aplicação |
|---|---|
| Google Colab | Ambiente de desenvolvimento |
| Jupyter Notebook | Organização e execução do código |
| Git | Controle de versão |
| GitHub | Gerenciamento do código-fonte |

## 🏗️ Organização da solução

A implementação foi organizada em três funções principais, separando as responsabilidades de cada etapa da integração.

| Função | Responsabilidade |
|---|---|
| `autenticar()` | Realizar a autenticação e recuperar o token de acesso. |
| `obter_pilares()` | Consultar a API e recuperar os resultados paginados. |
| `enviar_resposta()` | Processar, codificar e enviar as informações recuperadas. |

### Estrutura do projeto

```text
fiqon/
├── fiqon.ipynb
└── README.md
```

## 🔄 Fluxo de integração

```mermaid
flowchart TD
    A[Iniciar integração] --> B[Autenticação HTTP]
    B --> C{Autenticação bem-sucedida?}
    C -->|Não| D[Registrar falha]
    C -->|Sim| E[Obter token de acesso]
    E --> F[Consultar API]
    F --> G[Processar resposta JSON]
    G --> H[Consolidar informações]
    H --> I{Existem mais páginas?}
    I -->|Sim| F
    I -->|Não| J[Processar dados]
    J --> K[Codificar em Base64]
    K --> L[Enviar resposta]
    L --> M[Analisar retorno da API]
    M --> N{Resposta validada?}
    N -->|Sim| O[Finalizar integração]
    N -->|Não| P[Identificar inconsistências]
```

## 🔌 Conceitos de integração aplicados

### Autenticação

A autenticação inicial utiliza HTTP Basic Auth para obter um token de acesso, posteriormente utilizado nas demais requisições.

### Paginação

A rotina de recuperação de dados utiliza uma estrutura de repetição para consultar sucessivamente as páginas disponibilizadas pelo serviço externo.

Essa abordagem permite recuperar informações distribuídas em múltiplas respostas da API.

### Processamento de dados

As informações recuperadas são consolidadas e transformadas antes do envio, seguindo a proposta de integração apresentada no desafio.

### Codificação Base64

A codificação Base64 é utilizada para representar os dados em um formato textual apropriado para transmissão.

Base64 é uma técnica de codificação, não um mecanismo de criptografia ou proteção de informações sensíveis.

### Tratamento de exceções

A implementação utiliza estruturas `try/except` para identificar falhas durante as operações de autenticação, recuperação e envio de informações.

## 💡 Diferenciais técnicos

- Desenvolvimento de uma solução de integração utilizando Python.
- Consumo de APIs REST.
- Implementação de autenticação HTTP Basic Auth.
- Gerenciamento de tokens de acesso.
- Recuperação automatizada de dados paginados.
- Processamento de respostas JSON.
- Transformação e codificação de informações.
- Construção de requisições HTTP GET e POST.
- Organização do código em funções.
- Tratamento de exceções.
- Análise de respostas e identificação de inconsistências.

## 🧩 Desafios técnicos

O principal desafio encontrado durante o desenvolvimento esteve relacionado à validação do conteúdo enviado na última etapa da integração.

Apesar da recuperação bem-sucedida das informações, a resposta final não foi reconhecida como válida pelo serviço externo.

Entre os aspectos que precisam ser investigados estão:

- Estrutura do payload.
- Formato esperado pela API.
- Concatenação das informações.
- Serialização dos dados.
- Codificação Base64.
- Tipo de conteúdo da requisição.
- Validação da resposta funcional.

A experiência reforçou a importância da análise de contratos de integração, documentação de APIs e validação de dados em diferentes etapas da comunicação entre sistemas.

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto possibilitou a aplicação e o aprofundamento de conhecimentos em:

- Programação com Python.
- Desenvolvimento back-end.
- Integração de sistemas.
- Consumo de APIs REST.
- Protocolo HTTP.
- Autenticação e autorização.
- Gerenciamento de tokens.
- Processamento de dados JSON.
- Paginação de resultados.
- Codificação de informações.
- Estruturas de repetição.
- Modularização de código.
- Tratamento de exceções.
- Depuração de código.
- Análise de respostas HTTP.
- Resolução de problemas.
- Automação de processos.

## 🚀 Ambiente de desenvolvimento

O código foi desenvolvido em formato Jupyter Notebook e pode ser analisado utilizando:

- Google Colab.
- Jupyter Notebook.
- JupyterLab.
- Visual Studio Code com extensão Jupyter.

A principal dependência externa utilizada é a biblioteca Requests:

```bash
pip install requests
```

As bibliotecas `base64` e `json` fazem parte da biblioteca padrão do Python.

A execução integral do fluxo depende da disponibilidade da API original e de credenciais válidas e autorizadas.

## 🔒 Segurança e confidencialidade

Este projeto foi desenvolvido em um contexto específico de avaliação técnica.

Credenciais, tokens de acesso e endereços privados de integração não devem ser compartilhados publicamente.

Para futuras demonstrações, recomenda-se utilizar variáveis de ambiente, dados fictícios e respostas simuladas da API, permitindo apresentar a lógica da solução sem expor informações sensíveis.

## 🔮 Possibilidades de evolução

- Armazenamento de credenciais em variáveis de ambiente.
- Remoção de informações sensíveis dos registros de execução.
- Correção da validação da resposta final.
- Separação da lógica de integração em módulos.
- Implementação de type hints.
- Utilização de logging estruturado.
- Configuração de timeouts nas requisições.
- Implementação de tentativas automáticas em falhas transitórias.
- Validação dos dados retornados pela API.
- Tratamento específico de exceções HTTP.
- Criação de testes unitários.
- Simulação de respostas da API com mocks.
- Criação de um arquivo `requirements.txt`.
- Documentação dos contratos de integração.
- Transformação do notebook em uma aplicação Python modular.

## 📌 Contexto profissional

Este projeto foi desenvolvido durante um processo seletivo para uma oportunidade relacionada à implantação e integração de sistemas.

A experiência permitiu aplicar conhecimentos de programação em um cenário de avaliação técnica, envolvendo comunicação entre aplicações, interpretação de respostas, processamento de informações e investigação de problemas de integração.

O repositório possui finalidade demonstrativa e não representa um produto oficial da Fiqon.

## 👩‍💻 Autora

**Fernanda Larocca**

Desenvolvedora de Software | Analista de Sistemas

[![GitHub](https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fernandalarocca)
[![Portfólio](https://img.shields.io/badge/Portfólio-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-nu-steel-35.vercel.app/)

---

<div align="center">

  <sub>Desenvolvido por Fernanda Larocca.</sub>

  <br/>

  <sub>Python • REST API • HTTP • JSON • Base64 • System Integration</sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=120&section=footer"/>
