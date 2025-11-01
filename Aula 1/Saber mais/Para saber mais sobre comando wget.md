**Ref:** [[Saber Mais|Para saber mais sobre comando wget]]
### 📥 **O que é o `wget`?**

É uma ferramenta de linha de comando usada para **baixar arquivos da internet** em sistemas Linux/Unix. Pode ser usada para baixar arquivos simples, sites inteiros ou automatizar downloads em scripts.

---
### 🔧 **Sintaxe básica:**

`wget [opções] [URL]`

---

### ⚙️ **Opções mais comuns:**

- `-O arquivo.txt` → Salva com nome personalizado.  
    Ex: `wget -O texto.txt https://site.com/arquivo.txt`
- `-P /caminho/` → Salva em um diretório específico.  
    Ex: `wget -P ~/Downloads https://site.com/arquivo.txt`
- `-r` → Baixa o site de forma **recursiva** (páginas, imagens, etc).  
    Ex: `wget -r https://site.com`
- `-nc` → Evita sobrescrever arquivos já existentes.
- `-q` → Executa em modo silencioso (sem exibir mensagens).
- `-b` → Executa em **segundo plano**, útil para downloads longos.

---

### 💡 **Usos práticos:**

- Automatizar downloads em scripts.
    
- Baixar arquivos de servidores remotos.
    
- Salvar páginas da web ou sites inteiros.