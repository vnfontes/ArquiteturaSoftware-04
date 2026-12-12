# StreamBR – Documentação Arquitetural de uma Plataforma de Streaming

Projeto final de **Arquitetura de Software**: documentação completa da arquitetura de uma plataforma de streaming de vídeo sob demanda. Entrega 100% conceitual, sem código.

**Autor:** Vinicius Fontes

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| `README.md` | Documento de arquitetura (este arquivo) |
| `diagramas/diagrama-componentes.png` / `.svg` | Diagrama de Componentes UML |
| `diagramas/diagrama-implantacao.png` / `.svg` | Diagrama de Implantação UML |
| `apresentacao/pitch-streambr.pdf` | Slides do pitch (10 a 15 minutos) |
| `docs/roteiro-pitch.md` | Roteiro de fala do pitch, com tempos |
| `docs/rubrica-peer-review.md` | Rubrica de avaliação entre pares |

---

## Parte 1 – Análise do cenário e requisitos

### 1.1 Cenário

A **StreamBR** é uma plataforma brasileira de streaming de filmes e séries por assinatura. O assinante acessa o catálogo pelo navegador, pelo aplicativo de celular ou pela Smart TV, busca títulos, assiste e retoma de onde parou. A equipe de conteúdo cadastra novos títulos por um painel administrativo, e cada vídeo enviado precisa ser convertido em várias qualidades para rodar bem em qualquer conexão.

Números do negócio adotados como base do projeto:

| Dado | Valor |
|---|---|
| Assinantes | 200 mil |
| Catálogo | cerca de 5 mil títulos |
| Pico de reproduções simultâneas | 10 mil |
| Pico em estreias de grandes títulos | até 30 mil (3x o pico normal) |
| Taxa média de vídeo | 4 Mbps por reprodução |

**O que isso significa na prática:** 10 mil reproduções × 4 Mbps = **40 Gbps** de vídeo saindo da plataforma no pico normal, e até **120 Gbps** em uma estreia. Nenhum servidor próprio de uma empresa deste porte entrega isso; o vídeo precisa ser servido por uma rede de distribuição de conteúdo (CDN). Esse cálculo é o ponto de partida de toda a arquitetura.

### 1.2 Requisitos não-funcionais (RNFs)

| Categoria | Requisito |
|---|---|
| Desempenho | A busca responde em até 200 ms (p95); a página inicial e o catálogo em até 300 ms (p95); a reprodução começa em até 3 s (p95) |
| Disponibilidade | 99,9% ao mês (no máximo cerca de 43 minutos de indisponibilidade por mês) |
| Recuperação | Perda máxima de dados (RPO) de 5 minutos; tempo máximo para voltar ao ar (RTO) de 1 hora |
| Escalabilidade | Suportar o pico de 10 mil reproduções simultâneas e estreias de até 3x esse valor |
| Segurança | Conteúdo licenciado protegido contra acesso não autorizado; senhas armazenadas com hash; tráfego com TLS; dados pessoais conforme a LGPD |
| Compatibilidade | Funcionar em web, Android, iOS e Smart TVs, com qualidade adaptativa conforme a conexão |
| Manutenibilidade | Deploy completo em até 30 minutos e rollback em até 15 minutos |

> As metas numéricas acima são valores adotados para o cenário do projeto, definidos para tornar a arquitetura mensurável e defensável.

### 1.3 Restrições

| Restrição | Impacto na arquitetura |
|---|---|
| **Orçamento limitado** | Preferir serviços gerenciados e pagos por uso; evitar infraestrutura ociosa; usar instâncias Spot para tarefas que toleram interrupção |
| **Equipe pequena** (cerca de 5 desenvolvedores) | Evitar complexidade operacional: poucos componentes para implantar, monitorar e manter |
| **Nuvem AWS** | Aproveitar serviços gerenciados da AWS (ECS Fargate, RDS, S3, CloudFront, SQS) |
| **Pagamento por gateway de terceiros** | A plataforma não armazena dados de cartão, o que reduz risco e escopo de segurança |
| **LGPD** | Dados pessoais protegidos e hospedados no Brasil (região de São Paulo) |
| **Licenciamento de conteúdo** | O vídeo só pode ser acessado por assinantes com assinatura ativa |

### 1.4 Atributos de qualidade priorizados (ISO 25010)

| Prioridade | Atributo (ISO 25010) | Meta mensurável | Justificativa da priorização |
|---|---|---|---|
| **1** | **Eficiência de desempenho** | Início da reprodução em até 3 s (p95); busca em até 200 ms (p95) | O produto é a experiência de assistir. Vídeo que demora para começar ou trava faz o assinante cancelar. O volume (40 a 120 Gbps) torna o desempenho o desafio central |
| **2** | **Confiabilidade** (disponibilidade e recuperabilidade) | 99,9% ao mês; RPO de 5 min; RTO de 1 h | Estreias e horários nobres concentram a audiência; cair nesses momentos significa perder receita e reputação |
| **3** | **Segurança** | Conteúdo acessível apenas com URLs assinadas de curta duração (até 10 minutos); nenhum dado de cartão armazenado | O catálogo é um ativo licenciado e a plataforma guarda dados pessoais. Vazar conteúdo ou dados gera risco contratual e legal |
| **4** | **Manutenibilidade** | Deploy em até 30 min; rollback em até 15 min | Com equipe pequena, cada hora gasta operando infraestrutura é uma hora a menos construindo produto |
| **5** | **Compatibilidade** (interoperabilidade) | Reprodução adaptativa (HLS, três ou mais qualidades) em web, Android, iOS e TV | O assinante assiste em vários aparelhos; sem isso, parte da base fica sem acesso |

---

## Parte 2 – A arquitetura

### 2.1 Estilo escolhido e por quê

**Decisão:** um **monolito modular** para o núcleo do negócio, acompanhado de **componentes de apoio separados** onde a carga tem natureza muito diferente: entrega de vídeo (CDN + armazenamento de objetos), busca (serviço especializado) e transcodificação (worker assíncrono com fila).

Em termos práticos, o núcleo é um "food truck" (uma única aplicação simples de operar) e os pontos de carga pesada são serviços dedicados, com a CDN fazendo o trabalho de uma grande rede de distribuição.

| Decisão | Por que, com base nos requisitos | O que pagamos (trade-off) |
|---|---|---|
| **Monolito modular** para Contas, Assinaturas, Catálogo, Reprodução e Histórico | Equipe pequena e orçamento limitado: um só artefato para implantar, testar e monitorar. A API em si não é o gargalo; o gargalo é o vídeo | A API escala como um bloco só; mitigado com duas ou mais instâncias atrás do balanceador e com módulos de fronteiras claras, que permitem extrair um deles no futuro |
| **CDN + armazenamento de objetos** para o vídeo | 40 a 120 Gbps não passam por servidores de aplicação. A CDN entrega de pontos próximos ao usuário e atende à meta de 3 s | O custo de transferência de dados da CDN é o maior item de despesa; mitigado com bom cache e compressão |
| **Transcodificação assíncrona** (fila + workers) | Converter vídeo é pesado e lento; não pode competir com a API nem travar o painel. A fila absorve picos de upload | Um título leva alguns minutos para ficar disponível; workers em Fargate Spot podem ser interrompidos, e a fila reprocessa o item |
| **Serviço de Busca dedicado** (OpenSearch) | Busca por texto em 200 ms (p95) com tolerância a erros de digitação, difícil de garantir só com o banco relacional | Mais um componente a operar e a manter sincronizado com o catálogo (indexação) |
| **Cache (Redis)** | Catálogo e home são lidos muito mais do que escritos; o cache protege o banco e reduz a latência | Dados em cache podem ficar levemente desatualizados; definimos tempo de expiração curto |
| **Banco relacional com réplica** (PostgreSQL) | Contas, assinaturas e pagamentos exigem consistência (ACID) | Escrita concentrada em um nó; a réplica cobre falhas e leituras, não escrita extra |
| **ECS Fargate** em vez de Kubernetes | Contêineres sem gerenciar servidores nem cluster: menos operação para uma equipe pequena | Menos controle fino e certa dependência da AWS |

**Alternativa descartada, microsserviços para tudo:** dariam deploy independente por módulo, mas para uma equipe de cerca de 5 pessoas o custo de rede, monitoramento e coordenação superaria o benefício. O monolito modular entrega o que o negócio precisa agora, com um caminho de evolução aberto.

### 2.2 Diagrama de Componentes

![Diagrama de Componentes](diagramas/diagrama-componentes.png)

As setas partem de quem chama (dependência).

#### Responsabilidade de cada componente

| Componente | Responsabilidade |
|---|---|
| **App Cliente** (Web, Mobile, TV) | Interface do assinante: navegar, buscar, assistir e retomar a reprodução |
| **Painel Admin** | Interface da equipe de conteúdo: cadastrar títulos e enviar vídeos |
| **API Gateway / Load Balancer** | Ponto de entrada único das requisições; distribui a carga entre as instâncias do backend |
| **Backend Principal (Monolito Modular)** | Executa as regras de negócio, dividido nos módulos abaixo |
| ↳ Autenticação e Contas | Cadastro, login, sessões e dados do assinante |
| ↳ Assinaturas e Cobrança | Planos, status da assinatura e integração com o gateway de pagamento |
| ↳ Catálogo | Títulos, temporadas, metadados e disponibilidade; alimenta o índice de busca |
| ↳ Reprodução | Verifica a assinatura e emite URLs assinadas de curta duração para o vídeo |
| ↳ Histórico | Registra o progresso ("continuar assistindo") e a lista de títulos assistidos |
| **Serviço de Busca** | Busca por texto no catálogo com resposta em até 200 ms |
| **Cache (Redis)** | Guarda respostas frequentes (home, catálogo, sessões) para reduzir latência e carga no banco |
| **Banco Relacional (Primário)** | Armazena contas, assinaturas, catálogo e histórico |
| **Banco Relacional (Réplica)** | Cópia do primário; assume em caso de falha e atende leituras |
| **Armazenamento de Objetos** | Guarda os vídeos originais e as versões convertidas (HLS) |
| **CDN** | Entrega os segmentos de vídeo a partir de pontos próximos ao usuário, com cache |
| **Fila de Mensagens** | Recebe pedidos de transcodificação e desacopla o upload da conversão |
| **Worker de Transcodificação** | Converte cada vídeo em várias qualidades e o grava no armazenamento |
| **Gateway de Pagamento** (externo) | Processa cobranças e guarda os dados de cartão (fora do escopo da plataforma) |

### 2.3 Diagrama de Implantação

![Diagrama de Implantação](diagramas/diagrama-implantacao.png)

#### Consistência entre os dois diagramas

Todo componente do diagrama de componentes aparece em um nó da implantação:

| Componente | Onde roda na implantação |
|---|---|
| App Cliente | Dispositivo do usuário (web, celular, TV) |
| Painel Admin | Estação de trabalho da equipe de conteúdo |
| API Gateway / Load Balancer | Application Load Balancer (sub-rede pública), com acesso em mais de uma zona de disponibilidade |
| Backend Principal (Monolito Modular) | Contêineres Docker no ECS Fargate (Serviço Web), com uma instância em cada zona (AZ-a e AZ-b) |
| Serviço de Busca | Amazon OpenSearch (sub-rede privada de dados) |
| Cache (Redis) | Amazon ElastiCache for Redis (sub-rede privada de dados) |
| Banco Relacional (Primário) | Amazon RDS PostgreSQL, zona AZ-a |
| Banco Relacional (Réplica) | Amazon RDS PostgreSQL, zona AZ-b |
| Armazenamento de Objetos | Amazon S3 |
| CDN | Amazon CloudFront (borda), com o S3 como origem |
| Fila de Mensagens | Amazon SQS |
| Worker de Transcodificação | Contêineres Docker no ECS Fargate Spot (Workers) |
| Gateway de Pagamento | Sistema externo (SaaS), acessado por HTTPS |

#### Decisões de implantação

- **Duas zonas de disponibilidade:** o backend e o banco têm presença em AZ-a e AZ-b; se uma zona falhar, a outra continua atendendo.
- **Sub-redes separadas:** só o balanceador fica em sub-rede pública; aplicação e dados ficam em sub-redes privadas, o que reduz a superfície de ataque.
- **Autoscaling do serviço web:** o número de instâncias do monolito cresce com a carga e volta ao normal depois do pico, mantendo o custo proporcional ao uso.
- **Workers em Fargate Spot:** a transcodificação tolera interrupção (a fila devolve o item), então usa capacidade mais barata.
- **Região de São Paulo (sa-east-1):** menor latência para o público brasileiro e dados pessoais hospedados no Brasil.

### 2.4 Fluxos principais

**Assistir a um título (dar "play"):**

1. O App Cliente envia a requisição HTTPS ao Load Balancer, que a encaminha a uma instância do backend.
2. O módulo de Autenticação valida a sessão e o de Assinaturas confirma que a assinatura está ativa (consultando o cache e, se preciso, o banco).
3. O módulo de Reprodução gera uma URL assinada de curta duração para o manifesto HLS do vídeo.
4. O aplicativo pede os segmentos de vídeo diretamente à CDN, usando essa URL.
5. A CDN responde pelo cache; se não tiver o segmento, busca no S3 (origem).
6. Durante a reprodução, o aplicativo envia o progresso ao módulo de Histórico, que o grava no banco.

**Publicar um novo título:**

1. A equipe de conteúdo cadastra o título no Painel Admin e envia o vídeo por uma URL assinada, direto para o S3.
2. O backend publica um evento na fila de mensagens.
3. Um Worker consome o evento, converte o vídeo em várias qualidades (HLS) e grava o resultado no S3.
4. O módulo de Catálogo marca o título como disponível e atualiza o índice do Serviço de Busca.

---

## Riscos, pontos únicos de falha e crescimento

| Risco / ponto único de falha | Como a arquitetura responde |
|---|---|
| **Banco de dados primário** | RDS com réplica em outra zona e failover; cópias de segurança automáticas para cumprir o RPO de 5 minutos |
| **Backend** | Pelo menos duas instâncias em zonas diferentes atrás do balanceador; as instâncias são substituídas automaticamente se falharem |
| **Cache fora do ar** | O sistema continua funcionando lendo do banco, com desempenho reduzido (degradação, não queda) |
| **Serviço de Busca fora do ar** | A navegação pelo catálogo e a reprodução seguem funcionando; só a busca por texto fica indisponível |
| **Falha de um worker Spot** | A mensagem volta à fila e outro worker a reprocessa |
| **Provedor de pagamento indisponível** | A reprodução de assinantes ativos não depende dele; só novas cobranças e assinaturas ficam pendentes e são reprocessadas depois |
| **Estreia com 3x a audiência** | A CDN absorve o vídeo; o serviço web escala com o autoscaling; o cache protege o banco; é feito aquecimento (pré-carga) do cache da CDN antes do lançamento |
| **Crescimento de 10x em 1 mês** | Vídeo e busca escalam bem (CDN e OpenSearch). O primeiro limite é a escrita no banco relacional, tratado com cache agressivo, réplicas de leitura e, se necessário, extração do módulo mais pressionado (Histórico, por exemplo) para um serviço próprio |

---

## Parte 3 – Apresentação e Peer Review

- **Pitch (10 a 15 minutos):** [`apresentacao/pitch-streambr.pdf`](apresentacao/pitch-streambr.pdf), com o roteiro de fala em [`docs/roteiro-pitch.md`](docs/roteiro-pitch.md)
- **Rubrica de peer review:** [`docs/rubrica-peer-review.md`](docs/rubrica-peer-review.md)

---

## Parte 4 – Reflexão

**Qual a importância do Diagrama de Implantação para a equipe de infraestrutura/DevOps?**

O diagrama de componentes diz **o que** existe no sistema; o de implantação diz **onde e como** cada parte roda. Para quem cuida de infraestrutura e DevOps, é a planta de obra: mostra quais serviços de nuvem serão provisionados, em quais zonas e sub-redes, onde ficam os balanceadores, os bancos e as filas, quais componentes têm redundância e por onde o tráfego passa. Com ele, a equipe consegue estimar custo, planejar a automação (infraestrutura como código e pipelines), definir regras de rede e segurança, desenhar monitoramento e alertas, e simular falhas ("e se a zona AZ-a cair?") antes de elas acontecerem. Sem esse diagrama, o software fica "no ar" da cabeça de cada pessoa, e as decisões de infraestrutura viram improviso. Ele também precisa ser consistente com o diagrama de componentes: se um componente não tem lugar na implantação, ele ainda não é uma solução real.

**Por que o Peer Review é uma ferramenta poderosa de aprendizado em arquitetura de software?**

Avaliar o projeto de outra pessoa obriga a sair da posição de quem desenhou e assumir a de quem precisa entender, questionar e justificar. Ao fazer isso, desenvolvemos o senso crítico: aprendemos a perguntar "de onde vem esse requisito?", "o que acontece se esse componente cair?", "essa seta aponta para o lugar certo?". Também ficamos expostos a contextos e soluções diferentes, o que ajuda a reconhecer padrões que funcionam (como cache na frente do banco ou uma fila para desacoplar tarefas pesadas) e anti-padrões (como um gateway que vira gargalo, acoplamento escondido entre serviços ou ausência de redundância). E receber a avaliação de outra pessoa mostra os pontos cegos do próprio projeto, que não enxergamos justamente por estarmos próximos demais dele. É o mesmo ciclo da vida profissional, em que revisão de arquitetura e de código é parte do trabalho.
