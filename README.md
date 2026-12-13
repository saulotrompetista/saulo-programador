# Saulo Programador

Site pessoal de desenvolvimento de software: sites, lojas virtuais, sistemas web e agentes de IA.

## Estrutura

```
index.html              página principal (HTML, CSS e JS em um só arquivo)
barra-do-mendes.html    projeto: Prefeitura de Barra do Mendes
barbearia.html          projeto: No Seu Stilo Barbearia
.nojekyll               faz o GitHub Pages servir os arquivos como estão
```

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `saulo-programador`).
2. Envie todos os arquivos desta pasta para a raiz do repositório (os 3 arquivos HTML devem ficar lado a lado, sem subpastas).
3. Vá em **Settings > Pages**.
4. Em **Source**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e clique em **Save**.
5. Em alguns minutos o site estará em `https://SEU-USUARIO.github.io/saulo-programador/`.

Dica: se o repositório se chamar `SEU-USUARIO.github.io`, o site abre direto em `https://SEU-USUARIO.github.io/`.

## Como editar

- **Menu:** edite a lista `MENU` no script do final do `index.html`.
- **Telefone:** procure por `99792-9781` e `5511997929781` no `index.html`.
- **Novos projetos:** salve o HTML na mesma pasta do `index.html` e crie um cartão novo na seção Portfólio.

## Observações

- As imagens estão embutidas nos próprios arquivos HTML, então não há pasta de imagens.
- Parte das fotos da página da prefeitura vem de um servidor externo e pode não carregar se esse servidor ficar fora do ar.
- O agendamento da barbearia guarda os dados no navegador de cada visitante (`localStorage`), não em um servidor.
