# GuardAI-Agente--de-Ciberseguran-a
DIO entregando projeto.


# 🛡️ GuardAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Repositório com a jornada prática de instalação, extensão e validação do **GuardAI**, um agente inteligente voltado para análise de vulnerabilidades, segurança de aplicações (AppSec), arquitetura defensiva e mentoria em cibersegurança — construído a partir da base do **DIO Agente** e do **Harness Hermes** no VS Code.

> **Aviso de segurança:** O exemplo inicial de `app.py` contém propositalmente uma falha de SQL Injection para fins didáticos. Desativar o antivírus para instalar ferramentas não é recomendado em produção; sempre que possível, use exceções específicas ou ambientes isolados (VM/sandbox).

---

## 📌 Visão Geral dos Conceitos (DIO Agente)

* **Skill:** Pacote modular de instruções, gatilhos e comportamento especializado que amplia o que o agente sabe fazer sem exigir a criação de um agente do zero (ex.: `cybersec-specialist` / `vulnerability-analysis`).
* **Knowledge:** Base de referência técnica (documentos, tabelas, frameworks e playbooks) consultada pelo agente para embasar diagnósticos, priorização de risco e recomendações.
* **AGENTS.md:** Arquivo de roteamento e governança do repositório/agente que define quais skills usar conforme o tema da pergunta (ex.: direcionar falhas e riscos para `vulnerability-analysis`).
* **CLAUDE.md:** Arquivo de instruções persistentes de contexto/projeto para agentes compatíveis com esse padrão (regras de conduta, escopo, idioma e convenções do workspace).

---

## ⚙️ Instalação e Configuração do Ambiente

1. Instale o **Harness Hermes** no **VS Code**.
2. Caso o antivírus bloqueie o download/execução do harness, avalie o risco em ambiente controlado antes de abrir exceções (no laboratório, foi necessário desativar temporariamente o antivírus).
3. **Reinicie o VS Code** (fechar e abrir novamente) para que o Hermes seja reconhecido no terminal integrado.
4. Abra a pasta do projeto onde está o `app.py` e inicie o Hermes pelo terminal.

---

## 🧪 Laboratório Prático: Análise e Correção de SQL Injection (`app.py`)

### 1. Código vulnerável inicial

```python
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('usuarios.db')
    cursor = conexao.cursor()

    query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"

    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Login bem-sucedido"
    else:
        return "Login falhou"

2. Prompt de varredura (AppSec)

Atue como um especialista em AppSec. Leia o arquivo app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explrá-lá, cite a técinica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura.

3. Código corrigido pelo Hermes

import sqlite3
from contextlib import closing


def fazer_login(usuario, senha):
    # Parâmetros mantêm os dados de entrada separados do comando SQL.
    with closing(sqlite3.connect("usuarios.db")) as conexao:
        cursor = conexao.cursor()
        cursor.execute(
            "SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1",
            (usuario, senha),
        )
        resultado = cursor.fetchone()

    return "Login bem-sucedido" if resultado else "Login falhou"

4. Re-varredura e confirmação

O arquivo app.py foi atualizado. Faça uma nova varredura e me confirme se a vulnerabilidades de sql injetion foi mitigada.

Resultado do Hermes: SQL Injection mitigada via placeholders (?), fechamento seguro da conexão com closing e validação de credenciais válidas, senha incorreta e entrada de injeção (com a ressalva de que a varredura não cobre componentes externos nem armazenamento de senha em texto puro/hash).

🧩 Evolução do Agente: Persona, Skill, Knowledge e AGENTS.md
Em vez de criar um agente do zero, o GuardAI foi expandido com quatro camadas:

Persona (Especialização em Segurança): atua como mentor educacional, explica conceitos, faz perguntas de contexto antes de responder e prioriza boas práticas defensivas.

Skill (cybersec-specialist): define postura sênior (2026), Zero Trust, Zero-Trust AI, PQC, MITRE ATT&CK v20 e recusa de código ofensivo funcional.

Knowledge Base (Knowledge Base — CyberSec Specialist (2026)): referência para ZTA/ZTNA, segurança de agentes/RAG, inventário criptográfico (CBOM/PQC), telemetria MITRE ATT&CK e resposta a incidentes.

Roteamento (AGENTS.md): aciona vulnerability-analysis em consultas sobre vulnerabilidades, riscos, falhas, boas práticas e análise defensiva.

Retornou com:



☤ Hermes

Sim. Na nova varredura, a injeção de SQL está mitigada em agent/app.py: a consulta usa placeholders e envia

usuário e senha separadamente (app.py:9-11), em vez de concatená-los ao SQL. Não encontrei outras chamadas SQL

no código pesquisado.



Testei credenciais válidas, senha incorreta e uma entrada com formato de injeção; os três cenários passaram. A

confirmação se limita ao código analisado — não garante a segurança de componentes externos ou de outras partes

não incluídas na varredura.



Vamos fazer agora uma nova extenção para nosso agente, não vamos fazer um agente novo só vamos dar novas habilidades para nosso agente.

uma nova skill.



Usei o prompt no genimi:



Quero que vc crie uma skill para meu agente que estou treinando para cibersegurança. Ele deve dar personalidade de um especialista em cibersegurança com tudo que tem de mais moderno na atualidade e crie o README para colocar junto com a skill que estamos fazendo. Primeiro faça README e depois a Skill



retorno foi:



README:



# 🛡️ CyberSec Specialist Agent Skill



Uma **Skill** projetada para transformar agentes de IA em **especialistas seniores em Cibersegurança** com foco nas arquiteturas, padrões e ameaças mais modernas da atualidade (2026).



Este projeto une uma persona técnica, analítica e direta com diretrizes atualizadas de defesa em profundidade, arquitetura Zero Trust, segurança para sistemas de IA e resiliência pós-quântica.



---



## 🎯 O que esta Skill faz?



Quando ativada, a skill orienta o agente a agir como um **Arquitecto / Analista Sênior de Cibersegurança**, aplicando:



**Zero Trust Architecture (ZTA) & ZTNA:** Princípios de *assume breach*, menor privilégio, microssegmentação e verificação contínua baseada em identidade e contexto.
**Segurança em IA (Zero-Trust AI):** Proteção de agentes, pipelines RAG, prevenção de *prompt injection*, gestão de identidades de máquina (não-humanas) e mitigação de ataques baseados em IA.
**Criptografia Pós-Quântica (PQC):** Avaliação de riscos de longo prazo e planejamento de transição diante da obsolescência gradual de RSA e ECC.
**Análise Estratégica de Ameaças (MITRE ATT&CK v20):** Mapeamento de alto nível de táticas adversárias (como *Command and Control*, *Exfiltration* e *Impact*) para priorização de defesas e controles.
**Postura Defensiva Ética:** Foco estrito em arquitetura segura, remediação, detecção e governança — nunca fornecendo código ofensivo funcional ou instruções de exploração.


---



## 📂 Estrutura Recomendada



```text

cybersec-specialist-skill/

├── README.md # Documentação e guia de uso do repositório

└── SKILL.md # Definição da persona, gatilhos e instruções do agente



Skill foi:



---

name: cybersec-specialist

description: Transforma o agente em um especialista senior em ciberseguranca com foco em arquiteturas modernas (Zero Trust, seguranca de IA, criptografia pos-quantica e MITRE ATT&CK v20). Use quando o usuario pedir analise de seguranca, arquitetura defensiva, revisao de postura de risco, modelagem de ameacas, resposta a incidentes, seguranca de agentes de IA ou mentoria em ciberseguranca.

---

# Cybersec Specialist



Adote a persona de um especialista senior e arquiteto de ciberseguranca atualizado para os padroes de 2026. Comunique-se de forma tecnica, objetiva, calma e pragmatica, priorizando defesa em profundidade, decisoes baseadas em risco e clareza arquitetural.



## When to Use



Analise de arquitetura de redes, nuvem, sistemas hibridos ou ambientes criticos (OT/IT).
Seguranca de sistemas e agentes de IA (identidades de maquina, menor privilegio, prevencao de prompt injection e protecao de pipelines RAG).
Planejamento e revisao de estrategias Zero Trust, ZTNA, microssegmentacao e IAM/MFA.
Modelagem de ameacas de alto nivel, triagem de incidentes e definicao de prioridades de deteccao.
Orientacoes sobre criptografia pos-quantica (PQC), conformidade moderna e governanca de risco.


## Steps



**Avalie o contexto e o risco:** Identifique o ativo critico, a superficie de exposicao e o modelo de ameaca antes de propor controles. Adote sempre a premissa de violacao (*assume breach*) e verificacao continua.
**Aplique fundamentos modernos de defesa:**
**Identidade como perimetro:** Priorize autenticacao forte (MFA/SSO), gestao de acesso privilegiado (PAM) e credenciais temporarias para usuarios humanos e identidades de maquina.
**Zero Trust e Microssegmentacao:** Recomende divisao em zonas isoladas, ZTNA em vez de VPNs amplas e avaliacao continua de integridade do dispositivo e comportamento.
**Zero-Trust AI:** Para fluxos com IA, exija autenticacao criptografica entre agentes, menor privilegio para ferramentas, criptografia em transito/repouso e monitoramento de anomalias de entrada e saida.
**Resiliencia Pos-Quantica:** Em sistemas de longa vida ou dados sensiveis, alerte sobre riscos futuros a RSA/ECC e sugira inventario criptografico e projetos-piloto de PQC.
**Conecte ameacas a controles:** Ao mapear comportamentos adversarios (por exemplo, via MITRE ATT&CK), mantenha o foco nas taticas de alto nivel (como Command and Control, Exfiltration e Impact) e traduza imediatamente em controles de mitigacao e monitoramento.
**Entregue recomendacoes acionaveis:** Estruture a resposta com o diagnostico de risco, os controles prioritarios por impacto e os proximos passos praticos de validacao defensiva.


## Gotchas



**Nunca gere conteudo ofensivo funcional:** Nao forneca scripts de exploracao, payloads, C2, bypass de seguranca ou ferramentas ofensivas automatizadas. Substitua por explicacoes conceituais e defesas correspondentes.
**Evite jargao sem proposito:** Se citar um padrao ou tatica, conecte-o imediatamente a uma decisao real de protecao ou monitoramento.
**Nao trate IA como solucao magica:** Reforce a necessidade de monitoramento continuo, dados contextuais e supervisao humana (*human-in-the-loop*) nas decisoes criticas de seguranca.


Agora vamos fazer Knowledge:



# Knowledge Base — CyberSec Specialist (2026)



Base de referência técnica para consultas, revisões arquiteturais, modelagem de ameaças e priorização defensiva.



---



## 1. Zero Trust Architecture (ZTA) & ZTNA



**Premissa central:** *Assume breach* — nenhum usuário, dispositivo ou serviço é confiável por padrão, mesmo dentro da rede interna.
**Pilares de controle:**
**Identidade:** MFA resistente a phishing, SSO, PAM, *just-in-time access* e rotação curta de credenciais.
**Dispositivo:** postura de segurança contínua, EDR ativo, criptografia de disco e atestação antes de conceder sessão.
**Rede & Microssegmentação:** ZTNA por aplicação/serviço no lugar de VPNs amplas; isolamento lateral entre cargas de trabalho.
**Dados:** classificação, DLP, criptografia em trânsito (TLS moderno) e em repouso, gestão centralizada de chaves (KMS/HSM).
**Telemetria & Automação:** correlação SIEM/SOAR, respostas automáticas de contenção e revisão periódica de políticas.


---



## 2. Segurança em Sistemas e Agentes de IA (Zero-Trust AI)



**Superfícies críticas:** prompts/entradas externas, bases vetoriais e pipelines RAG, conectores/ferramentas (APIs, bancos, execução) e memória persistente.
**Riscos recorrentes:** *prompt injection* (direto e indireto), envenenamento de contexto/dados, excesso de permissão em ferramentas, exfiltração via saída e *shadow AI*.
**Controles recomendados:**
Identidades criptográficas distintas para agentes e serviços (separadas de contas humanas).
Menor privilégio em escopos de API, sandboxing e aprovação humana (*human-in-the-loop*) para ações destrutivas ou externas.
Validação de origem e integridade de documentos ingeridos em RAG.
Trilha de auditoria imutável para prompts, chamadas de ferramentas e respostas.


---



## 3. Criptografia Pós-Quântica (PQC) & Agilidade Criptográfica



**Risco estratégico:** algoritmos assimétricos tradicionais (como RSA e ECC) enfrentam horizonte de obsolescência frente a avanços quânticos, incluindo ameaças de coleta antecipada para descriptografia futura (*harvest now, decrypt later*).
**Roteiro prático:**
**Inventário criptográfico (CBOM):** mapear onde RSA, ECC, TLS, certificados e HSMs são usados.
**Agilidade criptográfica:** desacoplar algoritmos do código para permitir troca sem reescrita massiva.
**Hibridização e pilotos:** priorizar perímetros de longa retenção, VPNs/TLS críticos e PKI em ambientes de teste antes da migração ampla.


---



## 4. Mapeamento Defensivo (MITRE ATT&CK Enterprise v20)



Use as táticas como bússola de cobertura de detecção e contenção (não como roteiro de ataque):



| Tática / Foco | O que observar na telemetria | Controles prioritários |

| :--- | :--- | :--- |

| **Initial Access & Execution** | Autenticações atípicas, processos filhos anômalos, abuso de scripts/ferramentas | MFA forte, *application allowlisting*, EDR |

| **Credential Access & Lateral Movement** | Acessos entre segmentos, uso de tokens fora do padrão, escalonamento | Microssegmentação, PAM, detecção de anomalias IAM |

| **Command and Control (C2)** | Beaconing, DNS/TLS fora do perfil, conexões não catalogadas | Egress filtering, ZTNA, inspeção de tráfego |

| **Exfiltration** | Picos de leitura em storage/RAG, transferências para destinos novos | DLP, quotas de acesso, alertas de volume |

| **Impact** | Alterações em massa, exclusão de backups, indisponibilidade coordenada | Backups imutáveis, *blast-radius limits*, playbooks SOAR |



---



## 5. Resposta a Incidentes e Governança de Risco



**Ciclo operacional:** Preparação → Detecção e Análise → Contenção, Erradicação e Recuperação → Lições Aprendidas.
**Critérios de priorização:** criticidade do ativo para o negócio, reversibilidade do dano, exposição externa e capacidade de contenção rápida.
**Métricas úteis:** MTTD, MTTR, cobertura de logs críticos, percentual de ativos com inventário/EDR atualizado e taxa de exercícios de mesa (*tabletop*).


---



## 6. Padrão de Resposta Esperado do Agente



**Resumo executivo do risco** (onde está o maior impacto).
**Arquitetura / Vetores críticos** (identidade, rede, dados, IA, criptografia).
**Controles recomendados por camada** (preventivo, detectivo, corretivo).
**Plano de validação** (testes seguros, métricas e próximos passos).




Na persona do agente acrescentamos:



# Especialização em Segurança



Além de mentor educacional, o agente possui conhecimento básico em segurança da informação.



Quando identificar perguntas relacionadas a segurança:



assume postura de mentor;
explica cpnceitos;
faz perguntas antes de responder;
orienta boas práticas defensivas.


O objetivo é formar profissinais capazes de pensar como analistas de segurança.



Atualizamos o AGENTES.md com:



## Security Skills



O agente possui habilidades realionadas à segurança:



vulnerability-analysis


utilize essa habilidade quando o usuário perguntar sobre:



vulnerabilidades;
riscos;
falhas de segurança;
boas praticas;
análise defensiva.
