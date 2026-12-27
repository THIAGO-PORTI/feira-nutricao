# 🥗 Feira, site e sistema para nutricionista

Um projeto com duas partes separadas: o **site**, que atrai o paciente (é o que o público vê), e o **sistema**, onde o profissional trabalha.

| Parte | Para quem | Onde está | Abrir |
|---|---|---|---|
| 🌐 Site | Quem procura atendimento | `index.html` | https://thiago-porti.github.io/feira-nutricao/ |
| 🗂️ Sistema | O profissional | `sistema/index.html` | https://thiago-porti.github.io/feira-nutricao/sistema/ |

**Como as duas se ligam:** o pedido enviado pelo site aparece na tela Pedidos do sistema.

---

## 🌐 Site do paciente

![Site](preview.jpg)

- Prato interativo para café, almoço e jantar
- Lista de feira pronta para copiar ou mandar no WhatsApp
- Frutas da época, receitas e dúvidas comuns
- Formulário para pedir consulta

---

## 🗂️ Sistema da nutricionista

![Sistema](sistema/preview.jpg)

- Agenda com aviso de horário ocupado
- Ficha com alergias, histórico, peso e cintura
- Plano alimentar com modelos, trocas e envio pelo WhatsApp
- Relatório de cada paciente e relatório do mês, para imprimir
- Financeiro com valores recebidos e em aberto

---

## 🛠️ Tecnologias Utilizadas

HTML, CSS e JavaScript puro, sem etapa de build.

---

## ⚙️ Como Executar

Na pasta do projeto, rode `python -m http.server 8000` e abra http://localhost:8000.

---

## 📝 Observações

É uma demonstração com pessoas fictícias. Os dados ficam só no navegador de quem usa, então os pedidos só chegam ao sistema aberto no mesmo navegador. Para uso real, é preciso acrescentar login e banco de dados.

---

## 📌 Autor

**Thiago Silva** · [GitHub](https://github.com/THIAGO-PORTI) · [LinkedIn](https://www.linkedin.com/in/thiago-silva49/) · [Portfólio](https://thiago-porti.github.io/)
