<div align="center">

# Client Musics

**Toque suas próprias músicas no Brookhaven RP, direto do GitHub, ouvidas somente por você.**

![Lua](https://img.shields.io/badge/Lua-Roblox-7C5CFF?style=for-the-badge&logo=lua&logoColor=white)
![Game](https://img.shields.io/badge/Game-Brookhaven_RP-F472B6?style=for-the-badge)
![Audio](https://img.shields.io/badge/Audio-MP3-40CE8E?style=for-the-badge)
![Mobile](https://img.shields.io/badge/Mobile-friendly-F7BE55?style=for-the-badge)

</div>

---

## O que é

O **Client Musics** é a aba do Brookhaven ID Player que toca músicas **locais**. Diferente dos IDs enviados ao jogo, o áudio é reproduzido apenas no seu cliente: nenhum outro jogador escuta, e não é preciso que o ID seja aprovado ou exista no catálogo da Roblox.

Os arquivos `.mp3` ficam no seu repositório do GitHub. O script baixa cada um uma única vez, salva na pasta do executor e reutiliza nas próximas execuções.

---

## Como funciona

```
GitHub (.mp3)  ->  download único  ->  pasta do executor  ->  getcustomasset  ->  tocando só para você
```

1. Você escolhe a música na lista e toca em **Play**.
2. O script baixa o arquivo, caso ainda não esteja salvo.
3. O áudio é carregado como asset local e tocado com os efeitos escolhidos.

---

## Controles

| Controle | Faixa | Descrição |
|---|---|---|
| **Volume** | 0 a 10 | Volume da música |
| **Pitch** | 0.5x a 2x | Altera o tom sem mudar a música |
| **Reverb** | ligado / desligado | Efeito de eco, com sensação de salão |
| **Nightcore** | ligado / desligado | Deixa a música mais rápida e aguda (1.25x) |
| **Loop** | ligado / desligado | Repete a música atual |
| **Stop** | botão | Para a reprodução |

Todos os ajustes valem em tempo real, inclusive com a música tocando. O painel **Now playing** mostra o estado atual: carregando, tocando ou falha ao carregar.

---

## Adicionando suas músicas

### 1. Suba o arquivo no GitHub

Envie o `.mp3` para o seu repositório, por exemplo em `musicas/minha_musica.mp3`.

### 2. Copie o link Raw

Abra o arquivo no GitHub e clique em **Raw**. O link deve começar com `raw.githubusercontent.com`.

### 3. Cole na lista do script

No bloco de configuração, no início do arquivo, edite a tabela `CLIENT_MUSICS`:

```lua
local CLIENT_MUSICS = {
    { name = "Client Music 1", url = "https://raw.githubusercontent.com/USUARIO/REPO/main/music1.mp3" },
    { name = "Client Music 2", url = "https://raw.githubusercontent.com/USUARIO/REPO/main/music2.mp3" },
    { name = "Minha Música",   url = "https://raw.githubusercontent.com/USUARIO/REPO/main/musicas/minha_musica.mp3" },
}
```

Cada linha vira um cartão na playlist, na mesma ordem em que aparece na tabela.

> Use sempre o link **Raw**. Links normais do GitHub entregam uma página HTML, não o áudio, e o script recusa o arquivo.

---

## Requisitos do executor

| Função | Para que serve |
|---|---|
| `writefile` | Salvar o `.mp3` baixado |
| `isfile` | Verificar se a música já foi baixada |
| `getcustomasset` | Transformar o arquivo local em um áudio tocável |
| `game:HttpGet` | Baixar o arquivo do GitHub |

Se o executor não tiver alguma dessas funções, o script avisa com uma notificação e a aba não toca músicas.

---

## Dicas

- Prefira arquivos **MP3** de tamanho moderado. Arquivos muito grandes demoram mais no primeiro download.
- Combine com a opção **Mute GameSounds**, na aba Settings, para ouvir somente a sua música.
- **Nightcore** e **Pitch** funcionam juntos: o Nightcore acelera a faixa e o Pitch ajusta o tom por cima.
- O primeiro Play de cada música é mais lento por causa do download. Os seguintes são imediatos.

---

## Problemas comuns

<details>
<summary><b>Aparece "the link is not an audio file"</b></summary>

O link não aponta para um áudio real. Confirme que é o link **Raw** e que o arquivo é um MP3 válido.
</details>

<details>
<summary><b>Aparece "executor without getcustomasset / writefile"</b></summary>

O seu executor não suporta as funções necessárias para tocar arquivos locais. Troque de executor para usar o Client Musics.
</details>

<details>
<summary><b>A música não muda depois que eu troco o arquivo no GitHub</b></summary>

O arquivo antigo continua salvo na pasta do executor. Renomeie o arquivo no GitHub (e atualize o link) ou apague o arquivo `BKPlayer_...mp3` correspondente na pasta de trabalho do executor.
</details>

<details>
<summary><b>O áudio toca baixo</b></summary>

O volume vai até 10. Aumente o controle **Volume** e confira se o **Mute GameSounds** não está interferindo no volume do seu aparelho.
</details>

---

## Aviso

Este projeto é **não oficial** e não tem ligação com a Roblox Corporation nem com os criadores do Brookhaven RP. Scripts de terceiros podem violar os Termos de Uso da Roblox. Use por sua conta e risco.

---

<div align="center">

Feito por **Web_Julio9**

</div>
