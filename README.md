# P3 Energy — Relatórios de Análise de Carga

Central de análises de carga para projetos de carregadores EV em postos de combustível.

🌐 **Acesso online:** [https://p3solarenergy.github.io/p3-energy-relatorios/](https://p3solarenergy.github.io/p3-energy-relatorios/)

> 💡 Substitua `p3solarenergy` pelo seu usuário GitHub real após criar o repo.

---

## 📂 Estrutura

```
p3-energy-relatorios/
├── index.html                                    ← Dashboard (página inicial)
├── dashboard.html                                ← Cópia do dashboard
├── Relatorio_Analise_Carga_<Cliente>.html        ← Relatório completo (uso interno)
├── Relatorio_Eletrico_<Cliente>.html             ← Análise da rede interna (dono do imóvel)
├── Relatorio_Carregador_<Cliente>.html           ← Projeto do carregador EV (cliente do EV)
└── README.md
```

Cada cliente tem **3 versões** do relatório:

| Versão       | Audiência              | Foco                                          |
|--------------|------------------------|-----------------------------------------------|
| 📋 Completo  | Engenheiros P3 Energy  | Tudo: análise elétrica + dimensionamento + DLM |
| ⚡ Elétrico   | Dono do imóvel         | Diagnóstico da rede + correções necessárias    |
| 🔌 Carregador | Cliente final do EV    | Projeto do carregador + operação Smart        |

---

## 🚀 Como adicionar um novo relatório

1. Mande o PDF do analisador para o Claude com:
   - Nome do cliente e cidade
   - Padrão atual e proposto
   - Potência do carregador EV (60–80 kW)
2. O Claude gera os 3 arquivos HTML do cliente
3. Coloque os 3 arquivos nesta pasta
4. Edite `dashboard.html` (e `index.html`) — adicione uma nova entrada no array `RELATORIOS`:

```javascript
{
  id: 'cliente-novo',
  title: 'Posto Cliente Novo',
  cliente: 'Razão Social',
  cidade: 'Cidade - UF',
  data: '02/05/2026',
  arquivo: 'Relatorio_Analise_Carga_Cliente_Novo.html',
  arquivo_eletrico: 'Relatorio_Eletrico_Cliente_Novo.html',
  arquivo_carregador: 'Relatorio_Carregador_Cliente_Novo.html',
  status: 'warn',           // ok | warn | danger
  statusLabel: 'Atenção',
  pico_kw: 28.06,
  pico_kva: 28.78,
  fp: 0.79,
  demanda_kw: 22.99,
  consumo_kwh: 438.78,
  consumo_dias: 5,
  padrao_atual: 150,
  padrao_proposto: 200,
  ev_kw: 60,
  flags: ['FP baixo', 'Desequilíbrio']
}
```

5. Commit e push — o GitHub Pages atualiza em ~1 minuto.

---

## 🛠️ Stack técnica

- HTML + CSS puro + Vanilla JavaScript
- [Chart.js 4.4.0](https://www.chartjs.org/) (via CDN)
- LocalStorage para persistir tema (claro/escuro) e preferências por relatório
- Sem build, sem dependências, sem backend

---

## 🎨 Recursos

- ☀️🌙 Tema claro/escuro (botão flutuante canto inferior direito)
- 💾 Configurações salvas no navegador (EV kW, padrão A, DLM on/off)
- 📊 Gráficos interativos (Chart.js)
- 📱 Responsivo (mobile, tablet, desktop)
- 🖨️ Pronto para impressão (Ctrl+P gera PDF limpo)
- 🎛️ Painel interativo de Smart Charger (DLM)

---

## 🔒 Privacidade

⚠️ **Atenção:** GitHub Pages com repo público é **acessível por qualquer pessoa que tenha o link**.

Os relatórios contêm:
- Nome e CNPJ do cliente
- Demanda elétrica
- Configuração da rede

**Opções de proteção:**

| Solução                       | Custo            | Privacidade          |
|-------------------------------|------------------|----------------------|
| GitHub Pages público          | Grátis           | URL "obscuro"        |
| GitHub Pro + Pages privado    | US$ 4/mês        | Só usuários autorizados |
| Cloudflare Pages + Access     | Grátis até 50 usuários | Login real      |
| Netlify + senha               | US$ 19/mês       | Senha simples        |

Para começar, GitHub Pages público é OK — ninguém vai descobrir o link sem você compartilhar.

---

## 📖 Histórico

- 2026-05-02 — Versão 1.0: Dashboard + 6 relatórios (Malassise R.K. + Araguaia)
- ...
