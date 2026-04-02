# VidFlow

Uma plataforma de streaming de vídeos inspirada no YouTube, desenvolvida com HTML, CSS e JavaScript vanilla. O projeto foi criado como parte do curso de Front-End da Alura.

## 🎯 Sobre o Projeto

**VidFlow** é um aplicativo web interativo que permite buscar, filtrar e visualizar vídeos educacionais sobre tecnologia, programação e desenvolvimento. Todos os vídeos são carregados de uma API local em JSON e exibidos dinamicamente na página.

## ✨ Funcionalidades

- ✅ **Listagem de Vídeos**: Exibição dinâmica de vídeos com embeddings do YouTube
- 🔍 **Busca por Título**: Filtre vídeos em tempo real digitando na barra de pesquisa
- 🏷️ **Filtro por Categorias**: Navegue pelos conteúdos por categorias (Programação, Mobile, Data Science, Podcasts)
- 📱 **Design Responsivo**: Interface adaptável para diferentes tamanhos de tela usando Flexbox
- 📹 **Menu Lateral**: Navegação intuitiva com opções como Início, Explorar, Shorts, Inscrições, Biblioteca e mais

## 📁 Estrutura do Projeto

```
projeto-vidflow-main/
├── index.html              # Arquivo principal HTML
├── script.js               # Lógica JavaScript da aplicação
├── backend/
│   └── videos.json         # Base de dados de vídeos
├── css/
│   ├── reset.css          # Resetar estilos padrão do navegador
│   ├── estilos.css        # Estilos gerais da aplicação
│   └── flexbox.css        # Regras de layout Flexbox
├── img/
│   ├── sidebar/           # Ícones do menu lateral
│   ├── topbar/            # Ícones da barra superior
│   └── videos/            # Imagens dos canais/thumbnails
└── README.md              # Este arquivo
```

## 🚀 Como Usar

### Pré-requisitos

- Um navegador moderno (Chrome, Firefox, Safari, Edge)
- Node.js e npm (para executar um servidor local)

### Instalação

1. **Clone ou baixe o projeto:**

   ```bash
   git clone <URL-do-repositório>
   cd projeto-vidflow-main
   ```

2. **Inicie um servidor JSON local:**

   ```bash
   # Usando json-server (instalar globalmente se necessário)
   npm install -g json-server
   json-server --watch backend/videos.json --port 3000
   ```

3. **Abra no navegador:**

   ```bash
   # Você pode usar qualquer servidor HTTP local
   # Exemplo com Python 3:
   python -m http.server 8000

   # Ou com Live Server no VS Code
   ```

4. **Acesse a aplicação:**
   - Abra seu navegador em `http://localhost:8000` (ou a porta que você configurou)

## 🎮 Como Usar a Aplicação

### Pesquisa

- Digite na **barra de pesquisa** para filtrar vídeos por título em tempo real

### Filtrar por Categorias

- Clique nos **botões de categoria** acima de "Início" (Programação, Mobile, Data Science, Podcasts, etc.)
- Clique em **"Tudo"** para exibir todos os vídeos


## 💻 Tecnologias Utilizadas

- **HTML5**: Estrutura semântica da página
- **CSS3**: Estilos e layout com Flexbox
- **JavaScript (Vanilla)**: Lógica interativa da aplicação
- **Fetch API**: Requisições HTTP para carregar vídeos
- **JSON**: Formato de dados para os vídeos
- **YouTube Embed**: Incorporação de vídeos do YouTube

## 📝 Estrutura de Dados (videos.json)

Cada vídeo possui os seguintes atributos:

```json
{
  "id": 1,
  "titulo": "Conhecendo a linguagem Go | Hipsters.Talks",
  "descricao": "3 mil visualizações",
  "url": "https://www.youtube.com/embed/y8FeZMv37WU",
  "imagem": "https://github.com/...",
  "categoria": "Programação"
}
```

## 🎓 Conceitos de Aprendizado

Este projeto prática:

- ✅ Consumo de APIs REST com Fetch
- ✅ Manipulação do DOM com JavaScript
- ✅ Event Listeners e tratamento de eventos
- ✅ Métodos de Array (`forEach`, `querySelectorAll`)
- ✅ Manipulação de strings (`toLocaleLowerCase`, `includes`)
- ✅ Layout responsivo com Flexbox
- ✅ Boas práticas de organização de código
- ✅ Tratamento de erros com try/catch

## 🔧 Possíveis Melhorias

- [ ] Adicionar paginação de vídeos
- [ ] Implementar sistema de likes/favoritos
- [ ] Adicionar autenticação de usuário
- [ ] Criar sistema de comentários
- [ ] Melhorar acessibilidade (WCAG)
- [ ] Adicionar animações e transições
- [ ] Implementar local storage para salvar preferências
- [ ] Deploy em plataforma (Vercel, Netlify)

## 📄 Licença

Este projeto é um trabalho educacional desenvolvido para fins de aprendizado. Sinta-se livre para usar, modificar e distribuir conforme necessário.

## 👨‍💼 Autor

Projeto desenvolvido como parte da formação Front-End da [Alura](https://www.alura.com.br/).

---

**Aproveite o VidFlow! 🎬**
