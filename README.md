# Pastelaria Fuji

Site da Pastelaria Fuji (São José do Rio Preto, SP). Desenvolvido por GR Brands.

## Links

| Página | Prévia (GitHub Pages) | Endereço final |
|---|---|---|
| Início | https://cesteduardo.github.io/pastelaria-fuji/ | https://pastelariafuji.com.br/ |
| Cardápio digital | https://cesteduardo.github.io/pastelaria-fuji/cardapio/ | https://pastelariafuji.com.br/cardapio/ |
| Festas e eventos | https://cesteduardo.github.io/pastelaria-fuji/eventos/ | https://pastelariafuji.com.br/eventos/ |
| Links (bio do Instagram) | https://cesteduardo.github.io/pastelaria-fuji/links/ | https://pastelariafuji.com.br/links/ |

- QR code do cardápio (aponta para https://pastelariafuji.com.br/cardapio/): `entregaveis/qr-cardapio.png` e `entregaveis/qr-cardapio.svg`
- Pedido online: https://pastelariafuji.saipos.com/
- Instagram: https://www.instagram.com/pastelariafuji.rp/ · unidade Max: https://www.instagram.com/pastelariaessu/

## Como pôr no ar (HostGator / cPanel)

1. Baixe este repositório: botão verde **Code** → **Download ZIP**, e descompacte.
2. No cPanel, abra o **Gerenciador de Arquivos** → `public_html` e tire de lá os arquivos do site antigo (guarde uma cópia).
3. Envie para `public_html` **tudo o que está dentro** da pasta descompactada, inclusive o `.htaccess`
   (no Gerenciador de Arquivos, em Configurações, marque "Mostrar arquivos ocultos" para vê-lo).
   O `README.md` pode ficar de fora.
4. Em **SSL/TLS Status**, confirme que o certificado (AutoSSL) cobre `pastelariafuji.com.br` e `www.pastelariafuji.com.br`.
5. Teste: `http://www.pastelariafuji.com.br/sobre` deve abrir `https://pastelariafuji.com.br/#historia`.

O `.htaccess` força HTTPS sem "www", redireciona os endereços do site antigo (/sobre, /contato, /blog),
mostra a página 404 da Fuji, liga a compressão e o cache e bloqueia arquivos internos.

## Editar

Não edite aqui: esta pasta é gerada. O código-fonte fica na pasta do projeto (`_fonte/build.py` + `assets/`),
e `python3 _fonte/build.py && python3 _fonte/publicar.py` regenera tudo com CSS e JS minificados.
