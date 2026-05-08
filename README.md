# 💰 Meus Empréstimos

Aplicativo web (PWA) para gerenciar empréstimos pessoais de forma simples e organizada. Controle quem te deve, quanto já foi pago e o que falta receber — tudo pelo celular, como se fosse um app nativo.

## ✨ Funcionalidades

- **Dois tipos de empréstimo:** Parcelado (com parcelas fixas) ou Em Aberto (valor livre)
- **Dashboard completo:** Total emprestado, a receber, já recebido e atrasados
- **Filtros rápidos:** Todos, Em dia, Atrasados, Quitados
- **Registro de pagamentos:** Histórico detalhado com data e observações
- **Edição de empréstimos:** Corrija dados sem perder o histórico
- **Exportação Excel (.xlsx):** Relatórios profissionais com formatação completa
- **Backup e restauração:** Exporte/importe seus dados como arquivo JSON
- **Tema claro e escuro:** Alterna com um toque
- **PWA instalável:** Adicione à tela inicial e use como app nativo
- **100% offline:** Funciona sem internet após a primeira visita

## 📱 Como usar

### Opção 1 — Online (recomendado)
Acesse via GitHub Pages e instale no celular:
1. Abra o link no navegador do celular
2. **Android:** Menu ⋮ → "Instalar aplicativo"
3. **iPhone:** Compartilhar → "Adicionar à Tela de Início"

### Opção 2 — Local
1. Baixe ou clone este repositório
2. Abra o arquivo `emprestimos v5.html` no navegador

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro (sem frameworks)
- [ExcelJS](https://github.com/exceljs/exceljs) para exportação Excel
- LocalStorage para persistência de dados
- Service Worker para cache offline
- Web App Manifest para instalação PWA

## 📂 Estrutura

```
├── emprestimos v5.html   # Aplicação principal (tudo em um arquivo)
├── manifest.json          # Configuração PWA
├── sw.js                  # Service Worker (cache offline)
├── icon-512.png           # Ícone do aplicativo
├── README.md
├── LICENSE
└── .gitignore
```

## 📄 Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).
