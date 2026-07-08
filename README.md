# Perfil Pessoal - Rafael Mendes

Uma página de perfil pessoal moderna e interativa, construída com HTML, CSS e JavaScript puro.

## Screenshot

![Preview da página de perfil](preview.png)

## Características

- **Design Moderno**: Tema escuro com gradientes roxo/rosa/índigo
- **Partículas Animadas**: Fundo interativo com partículas flutuantes
- **Contadores Animados**: Estatísticas que contam automaticamente ao rolar
- **Barras de Progresso**: Skills com animação suave
- **Cards de Projetos**: Layout responsivo com efeitos hover
- **Formulário de Contato**: Com feedback visual ao enviar
- **Totalmente Responsivo**: Funciona em desktop, tablet e mobile

## Estrutura do Projeto

```
perfil/
├── index.html      # Estrutura HTML principal
├── style.css       # Estilos e animações CSS
└── script.js       # Interações e animações JavaScript
```

## Seções da Página

1. **Header**: Navegação fixa com efeito blur
2. **Hero**: Apresentação com imagem de perfil e tagline
3. **Sobre Mim**: Biografia com estatísticas (47 projetos, 23 países visitados)
4. **Skills**: Barras de progresso para Frontend, Backend e Ferramentas
5. **Projetos**: 3 cards de projetos fictícios (SoundWave, WanderLens, FinanceFlow)
6. **Contato**: Formulário e links para redes sociais
7. **Footer**: Créditos simples

## Tecnologias Utilizadas

- **HTML5**: Semântica e acessibilidade
- **CSS3**: 
  - Flexbox e Grid
  - Animações e transições
  - Variáveis CSS
  - Design responsivo
- **JavaScript**:
  - Intersection Observer API
  - Animações de contadores
  - Manipulação do DOM
- **Font Awesome 6**: Ícones
- **Google Fonts**: Tipografia Inter

## Como Usar

1. Abra o arquivo `index.html` em qualquer navegador moderno
2. Navegue pelas seções usando o menu superior
3. Role a página para ver as animações de entrada
4. Preencha o formulário de contato para testar o feedback visual

## Personalização

### Alterar Cores

Edite as variáveis CSS no início do `style.css`:

```css
:root {
    --accent-1: #6366f1;  /* Índigo */
    --accent-2: #a855f7;  /* Roxo */
    --accent-3: #ec4899;  /* Rosa */
}
```

### Alterar Conteúdo

- **Perfil**: Edite as informações na seção `<section id="home">` e `<section id="about">`
- **Skills**: Modifique as porcentagens em `data-width` nos itens de skill
- **Projetos**: Adicione ou remova cards na seção `<section id="projects">`
- **Contato**: Atualize email, telefone e links de redes sociais

### Adicionar Imagem de Perfil

Substitua o ícone por uma imagem real:

```html
<div class="image-placeholder">
    <img src="sua-foto.jpg" alt="Rafael Mendes">
</div>
```

## Funcionalidades JavaScript

- **Partículas**: 50 partículas coloridas flutuam aleatoriamente
- **Contadores**: Animam de 0 ao valor final quando visíveis
- **Skill Bars**: Preenchem até a porcentagem definida
- **Scroll Suave**: Links do menu rolam suavemente até a seção
- **Header Dinâmico**: Fundo mais escuro ao rolar
- **Formulário**: Simula envio com mensagem de sucesso

## Licença

Este projeto é open source e pode ser usado livremente para projetos pessoais ou comerciais.

## Contato

Rafael Mendes - rafael@mendes.dev

Projeto criado como exemplo de perfil pessoal moderno com HTML, CSS e JavaScript puro.
