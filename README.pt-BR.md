# Macrix

[English](README.md) · **Português**

Macros de teclado e mouse para Windows, sem programar. O Macrix espera a imagem certa aparecer na tela e então aperta as teclas e clica por você.

**[Baixar a versão mais nova](https://github.com/macrixsuporte/macrix/releases/latest)** (pegue o arquivo `Macrix-Setup`) · Windows 10 e 11 · grátis, sem cadastro · [Site](https://macrixsuporte.github.io/macrix/)

![Janela principal do Macrix com uma lista de ações no modo misto](images/04.webp)

## O que ele faz

- **Age quando a imagem aparece:** recorte um botão da tela e o Macrix só age quando ele surgir.
- **Em sequência, em paralelo ou misto:** uma ação depois da outra, várias ao mesmo tempo ou os dois no mesmo perfil.
- **Controle total do tempo:** atraso, duração da tecla, repetições e intervalos.
- **Só na janela que você escolher:** a macro pausa sozinha quando você troca de janela.
- **Perfis e atalhos globais:** inicie, pare ou reinicie uma macro de qualquer janela.
- **Avisos com som ou voz:** funcionam sem internet e destacam na tela a imagem encontrada.
- **Explica o que aconteceu:** um diagnóstico diz por que uma ação disparou ou não.
- **Nove idiomas:** português (Brasil), inglês, espanhol, alemão, italiano, russo, turco, chinês (simplificado) e japonês.

## Sua primeira macro em três passos

1. **Monte a lista.** Crie uma ação nova, digite a tecla ou grave o que você faz, e dê um nome.
2. **Diga quando agir.** Escolha uma imagem de referência da tela, o atraso e quantas vezes repetir.
3. **Aperte o atalho.** Aperte de novo para parar quando quiser.

## Telas

As fotos estão em inglês, mas o programa tem português.

| Esperar uma imagem | Editar a imagem |
|---|---|
| ![Editor de ação: espera uma imagem na tela antes de agir](images/06.webp) | ![Editor de imagem com remoção de fundo, borracha e zoom](images/10.webp) |
| **Ajustar o tempo** | **Acompanhar ao vivo** |
| ![Editor de ação: atraso, duração e repetições](images/07.webp) | ![Painel de saída: o que cada ação fez durante a macro](images/13.webp) |

## O Windows bloqueou o instalador?

Programas que simulam teclado e mouse costumam ser bloqueados por engano. Baixe o Macrix só por esta página, confira o arquivo como mostrado abaixo e então siga o [passo a passo com imagens](https://macrixsuporte.github.io/macrix/#guide) (em inglês).

## Confira o arquivo baixado

Toda versão traz um `SHA256SUMS.txt`. No PowerShell, dentro da pasta de downloads:

```powershell
Get-FileHash .\Macrix-Setup-*.exe
```

O resultado precisa ser igual ao da linha desse arquivo. O atualizador do Macrix recusa qualquer arquivo que não confira.

## Bom saber

- Instala só para o seu usuário do Windows, sem pedir administrador. Suas macros ficam no seu PC.
- A única conexão que o Macrix faz sozinho é procurar atualização, e dá para desligar.
- Use o Macrix só onde automação é permitida. Muitos jogos e serviços proíbem esse tipo de programa, e a responsabilidade pelo uso é sua.
- Este repositório guarda só o site e os instaladores oficiais. O código não é público.

Suporte: macrix.suporte@gmail.com
