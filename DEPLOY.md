# 🚀 Como subir para o GitHub Pages

## Opção A — Via GitHub Desktop (mais fácil, sem terminal)

1. **Instale o GitHub Desktop:** https://desktop.github.com/
2. **Crie conta no GitHub** (se ainda não tiver): https://github.com/signup
3. No GitHub Desktop:
   - File → New Repository
   - Name: `p3-energy-relatorios`
   - Local Path: a pasta `RELATORIOS ANALISADOR` (a sua pasta)
   - ✅ Initialize this repository with a README → DESMARQUE (já temos)
   - Create Repository
4. Os arquivos aparecem na lista. Clique **Commit to main**:
   - Summary: "Versão inicial — dashboard + 6 relatórios"
   - Commit
5. Clique **Publish repository** (canto superior direito)
   - ✅ Keep this code private → DESMARQUE (precisa ser público pra Pages grátis funcionar)
   - Publish
6. **Ative o GitHub Pages:**
   - Vá no GitHub.com no seu repo
   - Settings → Pages
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` → Save
7. Aguarde 1 minuto e o link aparece em **Settings → Pages → Visit site**

URL final: `https://SEU-USUARIO.github.io/p3-energy-relatorios/`

---

## Opção B — Via Web (sem instalar nada)

1. Crie conta no GitHub
2. Crie novo repositório: **+** → New repository
   - Name: `p3-energy-relatorios`
   - ✅ Add a README file → DESMARQUE
   - Create
3. Na página do repo: **Add file → Upload files**
4. Arraste TODOS os arquivos da pasta `RELATORIOS ANALISADOR`
5. Commit changes
6. Settings → Pages → Source: `main` / Save

---

## ✏️ Para atualizar (adicionar novo relatório)

**Via GitHub Desktop:**
1. Coloque os arquivos novos na pasta local
2. GitHub Desktop detecta as mudanças
3. Commit + Push

**Via Web:**
1. Abra o repo no GitHub
2. Add file → Upload files → arraste os novos
3. Commit

O site atualiza em ~1 minuto.
