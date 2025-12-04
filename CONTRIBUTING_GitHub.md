# 🤝 Guia de Contribuição

Obrigado por considerar contribuir para o **PipelineETL**! 

Este documento oferece orientações e instruções para contribuir com melhorias, correções de bugs e novas funcionalidades.

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Como Contribuir](#como-contribuir)
- [Processo de Pull Request](#processo-de-pull-request)
- [Padrões de Código](#padrões-de-código)
- [Testes](#testes)
- [Documentação](#documentação)
- [Reportar Bugs](#reportar-bugs)
- [Sugerir Melhorias](#sugerir-melhorias)

---

## 📜 Código de Conduta

### Nossa Promessa

Estamos comprometidos em fornecer um ambiente acolhedor e inspirador para todos.

### Nossos Padrões

Exemplos de comportamento que contribuem para um ambiente positivo:

- ✅ Usar linguagem acolhedora e inclusiva
- ✅ Ser respeitoso com pontos de vista divergentes
- ✅ Aceitar críticas construtivas com graça
- ✅ Focar no que é melhor para a comunidade
- ✅ Mostrar empatia com outros membros

Comportamentos inaceitáveis:

- ❌ Assédio ou discriminação
- ❌ Insultos ou comentários ofensivos
- ❌ Spam ou self-promotion excessivo
- ❌ Violação de privacidade
- ❌ Qualquer conduta que prejudique a comunidade

### Execução

Qualquer violação pode resultar em remoção de comentários ou bloqueio.

---

## 🚀 Como Contribuir

### 1. Fork o Repositório

```bash
# Clique em "Fork" no GitHub
git clone https://github.com/seu-usuario/PipelineETL.git
cd PipelineETL
git remote add upstream https://github.com/bolima/PipelineETL.git
```

### 2. Crie uma Branch

```bash
# Atualize a main
git fetch upstream
git checkout main
git merge upstream/main

# Crie branch para sua feature
git checkout -b feature/sua-feature
# ou para bugfix
git checkout -b bugfix/seu-bugfix
```

### 3. Faça Suas Alterações

```bash
# Edite arquivos
# Commit com mensagens descritivas
git commit -m "feat: adiciona nova funcionalidade"
```

### 4. Push para o GitHub

```bash
git push origin feature/sua-feature
```

### 5. Crie um Pull Request

- Vá para https://github.com/bolima/PipelineETL/pulls
- Clique "New Pull Request"
- Selecione sua branch
- Preencha o template

---

## 📝 Processo de Pull Request

### Template de PR

```markdown
## Descrição
Descrição clara do que foi mudado e por quê.

## Tipo de Mudança
- [ ] 🐛 Bugfix
- [ ] ✨ Nova feature
- [ ] 📚 Documentação
- [ ] ♻️ Refatoração
- [ ] ⚡ Performance

## Checklist
- [ ] Testei localmente
- [ ] Criei/atualizei testes
- [ ] Atualizei documentação
- [ ] Meu código segue o estilo do projeto
- [ ] Não há conflitos com a branch main

## Issues Relacionadas
Fecha #123

## Capturas de Tela (se aplicável)
[Adicione screenshots]
```

### Critérios de Aceitação

- ✅ Código segue padrões do projeto
- ✅ Testes passam 100%
- ✅ Documentação atualizada
- ✅ Sem warnings ou erros
- ✅ Mínimo 1 review aprovado

---

## 🎨 Padrões de Código

### Python Style (PEP 8)

```python
# ✅ BOM
def extract_users_from_csv(csv_path: str) -> List[int]:
    """Extrai IDs de usuários do CSV."""
    try:
        df = pd.read_csv(csv_path)
        return df['UserID'].tolist()
    except FileNotFoundError:
        logger.error(f"Arquivo não encontrado: {csv_path}")
        return []

# ❌ RUIM
def extract(path):
    df=pd.read_csv(path)
    return df['UserID'].tolist()
```

### Commits

```bash
# ✅ BOM
git commit -m "feat: adiciona validação de email"
git commit -m "fix: corrige bug na autenticação"
git commit -m "docs: atualiza guia de instalação"

# ❌ RUIM
git commit -m "atualizações"
git commit -m "fix bug"
git commit -m "wip"
```

### Type Hints

```python
# ✅ BOM
def process_users(users: List[Dict[str, Any]]) -> int:
    """Processa usuários e retorna quantidade."""
    return len(users)

# ❌ RUIM
def process_users(users):
    return len(users)
```

### Docstrings

```python
# ✅ BOM
def generate_ai_news(user: Dict) -> str:
    """
    Gera mensagem de marketing personalizada.
    
    Args:
        user: Dicionário com dados do usuário
        
    Returns:
        Mensagem gerada para o usuário
        
    Raises:
        ValueError: Se usuário inválido
        
    Example:
        >>> user = {'id': 1, 'name': 'João'}
        >>> msg = generate_ai_news(user)
        >>> len(msg) <= 100
        True
    """
```

### Imports

```python
# ✅ BOM (em ordem)
import os
import json
import logging
from typing import List, Dict, Optional

import pandas as pd
import requests
from dotenv import load_dotenv

import santander_etl

# ❌ RUIM
import requests
import pandas
from dotenv import load_dotenv
import logging
import os
```

---

## 🧪 Testes

### Estrutura de Testes

```
tests/
├── __init__.py
├── test_extract.py      # Testes Phase 1
├── test_transform.py    # Testes Phase 2
└── test_load.py         # Testes Phase 3
```

### Escrevendo Testes

```python
import pytest
from santander_etl import extract_all_users, validate_user

class TestExtract:
    """Testes para Phase 1: EXTRACT"""
    
    def test_extract_valid_user(self):
        """Testa extração de usuário válido"""
        user = extract_user(1)
        assert user is not None
        assert user['id'] == 1
        assert 'name' in user
    
    def test_extract_invalid_user(self):
        """Testa extração de usuário inválido"""
        user = extract_user(99999)
        assert user is None
    
    @pytest.mark.parametrize("user_id", [1, 2, 3])
    def test_extract_multiple(self, user_id):
        """Testa extração múltipla"""
        user = extract_user(user_id)
        assert validate_user(user)
```

### Rodando Testes

```bash
# Todos os testes
pytest -v

# Com cobertura
pytest --cov=. --cov-report=html

# Teste específico
pytest tests/test_extract.py::TestExtract::test_extract_valid_user -v

# Testes lentos
pytest -m slow -v
```

### Coverage Mínimo

- **Objetivo**: 80% de cobertura
- **Crítico**: Funções principais acima de 90%

---

## 📚 Documentação

### Atualizando README

```markdown
## Quando Atualizar

- [ ] Novo comando adicionado
- [ ] API mudou
- [ ] Installation process alterou
- [ ] Novo exemplo de código
- [ ] Seção melhorada

## Como Atualizar

1. Edite o arquivo correspondente em `docs/`
2. Atualize o índice no README
3. Verifique links
4. Teste exemplos de código
```

### Novas Páginas de Documentação

```bash
# Crie novo arquivo em docs/
touch docs/NOVA_PAGINA.md

# Atualize index no README.md
# Adicione link na seção apropriada
```

---

## 🐛 Reportar Bugs

### Como Reportar

1. **Verifique se o bug já foi reportado**
   - Procure em [Issues](https://github.com/bolima/PipelineETL/issues)

2. **Forneça detalhes específicos**
   - Sistema operacional
   - Versão do Python
   - Versão do projeto
   - Passos para reproduzir

3. **Código de Exemplo**

```bash
# Título
[Bug] Erro ao extrair usuários do CSV

# Descrição
Quando tento extrair usuários, recebo erro X.

# Passos para Reproduzir
1. Criar arquivo `test.csv` com conteúdo...
2. Executar `python santander_etl.py`
3. Ver erro

# Esperado
Deveria extrair 5 usuários

# Atual
Erro: FileNotFoundError

# Logs
[copie logs relevantes]

# Ambiente
- OS: Ubuntu 22.04
- Python: 3.11.0
- Versão: 1.0.0
```

---

## 💡 Sugerir Melhorias

### Como Sugerir

1. **Use o template de Feature Request**

```bash
# Título
[Feature] Adicionar suporte a banco de dados

# Descrição
Gostaria de adicionar persistência em PostgreSQL
para melhorar performance em larga escala.

# Problema
Atualmente todos os dados são processados em memória,
o que limita a quantidade de usuários.

# Solução Proposta
Integrar SQLAlchemy para suportar:
- PostgreSQL
- MySQL
- SQLite

# Alternativas Consideradas
- Redis (apenas cache)
- MongoDB (schema flexível)

# Contexto Adicional
Relacionado a issue #45
```

---

## 📊 Áreas de Interesse

Procuramos contribuições em:

### 🔴 Alta Prioridade
- [ ] Suporte a mais provedores de IA (Claude, Mistral)
- [ ] Dashboard web
- [ ] Banco de dados
- [ ] Agendamento automático

### 🟡 Média Prioridade
- [ ] Cache inteligente
- [ ] Processamento paralelo
- [ ] Novos testes
- [ ] Documentação melhorada

### 🟢 Baixa Prioridade
- [ ] Suporte a novos formatos (Parquet, Arrow)
- [ ] CLI melhorada
- [ ] Visualizações
- [ ] Plugins

---

## 🎓 Recursos para Contribuidores

- 📖 [Real Python - Contributing to Open Source](https://realpython.com/intro-to-open-source/)
- 🔍 [GitHub - How to Contribute](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)
- 💡 [Make a README - Contributing](https://www.makeareadme.com/#contributing)

---

## ❓ Dúvidas?

- **GitHub Discussions**: Faça perguntas em [Discussions](https://github.com/bolima/PipelineETL/discussions)
- **GitHub Issues**: Procure por [issues abertas](https://github.com/bolima/PipelineETL/issues)
- **Email**: Veja o profile no GitHub

---

## 🌟 Reconhecimento

Todos os contribuidores serão reconhecidos em:
- README.md
- Seção "Contributors"
- Notas de release

**Obrigado por contribuir! 🙏**

---

**Última atualização:** Dezembro 2024  
**Versão:** 1.0.0
