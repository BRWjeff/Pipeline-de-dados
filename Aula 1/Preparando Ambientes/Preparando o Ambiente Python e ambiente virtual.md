
### ✅ **1. Atualizar pacotes do WSL**

`sudo apt-get update && sudo apt-get upgrade -y`

---
### 🐍 **2. Verificar/Instalar Python 3.10**

`python3 --version`

Se necessário:

`sudo apt update sudo apt install python3.10`

---
### 📦 **3. Instalar pip e venv**

`sudo apt install python3-pip -y sudo apt install python3-venv -y`

---
### 🗂️ **4. Criar e ativar ambiente virtual**

`mkdir pipeline_dados cd pipeline_dados python3 -m venv venv source venv/bin/activate`

---
### 📚 **5. Instalar bibliotecas do projeto**

`pip install requests==2.28.2 pip install pandas==2.0.0`