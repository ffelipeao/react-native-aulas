# 📱 React Native Aulas

Repositório central de **aulas** e **projetos** de React Native com Expo, organizado com **Git Submodules**. Ideal para material didático e aprendizado de desenvolvimento mobile.

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Submódulos](#submódulos)
- [Como Clonar](#como-clonar)
- [Trabalhando com Submódulos](#trabalhando-com-submódulos)
- [Executando um Projeto](#executando-um-projeto)

---

## 🎯 Sobre o Projeto

Este repositório reúne materiais educacionais de **React Native** e **Expo**, incluindo:

- **Aulas** – Módulos progressivos para aprendizado
- **Projetos** – Aplicativos completos (loja, produtos com Firebase)
- **Templates** – Bases reutilizáveis (Firebase, SQLite, navegação, login)

Cada submódulo é um projeto React Native independente que pode ser executado separadamente.

---

## 📁 Estrutura do Repositório

```
react-native-aulas/
├── aulas/                    # Módulos de aula
│   ├── 00-introducao-curso   # Introdução ao curso
│   ├── 01-introducao         # Primeiro app React Native
│   ├── 02-componentes-exercicio
│   ├── 03-formularios
│   └── 07-graficos
├── projetos/                 # Projetos completos
│   ├── loja-sqlite           # Loja com SQLite
│   └── produtos-firebase     # Produtos com Firebase
├── templates/                # Templates base
│   ├── expo-firebase-base
│   ├── expo-login-firebase
│   ├── expo-login-firebase-simples
│   ├── expo-navigation-base
│   ├── expo-navigation-sqlite
│   └── expo-sqlite-base
└── .gitmodules               # Configuração dos submódulos
```

---

## 📦 Submódulos

| Submódulo | Descrição | Repositório |
|-----------|-----------|-------------|
| **aulas/** |
| `00-introducao-curso` | Introdução ao curso de React Native | [appAula1](https://github.com/ffelipeao/appAula1) |
| `01-introducao` | Primeiro app com componentes básicos | [appAula1](https://github.com/ffelipeao/appAula1) |
| `02-componentes-exercicio` | Exercícios de componentes | [appExercicio1](https://github.com/ffelipeao/appExercicio1) |
| `03-formularios` | Formulários em React Native | [form](https://github.com/ffelipeao/form) |
| `07-graficos` | Exemplos com gráficos e cálculos | [appGrafico](https://github.com/ffelipeao/appGrafico) |
| **projetos/** |
| `loja-sqlite` | Loja com banco SQLite local | [appLojaSQlite](https://github.com/ffelipeao/appLojaSQlite) |
| `produtos-firebase` | CRUD de produtos com Firebase | [appProdFirebase](https://github.com/ffelipeao/appProdFirebase) |
| **templates/** |
| `expo-firebase-base` | Base com Firebase e autenticação | [appFirebase](https://github.com/ffelipeao/appFirebase) |
| `expo-login-firebase` | Template de login com Firebase | [appLoginFirebase](https://github.com/ffelipeao/appLoginFirebase) |
| `expo-login-firebase-simples` | Login Firebase simplificado | [react-native-login](https://github.com/ffelipeao/react-native-login) |
| `expo-sqlite-base` | Base com SQLite | [appSQLite](https://github.com/ffelipeao/appSQLite) |
| `expo-navigation-base` | Base com navegação (drawer/stack) | [appMenuSimples](https://github.com/ffelipeao/appMenuSimples) |
| `expo-navigation-sqlite` | Navegação + SQLite | [appMenuSqlite](https://github.com/ffelipeao/appMenuSqlite) |

---

## 🚀 Como Clonar

### Clonar com todos os submódulos (recomendado)

```bash
git clone --recurse-submodules <URL_DO_REPOSITORIO>
cd react-native-aulas
```

### Clonar e depois inicializar submódulos

```bash
git clone <URL_DO_REPOSITORIO>
cd react-native-aulas
git submodule update --init --recursive
```

### Se os submódulos ficarem vazios

```bash
git submodule update --init --recursive
```

---

## 🔧 Trabalhando com Submódulos

### Listar submódulos

```bash
git submodule status
```

### Atualizar todos os submódulos

```bash
git submodule update --remote --merge
```

### Entrar em um submódulo e fazer alterações

```bash
cd aulas/01-introducao
# Faça suas alterações...
git add .
git commit -m "Sua mensagem"
git push origin main
```

Depois, volte ao repositório principal e atualize a referência:

```bash
cd ../..
git add aulas/01-introducao
git commit -m "Atualiza submódulo 01-introducao"
git push
```

### Adicionar um novo submódulo

```bash
git submodule add <URL_DO_REPOSITORIO> <caminho/destino>
```

### Remover um submódulo

```bash
# 1. Desregistrar o submódulo
git submodule deinit -f <caminho/do/submodulo>

# 2. Remover do .git/modules
git rm -f <caminho/do/submodulo>
```

---

## 📱 Executando um Projeto

Cada submódulo é um projeto React Native independente. Para executar:

```bash
# Navegue até o projeto desejado
cd aulas/01-introducao
# ou
cd projetos/loja-sqlite
# ou
cd templates/expo-firebase-base

# Instale as dependências
npm install

# Inicie o projeto
npx expo start
```

Cada submódulo possui seu próprio **README.md** com instruções específicas de execução e configuração.

---

## 📚 Pré-requisitos Globais

- **Node.js** (versão 16 ou superior, recomendado v18+)
- **npm** ou **yarn**
- **Expo Go** (app no celular para testes)
- **Git** (com suporte a submodules)

---

## 📄 Licença

Projeto educacional desenvolvido para fins de aprendizado em React Native.
