# 🚀 Instalação do Flutter no Ubuntu (sem sudo / sem administrador)

## 🐧 1. Baixar Flutter localmente

```bash
cd ~
git clone https://github.com/flutter/flutter.git -b stable
```

---

## ⚙️ 2. Configurar PATH (somente usuário)

```bash
nano ~/.bashrc
```

Adicione:

```bash
export PATH="$PATH:$HOME/flutter/bin"
```

Aplicar:

```bash
source ~/.bashrc
```

---

## 🔍 3. Verificar instalação

```bash
flutter doctor
```

---

## ⚠️ 4. Dependências

Se aparecer erro de dependências, será necessário:

* Pedir ao administrador para instalar:

```bash
sudo apt install curl git unzip xz-utils zip libglu1-mesa
```

OU

* Verificar se já estão instaladas

---

## 📱 5. Rodar sem Android Studio

Alternativas:

* Usar celular físico (USB debugging)
* Rodar Flutter Web:

```bash
flutter config --enable-web
flutter run -d chrome
```

---

# 💻 VS Code sem administrador

## 📥 1. Baixar versão portátil

Baixe o VS Code (.tar.gz) e extraia:

```bash
cd ~
mkdir vscode
# extraia aqui
```

Execute:

```bash
./code
```

---

## 🔌 2. Instalar extensões

Instale:

* Flutter
* Dart

---

## 📁 3. Criar projeto

```bash
flutter create meu_app
cd meu_app
./code .
```

---

## ▶️ 4. Rodar aplicação

```bash
flutter run
```

---

## ⚠️ Limitações

Sem permissões de administrador:

* Pode não conseguir usar emulador Android
* Pode faltar drivers USB
* Algumas dependências podem não funcionar

---

## ✅ Alternativa recomendada

Use:

* Celular físico
* Flutter Web

---

## 🚀 Pronto!

Agora você consegue desenvolver com Flutter mesmo sem acesso root 💡
