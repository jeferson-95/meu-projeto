# GUIA DE COMANDOS GIT
# ================================
# CONFIGURAÇÃO INICIAL DO GIT
# ================================

git config --global user.name "Seu Nome"        # Define seu nome
git config --global user.email "seu@email.com"  # Define seu email
git config --list                               # Verifica configurações

# ================================
# CRIAR REPOSITÓRIO LOCAL
# ================================

cd nome-do-projeto      # Entra na pasta do projeto
git init                # Inicializa o repositório Git

# ================================
# CICLO BÁSICO DO GIT
# ================================

git status              # Mostra estado atual dos arquivos
git add .               # Adiciona TODOS os arquivos para commit
git add arquivo.py      # Adiciona arquivo específico
git commit -m "mensagem do commit"   # Salva alterações no histórico

# ================================
# CONECTAR AO GITHUB
# ================================

git remote add origin https://github.com/seu-usuario/nome-repo.git  # Conecta ao GitHub
git remote -v                                                       # Verifica conexão

# ================================
# PRIMEIRO ENVIO PARA O GITHUB
# ================================

git branch -M main     # Define branch principal como "main"
git push -u origin main  # Envia projeto pela primeira vez

# ================================
# ATUALIZAÇÕES DO DIA A DIA
# ================================

git add .              # Adiciona mudanças
git commit -m "descrição clara da mudança"  # Salva mudanças
git push               # Envia para o GitHub

# ================================
# CLONAR REPOSITÓRIO
# ================================

git clone https://github.com/seu-usuario/repositorio.git  # Baixa projeto

# ================================
# ATUALIZAR PROJETO LOCAL
# ================================

git pull               # Atualiza com mudanças do GitHub

# ================================
# TRABALHANDO COM BRANCHES
# ================================

git branch nova-feature        # Cria nova branch
git checkout nova-feature      # Troca para a branch
git checkout -b nova-feature   # Cria e já troca para a branch
git push -u origin nova-feature  # Envia branch para o GitHub

# ================================
# COMANDOS ÚTEIS
# ================================

git checkout -- arquivo.py   # Desfaz alterações no arquivo
git reset arquivo.py         # Remove arquivo do stage
git log                      # Mostra histórico completo
git log --oneline            # Histórico resumido

# ================================
# BOAS PRÁTICAS DE COMMIT
# ================================

# Exemplos de mensagens boas:
# "feat: adiciona sistema de login"
# "fix: corrige erro no cálculo"
# "refactor: melhora organização do código"
