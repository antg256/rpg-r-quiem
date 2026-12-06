# 🎲 RPG Nexus — Plataforma Virtual de RPG

Plataforma digital para gerenciamento de sessões de RPG de mesa virtual com identidade visual escura (inspirada na organização e estética do CRIS), sincronização em tempo real e sistema modular preparado para receber manuais de regras próprios.

---

## 🚀 Como Acessar e Usar

A aplicação já está **rodando localmente** na sua máquina:

- **Frontend (Interface Web)**: [http://localhost:3000](http://localhost:3000)
- **Backend API & WebSockets**: [http://localhost:3001](http://localhost:3001)

### Contas de Demonstração já criadas para teste:

| Perfil | E-mail | Senha | Papel |
|--------|--------|-------|-------|
| **Mestre Kaio** | `mestre@rpg.com` | `senha123456` | Mestre (Cria e comanda salas) |
| **Agente Arthur** | `arthur@rpg.com` | `senha123456` | Jogador (Entra com convite) |

*(Ou você pode clicar em **Cadastre-se** na tela inicial e criar novas contas!)*

---

## 🎯 Funcionalidades Implementadas e Testadas

### 1. Sistema de Salas e Convites
- Criação de salas personalizadas com nome, descrição e capa.
- O criador é automaticamente definido como **Mestre**.
- Geração de código de convite exclusivo de 8 caracteres (ex: `rNy27ZR5`).
- Entrada de jogadores pelo código de convite.
- Suporte para até 10 jogadores simultâneos por sessão.
- Persistência contínua no banco de dados SQLite.

### 2. Interface Principal da Sessão (Estilo CRIS)
- **Painel Central de Participantes**:
  - Cartões individuais para cada jogador.
  - Avatar com status de conexão em tempo real (Online/Offline).
  - Nome do jogador e personagem vinculado.
  - **Barra de vida dinâmica** com valores atuais e máximos (ex: `35 / 50 HP`).
  - **Alarme visual de estado crítico** (vida abaixo de 25% com pulsing glow vermelho).
  - Clique no cartão para abrir a janela modal de detalhes e histórico.

### 3. Painel do Mestre (Master HUD)
- Barra superior exclusiva visível apenas para o Mestre da sala.
- **Gerenciador de Vida (HealthManager)**:
  - Botões rápidos de ajuste: `-10`, `-5`, `-2`, `-1`, `+1`, `+2`, `+5`, `+10`.
  - Campo numérico para definir HP exato.
  - Campo para alterar a Vida Máxima do personagem.
  - Campo para registrar o motivo do dano ou cura.
  - Sincronização instantânea via Socket.IO para todos os jogadores na sala.
- **Anotações Rápidas** e encerramento de sessão.

### 4. Navegação por Abas
- **Visão Geral**: Resumo da sessão, métricas, código de convite e status geral dos personagens.
- **Jogadores**: Grid detalhado dos participantes conectados.
- **Anotações**: Criação de anotações privadas (apenas para o Mestre) ou compartilhadas com o grupo.
- **Arquivos**: Upload e compartilhamento de imagens, mapas, retratos e pistas.
- **Chat em Tempo Real**: Mensagens instantâneas sincronizadas via WebSocket com identificação dos participantes.
- **Ferramentas**: Espaço modular aguardando o envio do PDF do seu sistema próprio (sem regras genéricas presumidas).

---

## 🛠️ Comandos de Desenvolvimento

Caso queira reiniciar os servidores manualmente no futuro:

```powershell
# Ir para o diretório do projeto:
cd C:\Users\Home\.gemini\antigravity\scratch\rpg-nexus

# Iniciar servidor backend (Porta 3001):
npx tsx server/index.ts

# Iniciar frontend Next.js (Porta 3000):
npx next start --port 3000
```
