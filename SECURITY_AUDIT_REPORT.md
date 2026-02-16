# RELATÓRIO DE AUDITORIA DE SEGURANÇA: Enter the Wired / ACCELA / SLSsteam

**Data:** 16 de Fevereiro de 2026
**Agente:** Sentinel (Security Operations & Malware Analysis)
**Alvo:** Repositório "Enter the Wired" (Instalador ACCELA/SLSsteam)

---

## 🛡️ Veredito de Segurança: **PERIGOSO**

O software analisado exibe comportamento típico de **malware** (especificamente *User-Mode Rootkit* e *DLL Hijacking*). Embora o objetivo declarado seja "desbloquear jogos", as técnicas utilizadas para alcançar esse objetivo comprometem severamente a integridade e a segurança do sistema operacional e da conta Steam do usuário.

## ⚠️ Nível de Risco: **10/10** (CRÍTICO)

A execução deste instalador concede controle total e persistente sobre o processo da Steam e, potencialmente, sobre o ambiente do usuário, permitindo a execução de código arbitrário remoto sem verificação.

---

## 🔍 Pontos Críticos Encontrados

### 1. **Substituição Silenciosa de Executáveis Críticos (DLL Hijacking / Rootkit Behavior)**
- **Ação:** O instalador detecta a instalação da Steam e **deleta** o script de inicialização original (`steam.sh`).
- **Substituição:** Ele baixa e instala um script substituto (`headcrab_native.sh` ou `headcrab_flatpak.sh`) que intercepta a execução da Steam.
- **Impacto:** O usuário acredita estar rodando a Steam oficial, mas está rodando um script modificado que carrega bibliotecas de terceiros antes do executável legítimo.

### 2. **Injeção via `LD_AUDIT` (Técnica de Evasão)**
- **Mecanismo:** O script substituto define a variável de ambiente `LD_AUDIT` para carregar `~/.local/share/SLSsteam/library-inject.so` e `SLSsteam.so`.
- **Análise Técnica:** O uso de `LD_AUDIT` é uma funcionalidade legítima do linker dinâmico do Linux para auditoria, mas aqui é abusada para injetar código em *todos* os processos filhos da Steam, ignorando proteções que normalmente impediriam `LD_PRELOAD`.
- **Risco:** Isso permite que o `SLSsteam.so` intercepte chamadas de função, manipule memória e altere o comportamento da Steam em tempo de execução.

### 3. **Execução Remota de Código Não Verificado (RCE)**
- **Instalação:** O instalador baixa e executa scripts diretamente da internet (`curl ... | bash`) sem verificação de assinatura GPG ou hash.
- **Atualização:** Foi criado um arquivo `.desktop` (`Headcrab Updater`) que executa `curl ... | bash` toda vez que é acionado.
- **Risco:** Se o repositório do GitHub for comprometido ou se o DNS for spoofado, o atacante pode executar qualquer comando na máquina da vítima com as permissões do usuário.

### 4. **Persistência Agressiva**
- O script modificado `steam.sh` garante que a injeção ocorra em **toda inicialização** da Steam.
- Não há mecanismo fácil de remoção ou restauração do arquivo original sem conhecimento técnico avançado (backup é feito como `steam.sh.bak`, mas o usuário comum não sabe disso).

---

## 🧪 Análise do LD_AUDIT

A injeção via `LD_AUDIT` é particularmente perigosa e sofisticada. Diferente do `LD_PRELOAD`, que pode ser bloqueado por binários SUID/SGID ou limpo por scripts de inicialização, o `LD_AUDIT` é carregado pelo linker muito cedo no processo de inicialização do programa.

No contexto deste software:
1.  **library-inject.so:** Atua como a interface de auditoria, recebendo notificações do linker sobre o carregamento de objetos compartilhados.
2.  **SLSsteam.so:** É a carga útil (payload) que contém a lógica de "desbloqueio" (e potencialmente outras funcionalidades não documentadas ou futuras).

Esta técnica é frequentemente usada por **rootkits** para esconder processos, arquivos ou conexões de rede, pois opera em um nível muito baixo da execução do binário.

---

## 🚫 Recomendação Final

**NÃO UTILIZE ESTE SOFTWARE NA SUA MÁQUINA PRINCIPAL.**

A promessa de "jogos grátis" ou "DLCs desbloqueadas" vem ao custo de entregar o controle total do seu cliente Steam (e dados associados, como tokens de sessão e credenciais salvas) para um desenvolvedor desconhecido que utiliza técnicas de malware para operar.

**Ação Recomendada:**
1.  Remova imediatamente as pastas `~/.local/share/ACCELA` e `~/.local/share/SLSsteam`.
2.  Restaure o `steam.sh` original (se possível, reinstale o pacote `steam-launcher` ou verifique a integridade dos arquivos via gerenciador de pacotes da sua distro).
3.  Remova o arquivo `~/.local/share/applications/headcrab.desktop`.
4.  Altere sua senha da Steam e revogue chaves de API, pois o token de sessão pode ter sido comprometido.

---
*Fim do Relatório*
