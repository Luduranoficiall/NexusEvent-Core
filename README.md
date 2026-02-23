Documentação Final: TCC (Microsserviços Cross-Platform)
Este é o projeto que mostra que você sabe integrar linguagens e sistemas no Linux.

Arquivo: README.md (Raiz do TCC)
Markdown
# 🚀 OmniQuote Core: Microservices Architecture

Ecossistema SaaS B2B integrado entre **C# (.NET 8)** e **Java (JDK 17)** rodando em ambiente Linux.

### 🏗️ Pilares da Arquitetura
1. **Integração Poliglota**: Gateway em C# orquestrando motor financeiro em Java via JSON.
2. **Strategy Pattern**: Troca dinâmica de regras de planos (VIP/Starter) sem alteração no Core.
3. **Resiliência e Observabilidade**: Health Checks integrados e Logs Estruturados para monitoramento.
4. **Segurança JWT**: Autenticação baseada em claims para proteção de endpoints financeiros.

### 🛠️ Stack Técnica
- **Linguagens**: C# e Java.
- **Padrões**: Strategy, Repository, DAO, Circuit Breaker (Health Check).
- **Ambiente**: Linux (Terminal-focused).
2. Documentação Final: NexusEvent Core (C# Hard Especialista)
Este é o projeto isolado que o seu coordenador pediu agora, focado em performance pura.

Arquivo: README.md (Raiz do NexusEvent)
Markdown
# 🛡️ NexusEvent Core: High-Performance Event Orchestrator

Engine de mensageria assíncrona de alto nível desenvolvida em **C# .NET 8** para processamento de eventos em massa.

### 🚀 Diferenciais de Engenharia
- **System.Threading.Channels**: Implementação de fila Bounded (com limite) para controle de Backpressure.
- **Retry Pattern**: Sistema automático de re-tentativa para eventos com falha transiente.
- **Graceful Shutdown**: Encerramento seguro de processos via CancellationToken, garantindo Zero Data Loss.
- **Stress Tested**: Performance validada com carga de 10.000 eventos simultâneos.

### 💻 Stack do Desenvolvedor
- **Autor**: Lucas Duran (Full-Stack & Estrategista Digital).
- **Especialidade**: Sistemas de Alta Performance e Arquitetura de Software.
🛠️ O "Script do Arraso" (Para você não travar na hora)
Se o coordenador pedir para ver funcionando, abra o terminal e use estes comandos:

Para o TCC (Dois Terminais):

Terminal 1: cd Financial-Engine-JV && javac *.java && java MotorFinanceiro

Terminal 2: cd Core-Gateway-CS && dotnet run

Para o NexusEvent (Um Terminal):

cd NexusEventCore && dotnet run -c Release
