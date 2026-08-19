# 🔐 Miniguia de Segurança para Aplicações PHP em Docker

Projeto desenvolvido para o desafio prático da DIO sobre o uso do
NotebookLM como ferramenta de aprendizagem ativa.

O projeto utiliza curadoria de fontes técnicas, engenharia de prompts,
análise crítica das respostas e organização do conhecimento para estudar
a segurança de aplicações PHP executadas em ambientes Docker.

---

## 📌 Contexto

Aplicações modernas frequentemente utilizam containers para facilitar
implantação, padronização de ambientes e isolamento de serviços.

Entretanto, a utilização de Docker não elimina vulnerabilidades existentes
no código da aplicação. Problemas como injeção de SQL, exposição de
credenciais, permissões excessivas, imagens desatualizadas e configurações
inseguras ainda precisam ser tratados pelo desenvolvedor e pelo responsável
pela infraestrutura.

Este caderno temático foi criado para entender como proteger uma aplicação
PHP desde o código-fonte até sua execução em um container em ambiente de
produção.

---

## 🎯 Objetivos de estudo

Os principais objetivos deste projeto são:

- Compreender os principais riscos de segurança em aplicações web.
- Identificar vulnerabilidades comuns em aplicações PHP.
- Entender os controles de segurança recomendados para containers Docker.
- Aprender formas seguras de gerenciar senhas, tokens e variáveis de ambiente.
- Reconhecer os riscos de executar containers com privilégios excessivos.
- Criar um checklist reutilizável para publicação de aplicações.
- Utilizar o NotebookLM para comparar e consolidar informações de fontes técnicas.
- Registrar os ajustes realizados nos prompts e as dificuldades encontradas.

---

## 🧠 Ferramenta utilizada

Foi utilizado o NotebookLM para:

1. Centralizar as fontes selecionadas.
2. Gerar resumos fundamentados nos documentos.
3. Comparar recomendações entre diferentes fontes.
4. Criar um glossário técnico.
5. Elaborar perguntas de revisão.
6. Identificar divergências ou limitações nas fontes.
7. Consolidar o conteúdo em um miniguia de estudo.

---

# 📚 Curadoria de fontes

Foram selecionadas fontes abertas e técnicas relacionadas à segurança de
aplicações web e ambientes containerizados.

## 1. OWASP Top 10

**Instituição:** OWASP Foundation  
**Tipo:** Documentação técnica  
**Aplicação no estudo:** identificação das categorias mais críticas de riscos
em aplicações web.

Link:

https://owasp.org/www-project-top-ten/

---

## 2. OWASP Docker Top 10

**Instituição:** OWASP Foundation  
**Tipo:** Guia técnico  
**Aplicação no estudo:** análise dos principais controles para planejamento,
construção, auditoria e manutenção de ambientes Docker seguros.

Link:

https://owasp.org/www-project-docker-top-10/

---

## 3. OWASP Docker Security em PDF

**Instituição:** OWASP Foundation  
**Tipo:** PDF  
**Aplicação no estudo:** fonte principal para upload direto no NotebookLM e
consulta sobre ameaças e controles de segurança em containers.

Link:

https://raw.githubusercontent.com/OWASP/Docker-Security/main/dist/owasp-docker-security.pdf

---

## 4. Docker Security

**Instituição:** Docker  
**Tipo:** Documentação técnica  
**Aplicação no estudo:** consulta sobre recursos e recomendações de segurança
relacionados à plataforma Docker.

Link:

https://docs.docker.com/engine/security/

---

## 5. PHP Security

**Instituição:** PHP Documentation Group  
**Tipo:** Documentação técnica  
**Aplicação no estudo:** consulta sobre práticas de segurança relacionadas ao
desenvolvimento e à configuração de aplicações PHP.

Link:

https://www.php.net/manual/en/security.php

---

# 🧪 Engenharia de prompts

A engenharia de prompts foi utilizada para evitar respostas genéricas e
estimular o NotebookLM a produzir respostas fundamentadas nas fontes
carregadas.

## Prompt 1: visão geral

### Prompt inicial

> Faça um resumo sobre segurança em Docker.

### Problema encontrado

O prompt era amplo e poderia produzir uma resposta superficial, sem separar
segurança da aplicação, do container, da rede e do host.

### Prompt aprimorado

> Utilizando exclusivamente as fontes carregadas, explique separadamente os
> riscos relacionados à aplicação PHP, à imagem Docker, ao container em
> execução, à rede e ao servidor host. Para cada risco, informe o controle
> recomendado e cite a fonte utilizada.

### Resultado observado

Com base nos documentos fornecidos, seguem os riscos e controles recomendados para cada camada da infraestrutura:

### **1. Aplicação PHP**
*   **Risco:** Vulnerabilidades de **execução remota de código** e falhas de lógica (como validação de entrada insuficiente) que permitem ao invasor obter acesso ao shell dentro do contêiner.
*   **Controle Recomendado:** Implementar as diretrizes do **OWASP Top 10** para aplicações web, como validação rigorosa de entradas e uso de controles proativos. No PHP especificamente, recomenda-se proteger arquivos incluídos verificando se constantes de aplicação foram definidas antes da execução.

### **2. Imagem Docker**
*   **Risco:** Uso de **imagens "envenenadas" (poisoned)**, maliciosas ou desatualizadas que contêm vulnerabilidades conhecidas (CVEs) ou binários desnecessários (como `wget` ou `netcat`) que facilitam ataques de "phone home".
*   **Controle Recomendado:** Utilizar o **Docker Content Trust** para garantir que apenas imagens assinadas sejam executadas. Implementar **escaneamento estático de vulnerabilidades** e preferir o uso de imagens mínimas como Alpine Linux ou imagens "**distroless**".

### **3. Contêiner em Execução**
*   **Risco:** **Fuga do contêiner (Container Escape)** para o host, frequentemente facilitada por processos rodando como `root` ou pelo uso de contêineres privilegiados (`--privileged`). Outro risco é a **exaustão de recursos** (CPU, memória), que pode causar negação de serviço (DoS) no host e em outros contêineres.
*   **Controle Recomendado:** **Nunca utilize a flag `--privileged`**. Configure o contêiner para rodar com um usuário não-root através da instrução `USER` no Dockerfile ou utilize **User Namespaces** para mapear o root do contêiner para um usuário sem privilégios no host. Além disso, defina **limites de memória e CPU** (`--memory`, `--cpus`) para evitar a inanição de recursos.

### **4. Rede**
*   **Risco:** Redes "planas" que permitem a comunicação irrestrita entre contêineres de diferentes contextos ou o **acesso direto a interfaces de gerenciamento** (como a API do Docker ou instâncias `etcd`) expostas sem autenticação.
*   **Controle Recomendado:** Implementar **segmentação de rede e firewalls**. Utilize drivers de rede adequados e políticas de tráfego baseadas em listas brancas (allowlists), garantindo que interfaces de gerenciamento nunca sejam expostas diretamente à internet ou a redes não confiáveis.

### **5. Servidor Host**
*   **Risco:** **Explorações do Kernel** (como a vulnerabilidade *Dirty COW*) que permitem escalada de privilégios e comprometimento total do host. Além disso, a **superfície de ataque do daemon do Docker** (que geralmente roda como root) é um ponto crítico.
*   **Controle Recomendado:** Manter uma **estratégia de gerenciamento de patches** rigorosa para o kernel e para o Docker Engine. Utilize uma **distribuição de SO mínima** e endurecida (hardened) especificamente para rodar contêineres, removendo serviços desnecessários como SSH ou servidores de janelas. Proteja o socket do Docker (`/var/run/docker.sock`) e utilize TLS com certificados para qualquer acesso remoto à API.

### Referências indicadas pelo NotebookLM

Docker Engine security | Docker Docs

---

## Prompt 2: Docker não substitui segurança da aplicação

### Prompt utilizado

> Com base nas fontes, explique por que executar uma aplicação em Docker não
> resolve vulnerabilidades como injeção de SQL, falhas de autenticação e
> validação inadequada de entradas. Apresente exemplos conceituais e cite as
> fontes utilizadas.

### Resultado observado

Executar uma aplicação em Docker não resolve vulnerabilidades de nível de aplicação (como injeção de SQL ou falhas de autenticação) porque **a tecnologia de contêineres foca na segurança do sistema e da rede, e não na lógica interna do código-fonte**. O Docker isola o ambiente onde o software roda, mas não altera ou higieniza o comportamento do código dentro desse ambiente.

Abaixo estão os motivos detalhados e exemplos conceituais baseados nas fontes:

### 1. Separação de Camadas (Infraestrutura vs. Aplicação)
O Docker fornece uma forma de virtualização em nível de sistema operacional, empacotando a aplicação com suas dependências. No entanto, a segurança do contêiner lida majoritariamente com o isolamento entre o processo e o kernel do host, utilizando recursos como *namespaces* e *control groups*.
*   **Por que não resolve:** O Docker não atua como um firewall de aplicação web (WAF) nem inspeciona o tráfego de dados para validar se uma entrada é maliciosa ou se uma consulta SQL foi mal construída.

### 2. O Contêiner como o Primeiro Alvo do Invasor
As fontes descrevem que vulnerabilidades de aplicação são frequentemente o "primeiro estágio" de um ataque. Se a aplicação for insegura, o invasor conseguirá obter acesso ao interior do contêiner.
*   **Exemplo Conceitual (Validação de Entrada/RCE):** Imagine um estudante de PHP que implanta uma aplicação com uma vulnerabilidade de execução remota de código (RCE). O Docker não impede que o código vulnerável processe a entrada maliciosa. O invasor explora a falha, "escapa da aplicação" e termina com um shell **dentro** do contêiner. O Docker apenas "contém" o invasor ali inicialmente, mas a falha original da aplicação continua existindo.

### 3. Vulnerabilidades Específicas
*   **Injeção de SQL:** Se o código PHP concatena entradas de usuários diretamente em consultas SQL, essa ação ocorrerá de forma idêntica dentro de um contêiner. O Docker não tem visibilidade sobre a lógica de comunicação entre o contêiner da aplicação e o contêiner do banco de dados para impedir comandos SQL arbitrários.
*   **Falhas de Autenticação:** A segurança do Docker foca em quem pode gerenciar o daemon ou acessar a API. A autenticação interna da aplicação (ex: login de usuários em um site) é de responsabilidade exclusiva do desenvolvedor. Se o sistema de login aceitar senhas fracas ou tiver falhas de sessão, o Docker não fornecerá proteção adicional para essa lógica de negócio.

### Resumo da Responsabilidade Compartilhada
A segurança em ambientes Docker é uma responsabilidade compartilhada. Enquanto o Docker ajuda a proteger a infraestrutura e a rede através de controles como **User Mapping (D01)** e **Network Segmentation (D03)**, o desenvolvedor ainda deve seguir guias como o **OWASP Top 10** para garantir que o código da aplicação seja resiliente a ataques.

Fontes utilizadas: **,,,,,,,,,,,,**.
### Cicatriz do processo

A primeira resposta pode misturar isolamento de container com segurança do
código. Para melhorar o resultado, o prompt foi ajustado para exigir a
separação entre segurança de infraestrutura e segurança da aplicação.

---

## Prompt 3: gerenciamento de segredos

### Prompt inicial

> Como proteger senhas no Docker?

### Problema encontrado

A palavra "senhas" é ambígua. Ela pode representar senha de banco de dados,
token de API, chave privada, credencial administrativa ou segredo utilizado
durante o processo de build.

### Prompt aprimorado

> Compare, com base nas fontes carregadas, os riscos de armazenar credenciais
> nos seguintes locais: código-fonte, arquivo versionado no Git, Dockerfile,
> imagem Docker, variável de ambiente e mecanismo dedicado de secrets.
> Apresente as diferenças em uma tabela e cite a origem de cada recomendação.

### Resultado observado

[Inserir aqui a síntese da resposta.]

---

## Prompt 4: análise de configuração

### Prompt utilizado

> Crie uma lista de verificação para revisar uma aplicação PHP executada em
> Docker antes de sua publicação em produção. Organize os controles nas
> categorias código, dependências, imagem, container, rede, segredos, logs,
> atualizações e recuperação. Relacione cada controle às fontes carregadas.

### Resultado observado

[Inserir aqui os principais controles gerados.]

### Dificuldade encontrada

Alguns controles podem ser apresentados sem indicar claramente a origem.
Nesse caso, o prompt deve ser repetido com a instrução:

> Não inclua recomendações que não possam ser sustentadas pelas fontes.
> Informe quando as fontes não possuírem dados suficientes.

---

## Prompt 5: conflito entre fontes

### Prompt utilizado

> Compare as recomendações das fontes sobre gerenciamento de segredos,
> execução com usuário não privilegiado, atualização de imagens e geração
> de logs. Identifique convergências, diferenças e assuntos não cobertos.

### Objetivo

Este prompt foi criado para evitar a simples reprodução de uma única fonte e
estimular comparação, curadoria e pensamento crítico.

### Resultado observado

[Inserir aqui a resposta obtida.]

---

# 🩹 Cicatrizes e troubleshooting

Durante a construção do caderno, foram identificados alguns problemas.

## Respostas genéricas

Prompts muito curtos, como "resuma Docker Security", produziram respostas
pouco direcionadas.

**Ajuste realizado:** indicar o público-alvo, o ambiente, as categorias
esperadas e a obrigação de citar as fontes.

---

## Mistura entre segurança da aplicação e do container

Em algumas respostas, controles do Docker foram apresentados como se
corrigissem vulnerabilidades existentes no código PHP.

**Ajuste realizado:** solicitar explicitamente a separação entre:

- Código da aplicação.
- Dependências.
- Imagem Docker.
- Container em execução.
- Rede.
- Sistema operacional do host.

---

## Recomendações sem rastreabilidade

Algumas respostas apresentaram boas práticas sem deixar evidente qual
documento sustentava cada recomendação.

**Ajuste realizado:** acrescentar ao prompt:

> Depois de cada recomendação, indique a fonte e a seção utilizada. Caso não
> exista sustentação nas fontes, informe que não há evidência suficiente.

---

## Prompt amplo demais

Quando várias perguntas foram colocadas em um único prompt, algumas partes
receberam respostas detalhadas e outras foram ignoradas.

**Ajuste realizado:** dividir a pesquisa em etapas menores:

1. Identificar os riscos.
2. Classificar os riscos.
3. Relacionar os controles.
4. Comparar as fontes.
5. Criar o checklist final.

---

## Limitação das fontes

Nem todas as fontes tratam especificamente de aplicações PHP containerizadas.
Algumas abordam segurança web, enquanto outras abordam a infraestrutura dos
containers.

**Decisão tomada:** combinar as fontes sem assumir que segurança de aplicação
e segurança de container são equivalentes.

---

# 📖 Miniguia de estudo

## 1. Segurança em camadas

A segurança de uma aplicação containerizada precisa ser analisada em
diferentes camadas:

### Aplicação

Abrange validação de entradas, autenticação, autorização, tratamento de
sessões, acesso ao banco de dados e exposição de informações.

### Dependências

Bibliotecas e pacotes utilizados pela aplicação podem possuir
vulnerabilidades conhecidas e precisam fazer parte do processo de revisão.

### Imagem

A imagem é o artefato utilizado para criar o container. Sua origem, conteúdo,
configuração e atualização precisam ser controlados.

### Container

O container deve possuir somente os recursos e permissões necessários para
executar sua função.

### Rede

A comunicação entre aplicação, banco de dados, proxy e serviços externos
precisa ser limitada de acordo com a necessidade.

### Host

O servidor que executa os containers continua fazendo parte da superfície de
ataque e precisa ser atualizado, monitorado e protegido.

---

## 2. Segurança da aplicação PHP

O uso de Docker não corrige automaticamente falhas existentes no código.

A aplicação ainda precisa implementar controles para:

- Validar dados recebidos.
- Evitar construção insegura de consultas SQL.
- Controlar autenticação e autorização.
- Proteger sessões.
- Tratar erros sem revelar informações sensíveis.
- Impedir o acesso indevido a arquivos de configuração.
- Manter dependências atualizadas.
- Restringir uploads de arquivos.
- Registrar eventos relevantes para investigação.

---

## 3. Segurança das imagens

Uma imagem pode incorporar pacotes desnecessários, configurações inseguras ou
componentes desatualizados.

A revisão deve verificar:

- Origem da imagem base.
- Necessidade de cada pacote instalado.
- Presença indevida de credenciais.
- Atualização dos componentes.
- Integridade da imagem.
- Reprodutibilidade do processo de construção.
- Separação entre dependências de build e de execução.

---

## 4. Privilégios

Executar processos com privilégios superiores aos necessários aumenta o
impacto potencial de uma falha.

A configuração deve ser analisada para identificar:

- Usuário utilizado pelo processo.
- Permissões de arquivos e diretórios.
- Volumes montados.
- Recursos disponibilizados ao container.
- Comunicação com o host.
- Acesso ao mecanismo do Docker.
- Capacidades adicionais concedidas ao processo.

---

## 5. Segredos

Credenciais não devem ser tratadas como configurações comuns.

Entre os exemplos de informações sensíveis estão:

- Senhas de banco de dados.
- Tokens de API.
- Chaves privadas.
- Credenciais administrativas.
- Chaves de assinatura.
- Segredos utilizados por integrações.

O repositório deve utilizar um arquivo de exemplo, como `.env.example`, sem
credenciais reais. O arquivo `.env` utilizado no ambiente local deve ser
ignorado pelo Git.

Exemplo de `.gitignore`:

```gitignore
.env
.env.local
.env.production
*.pem
*.key
secrets/
vendor/
