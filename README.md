# Amigo Secreto

Projeto simples de Amigo Secreto feito com HTML, CSS e JavaScript.  
O usuário pode adicionar nomes de amigos e realizar o sorteio de forma automática.

## Funcionalidades
- Adicionar nomes na lista.
- Evitar nomes duplicados ou em branco.
- Exibir a lista de amigos cadastrados.
- Sortear aleatoriamente um amigo secreto.
- Interface simples e responsiva.

## Estrutura do projeto
```
├── index.html   # Estrutura principal da aplicação
├── style.css    # Estilos da interface
└── app.js       # Lógica de adicionar e sortear amigos
```

## Como rodar o projeto

### Opção 1: Abrir direto no navegador
1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` no navegador (duplo clique).
3. O site já estará funcionando.

### Opção 2: Usando servidor local
Se preferir rodar via `localhost`, é possível:
- No Visual Studio Code, instalar a extensão Live Server e abrir o `index.html` com ela.
- Usando Python (se instalado):
  ```bash
  cd caminho/do/projeto
  python -m http.server 5500
  ```
  Depois acesse [http://localhost:5500](http://localhost:5500).

## Layout
O design foi feito com CSS puro, utilizando variáveis de cor e tipografia personalizada do Google Fonts.

## Tecnologias usadas
- HTML5
- CSS3
- JavaScript (ES6+)

## Autor
Projeto desenvolvido por Salete.
