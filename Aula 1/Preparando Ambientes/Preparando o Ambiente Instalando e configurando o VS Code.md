### 🖥️ **1. Instalar o Visual Studio Code**

- Baixe em: [https://code.visualstudio.com](https://code.visualstudio.com)
- Durante a instalação, **marque a opção "Adicionar ao PATH"**.
- Finalize o processo clicando em **“Próximo” até o fim**.
---

### ⚙️ **2. Configurar VS Code com WSL**

1. Abra o **Terminal WSL** e acesse a pasta do projeto:
     `cd pipeline_dados code .`
 2. O VS Code será aberto. Vá em **“Extensions”** (ícone de blocos na lateral).
  
3. Pesquise por **“WSL”** e instale a extensão com símbolo do pinguim azul.
    
4. Após instalar, feche e reabra o VS Code com o mesmo comando:

    `cd pipeline_dados`
    `code .`
    
5. Confirme se está conectado ao WSL: canto inferior esquerdo deve mostrar **“WSL: Ubuntu-22.04”**.
---

### 🐍 **3. Instalar extensões para Python**

No VS Code, acesse “Extensions” e instale:

- **Python** (para programar e depurar em Python)
-  **Jupyter** (para usar notebooks interativos)