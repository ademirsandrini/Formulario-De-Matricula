# Formulário de Matrícula

**Interface de formulário web para matrícula em uma escola de educação infantil**, construída com HTML semântico e CSS modular. Layout em duas colunas, campos personalizados (texto, data, seleção, upload, rádios e checkbox) com estados de foco, erro e desabilitado.

**Demo:** [Visualizar projeto publicado](https://ademirsandrini.github.io/Formulario-De-Matricula/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Accessibility](https://img.shields.io/badge/Acessibilidade-Semântica-0ea5e9?style=flat-square)
![Status](https://img.shields.io/badge/Status-Interface%20estática%20concluída-22c55e?style=flat-square)

> **English version:** A school enrollment form UI built with semantic HTML and modular CSS — grouped fieldsets, custom-styled native inputs, radio cards, checkbox terms and email validation states.

---

## 📋 Sobre o projeto

Página de prática desenvolvida com acompanhamento da **Rocketseat (Discover/Explorer)**, com foco em:

- Estrutura de formulário com HTML semântico e acessível
- Organização do CSS em camadas (global, layout, forms e componentes de campo)
- Design tokens para cores, superfícies e estados
- Personalização visual de controles nativos (`input`, `select`, `radio`, `checkbox`, `file`)
- Estados de interface: foco com anel, erro, hover e campo desabilitado

## ✨ Funcionalidades da interface

- **Seções agrupadas** em `<fieldset>`/`<legend>`: dados da criança, endereço, responsável e opções de matrícula
- **Tipos de campo trabalhados:** texto, data, lista de seleção (`select`), área de texto, upload de arquivo, telefone e e-mail com `required` e mensagem de erro
- **Cartões de rádio** com ícones para turno de estudo e esportes
- **Checkbox personalizado** de aceite dos Termos e Condições
- **Botões primário e secundário** com estados `hover` e `focus-visible`
- **Painel lateral** de apresentação da escola
- Campos de endereço em estado desabilitado (preparados para futura automação de CEP)

## 🛠️ Tecnologias e técnicas aplicadas

| Camada | Aplicação |
| --- | --- |
| **HTML5** | `form`, `fieldset`, `legend`, `label` associado com `for`/`id`, tipos nativos (`email`, `tel`, `date`, `file`, `radio`, `checkbox`) |
| **CSS3** | Variáveis no `:root`, Grid e Flexbox, `appearance: none`, `:has()`, aninhamento de regras, pseudo-elementos e transições |
| **Organização** | CSS dividido em `global`, `layout`, `forms` e pasta `fields/` com um arquivo por tipo de controle |
| **Estados** | Foco com `box-shadow`, erro com cor semântica, hover nos cartões e campos `disabled` |

## ▶️ Como executar localmente

Não há dependências para instalar:

```bash
# 1. Clone o repositório
git clone https://github.com/ademirsandrini/Formulario-De-Matricula.git

# 2. Acesse a pasta
cd Formulario-De-Matricula

# 3. Abra o arquivo index.html no navegador
```

## 🚀 Publicação

O projeto pode ser publicado gratuitamente com o GitHub Pages:

1. Acesse **Settings > Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)`.
4. Aguarde a publicação e acesse a URL acima.

A hospedagem não envia os dados do formulário para um servidor; o projeto é atualmente uma interface estática.

## 📁 Estrutura de arquivos

```
Formulario-De-Matricula/
├── index.html               # Estrutura completa do formulário
├── styles/
│   ├── index.css            # Entrada de estilos
│   ├── global.css           # Reset, variáveis (tokens) e utilitários
│   ├── layout.css           # Grade geral e painéis (main + aside)
│   ├── forms.css            # Fieldsets, legendas e botões
│   └── fields/
│       ├── index.css       # Importa os estilos de cada controle
│       ├── input.css        # Inputs, textarea, select e validação de e-mail
│       ├── radio.css       # Cartões de rádio personalizados
│       ├── checkbox.css     # Checkbox de termos personalizado
│       ├── droparea.css     # Área de upload de arquivo
│       └── button.css       # Estilo compartilhado dos botões
└── assets/
    ├── logo.svg
    ├── Illustration.svg
    └── icons/               # Ícones de calendário, setas, rádios e checkbox
```

## 🎨 Como personalizar

- **Cores e superfícies:** edite as variáveis no `:root` de `styles/global.css`
- **Textos e campos:** altere o conteúdo diretamente em `index.html`
- **Ícones e ilustrações:** substitua os arquivos em `assets/icons/` e `assets/`

## 🧭 Status e próximos passos

- [x] Estrutura semântica do formulário
- [x] Estilização dos campos e estados de foco/erro
- [x] Layout em duas colunas (desktop)
- [ ] Responsividade para empilhar o layout em telas pequenas
- [ ] Preenchimento automático do endereço pelo CEP com JavaScript (ViaCEP)
- [ ] Máscara para o campo de telefone
- [ ] Exibir o nome do arquivo selecionado na área de upload
- [ ] Validação completa dos campos e envio dos dados

## 🤝 Contribuição

Sugestões e pull requests são bem-vindos: faça um fork, crie uma branch com a alteração e abra um PR descrevendo a mudança.

## 📄 Licença

Este projeto não possui atualmente um arquivo de licença definido. Antes de reutilizar ou redistribuir o código, consulte o autor.

## 👤 Autor

**Ademir Thiago Sandrini** — Desenvolvedor front-end em formação

- GitHub: [@ademirsandrini](https://github.com/ademirsandrini)
- LinkedIn: [in/ademir-thiago-sandrini](https://www.linkedin.com/in/ademir-thiago-sandrini-2984454a/)

---

🖥️ Projeto desenvolvido com acompanhamento da [Rocketseat](https://www.rocketseat.com.br/).
