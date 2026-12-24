🇧🇷 Português · [🇺🇸 English](README.en.md)

# Pomar Apps

Todos os apps em tela cheia, em páginas, com pastas, busca ao digitar e modo de edição.

Faz parte do **[Pomar OS](https://github.com/Pomar-OS/pomar-os)**, que dá o jeito do Mac a qualquer computador com Ubuntu 24.04, principalmente aos Macs antigos. O desenvolvimento acontece no `pomar-os`; este repositório é uma cópia sincronizada a cada versão, para quem quer estudar ou reaproveitar só este programa.

![Apps](https://raw.githubusercontent.com/Pomar-OS/pomar-os/main/docs/imagens/apps.webp)

## O que faz

- Páginas que deslizam com dois dedos, a roda do mouse, ⌘←/→ ou os pontos
- Busca ao digitar, sem acento e por palavra-chave, também dentro das pastas
- Arrastar reorganiza; soltar um app sobre outro cria uma pasta com o nome da categoria
- Segurar um ícone (ou a tecla Option) faz os ícones tremerem; o X remove os apps que você instalou
- Ponto azul nos apps novos até a primeira abertura; arrastar para a Dock adiciona o app nela
- Abre com a pinça de quatro dedos no trackpad ou pelo ícone na Dock
- Pastas por categoria, como a vista Apps do macOS Tahoe: Produtividade e Finanças, Criatividade, Entretenimento, Utilitários…
- Apps novos entram sozinhos na pasta certa, com o ponto azul
- Botão direito no vazio ▸ Organizar por Categorias, sem mexer nas suas pastas

## Atalhos

| Atalho | O que faz |
|---|---|
| pinça de 4 dedos | abrir |
| ⌘← / ⌘→ | trocar de página |
| Esc | fechar |

## Usar

O jeito mais simples é instalar o Pomar OS inteiro: veja o [guia de instalação](https://github.com/Pomar-OS/pomar-os/blob/main/docs/INSTALAR.md).

Para estudar ou rodar só este programa num Ubuntu 24.04 com KDE Plasma 5, o código está em `src/` (com `src/comum/`, a biblioteca comum dos apps). As dependências de cada app estão na etapa `75-macos.sh` do pomar-os.

Os nomes que aparecem na tela vêm do pacote de marca (`src/comum/marca.py`).

## Testes

Os arquivos `teste_*.py` rodam sem tela (`QT_QPA_PLATFORM=offscreen`), com dados e serviços falsos.

## Licença e autores

GPL-3.0. Criado por **Alan Grossi** e **Claude** (Anthropic), 2026.

