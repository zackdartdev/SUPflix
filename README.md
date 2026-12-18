# SUPflix · estudo de catálogo responsivo

Interface estática com páginas de filmes, séries e animes. O foco do exercício é ajustar a quantidade de capas visíveis conforme a largura disponível.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
# Python 3 · Ctrl+C encerra o servidor
python -m http.server 8000 --bind 127.0.0.1 --directory "Netflix Clone/public"
```

## Notas de desenvolvimento

Abra [a página local](http://127.0.0.1:8000/index.html). Redimensione a janela entre 599 e 600 px e depois entre 999 e 1000 px. Em `js/owl/setup.js`, o carrossel passa de duas para três e depois cinco capas.

Se as capas aparecerem empilhadas, confira no painel de rede se jQuery, Owl Carousel e o arquivo de configuração carregaram nessa ordem. Se o console indicar `owl is not defined`, examine o registro do evento de rolagem depois da inicialização.
