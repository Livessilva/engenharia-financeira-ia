# 🚀 Guia de Início Rápido

Este guia vai te ajudar a configurar o repositório GitHub em 5 minutos!

---

## ✅ Pré-requisitos

- Conta no GitHub (você já tem ✓)
- Git instalado no seu computador
- Terminal/CMD

### Verificar se Git está instalado:

```bash
git --version
```

Se não estiver instalado: [baixe aqui](https://git-scm.com/downloads)

---

## 📋 Passo a Passo

### 1️⃣ Criar Repositório no GitHub

1. Acesse [github.com](https://github.com)
2. Clique em **"New repository"** (botão verde)
3. Preencha:
   - **Repository name:** `engenharia-financeira-ia`
   - **Description:** Blog e canal YouTube sobre IA aplicada a finanças
   - ✅ Marque **Public** (ou Private se preferir)
   - ❌ NÃO marque "Add README" (já temos um)
   - ❌ NÃO adicione .gitignore (já temos um)
   - ✅ Escolha licença: **MIT License** (ou use a nossa)
4. Clique em **"Create repository"**

### 2️⃣ No Seu Computador

Abra o terminal e navegue até onde você salvou a estrutura:

```bash
# Se você ainda não tem a estrutura, crie assim:
cd ~/Documents  # ou qualquer pasta que preferir
mkdir engenharia-financeira-ia
cd engenharia-financeira-ia
```

### 3️⃣ Copiar os Arquivos

Copie todos os arquivos que eu criei para esta pasta:
- README.md
- LICENSE
- .gitignore
- blog/ (pasta completa)
- youtube/ (pasta completa)
- codigo/
- recursos/

### 4️⃣ Adicionar Seus Posts

```bash
# Copie os posts que criamos
cp /caminho/post_analise_fundamentalista_ia.md blog/posts/
cp /caminho/post_dashboard_tempo_real.md blog/posts/
```

### 5️⃣ Inicializar Git

```bash
# Dentro da pasta engenharia-financeira-ia/
git init
git add .
git commit -m "🎉 Primeiro commit: Estrutura inicial do projeto"
```

### 6️⃣ Conectar ao GitHub

Substitua `SEU-USUARIO` pelo seu username do GitHub:

```bash
git remote add origin https://github.com/SEU-USUARIO/engenharia-financeira-ia.git
git branch -M main
git push -u origin main
```

Se pedir usuário e senha:
- **Username:** seu username do GitHub
- **Password:** use um [Personal Access Token](https://github.com/settings/tokens)
  - Settings → Developer settings → Personal access tokens → Generate new token

---

## 🎉 Pronto!

Seu repositório está no ar! Acesse:
```
https://github.com/SEU-USUARIO/engenharia-financeira-ia
```

---

## 📝 Fluxo de Trabalho Diário

### Adicionar Novo Post do Blog

```bash
cd engenharia-financeira-ia/blog/posts

# Crie seu novo post
nano novo-post.md  # ou use seu editor favorito

# Salve e commit
git add .
git commit -m "📝 Novo post: [Título do Post]"
git push
```

### Adicionar Novo Vídeo/Script

```bash
cd engenharia-financeira-ia/youtube/scripts

# Crie o roteiro
nano video-003-nome-do-video.md

# Commit
git add .
git commit -m "🎬 Novo vídeo: [Título do Vídeo]"
git push
```

### Atualizar Código

```bash
cd engenharia-financeira-ia/codigo

# Faça suas alterações...

git add .
git commit -m "🔧 Atualização: [descrição da mudança]"
git push
```

---

## 💡 Dicas Importantes

### Emojis nos Commits (opcional mas legal!)

- 🎉 `:tada:` - Primeiro commit ou grande feature
- 📝 `:memo:` - Novo post do blog
- 🎬 `:clapper:` - Novo vídeo
- 🐛 `:bug:` - Correção de bug
- ✨ `:sparkles:` - Nova feature
- 🔧 `:wrench:` - Configuração
- 📊 `:bar_chart:` - Adicionar análises
- 🚀 `:rocket:` - Deploy

### Ver Status

```bash
git status  # Ver arquivos modificados
git log     # Ver histórico de commits
```

### Desfazer Mudanças

```bash
git checkout -- arquivo.md  # Desfazer mudanças em um arquivo
git reset HEAD arquivo.md   # Remover do stage
```

---

## 🌐 Ativar GitHub Pages (Opcional)

Para hospedar seu blog gratuitamente:

1. Vá em **Settings** do repositório
2. **Pages** (menu lateral)
3. **Source:** selecione `main` branch
4. Clique em **Save**
5. Seu site ficará em: `https://SEU-USUARIO.github.io/engenharia-financeira-ia/`

---

## 🔒 Segurança

### ⚠️ NUNCA commite:

- ❌ API Keys
- ❌ Senhas
- ❌ Tokens de acesso
- ❌ Dados pessoais sensíveis

### ✅ Use variáveis de ambiente:

```python
import os
from dotenv import load_dotenv

load_dotenv()

API_KEY = os.getenv('ANTHROPIC_API_KEY')
```

Crie arquivo `.env` (já está no .gitignore):
```
ANTHROPIC_API_KEY=sua_chave_aqui
BINANCE_API_KEY=sua_chave_aqui
```

---

## 📞 Precisa de Ajuda?

- 📖 [Documentação Git](https://git-scm.com/doc)
- 📘 [Guias GitHub](https://guides.github.com/)
- 💬 [GitHub Community](https://github.community/)

---

## ✅ Checklist de Configuração

Marque conforme for completando:

- [ ] Conta GitHub criada
- [ ] Git instalado
- [ ] Repositório criado no GitHub
- [ ] Estrutura de pastas criada localmente
- [ ] Arquivos copiados
- [ ] Git inicializado
- [ ] Primeiro commit feito
- [ ] Repositório conectado ao GitHub
- [ ] Push realizado com sucesso
- [ ] Posts do blog adicionados
- [ ] README personalizado (substituir "SEU-USUARIO")
- [ ] .gitignore verificado
- [ ] LICENSE verificada

---

## 🎯 Próximos Passos

Depois de configurar tudo:

1. ✅ Personalize os READMEs com seus links reais
2. ✅ Adicione uma foto sua no README principal
3. ✅ Crie as primeiras Issues para organizar tarefas
4. ✅ Configure GitHub Actions para automações
5. ✅ Ative GitHub Pages se quiser hospedar o blog

---

<p align="center">
  <b>Dúvidas? Me chame! 🚀</b>
</p>
