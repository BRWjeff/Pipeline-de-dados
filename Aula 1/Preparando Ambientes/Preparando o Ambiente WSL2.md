
**O que é o WSL?**  
WSL (Windows Subsystem for Linux) permite rodar distribuições Linux no Windows, usar comandos e apps Linux no terminal e acessar arquivos do Windows pelo ambiente Linux.

### ✅ **Pré-requisitos**
- Estar usando **Windows 10 versão 2004 ou superior**, ou **Windows 11**.
---
### 🧰 **1. Instalar o Windows Terminal**
- Abra a **Microsoft Store**.
   - Pesquise por **“Windows Terminal”** e instale.
- Após a instalação, pesquise por **“Terminal”** no menu Iniciar para abrir.
---

### 🖥️ **2. Instalar o WSL 2 com Ubuntu 22.04**
1. **Abra o Windows Terminal como administrador**.
   2. Rode o comando:
      `wsl --list --online`  (para ver as distribuições disponíveis)
3. Instale o Ubuntu 22.04 com:
      `wsl --install -d Ubuntu-22.04`
4. **Reinicie o PC** se for solicitado.
   5. Ao abrir o terminal do Ubuntu, crie um nome de usuário e senha Linux.
---
### 🟢 **3. Usar o WSL**
- Abra o **Terminal normal (sem admin)**.
- Clique na setinha superior → selecione **Ubuntu-22.04** para usar o Linux.