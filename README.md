# Quem escolhe o que vemos?

Site de recursos para professores, com materiais para a aplicação desplugada da sequência didática de Luciana do Amaral Teixeira.

## Publicar no GitHub Pages

1. Descompacte o ZIP no computador.
2. Abra ou crie o repositório que receberá o site.
3. Envie **o conteúdo descompactado** para a raiz do repositório, mantendo `index.html`, `style.css`, `app.js`, `resources.json`, `.nojekyll`, `assets/` e `downloads/` no mesmo nível. Não envie apenas o ZIP.
4. Nas configurações do repositório, habilite o GitHub Pages para publicar a partir da branch que recebeu os arquivos, usando a pasta raiz (`/`).
5. Aguarde a publicação e use o endereço fornecido pelo GitHub Pages.

O site é estático: não precisa de instalação, compilação, banco de dados ou conta no ChatGPT. Os caminhos relativos funcionam também quando o endereço inclui o nome do repositório.

## Conteúdo

- `index.html`: página principal.
- `style.css`: aparência e adaptação a telas menores.
- `app.js`: busca, filtros e prévias.
- `resources.json`: catálogo e dados dos nove materiais.
- `assets/`: imagens usadas no site e nas prévias.
- `downloads/`: oito PDFs e o perfil fictício em PNG, prontos para download.
- `.nojekyll`: permite a publicação como arquivos estáticos.

Os PDFs e o PNG são os materiais originais disponibilizados pela autora; os arquivos foram renomeados para facilitar os links, sem alteração de conteúdo. O artigo em elaboração não faz parte deste pacote.

## Editar

Textos e cartões estão em `index.html`. Para substituir ou adicionar materiais, atualize também `resources.json` e o bloco JSON com id `resource-data` dentro de `index.html`, mantendo seus dados correspondentes. Prévia e arquivo para download são arquivos diferentes. Após editar, teste os botões de download, os filtros e a busca.

## Antes de distribuir aos estudantes

O roteiro de Dentro da bolha contém a notícia integral e orientações reservadas ao professor. A identificação no site é um aviso pedagógico, não uma proteção por senha. Preserve a revelação durante a atividade.

## Autoria

Luciana do Amaral Teixeira — FAETEC e UFRJ.
A autora pode acrescentar ao repositório os termos de licença que escolher. Este pacote não atribui uma licença automaticamente.
