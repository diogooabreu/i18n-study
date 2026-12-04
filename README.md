# Sobre o projeto
Esse projeto foi criado para estudar e aplicar i18n.js, para ajudar na tradução e adaptação do site a outros idiomas.

## O que é de fato i18n.js?
No contexto de sites estáticos (HTML, CSS e JS puros), é o script responsável por gerenciar a internacionalização da interface, ou seja, permitir alterar os textos entre diferentes idiomas sem duplicação fo HTML.
Pode ser um arquivo JavaScript próprio criado para o projeto, ou uma implementação simples baseada na mesma lógica de dicionários de tradução, separando a estrutura da página HTML do conteúdo textual (que ficam em arquivos de idioma, como locales/pt.json e locales/en.json).

## Como funciona
- Cada idioma possui um arquivo estrutuado (JSON) com pares de chave e texto, mapeando para o texto correspondente.
- Os elementos do HTML que variam conforme o idioma recebem um atributo identificador (como data-i18n="hero.title"), mantendo um texto inicial de apoio na marcação.
- O script identifica o idioma ativo (por exemplo, salvo no localStorage ou definido como padrão) e reage à ação do usuário em um botão ou seletor de idioma.
- O i18n.js carrega o arquivo .json do idioma selecionado (via fetch), localiza os elementos marcados no DOM e substitui seus textos pelos valores correspondentes do dicionário, atualizando também o atributo lang da página e salvando a preferência.

## Estrutura do projeto
```
esse-projeto/
├── index.html
├── robots.txt
├── sitemap.xml
├── css/
│   └── style.css
├── js/
│   └── i18n.js
└── locales/
    ├── pt.json
    └── en.json
```