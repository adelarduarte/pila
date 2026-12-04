# Pila

Controle financeiro pessoal pelo método 50/30/20, gratuito e sem cadastro. Um projeto da [Infformo](https://infformo.com).

- `index.html`: página de apresentação (pila.infformo.com)
- `app/`: o aplicativo (pila.infformo.com/app), instalável e offline

Não há servidor nem banco de dados: tudo roda no navegador e os dados ficam no aparelho de cada pessoa (IndexedDB).

## Publicar uma versão nova

1. Substitua os arquivos alterados.
2. Em `app/sw.js`, aumente `VERSAO` (por exemplo, `pila-1.0.1`). Sem isso, os aparelhos continuam com a versão antiga guardada.
3. O GitHub Pages publica em cerca de um minuto.

Nunca mude o endereço do app (domínio ou a pasta `app/`): os dados de quem já usa estão ligados a ele.
