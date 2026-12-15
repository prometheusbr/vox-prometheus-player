<div align="center">

# 🎵 Brookhaven ID Player

**Um tocador de IDs de música para o Brookhaven RP, com UI moderna, músicas locais via GitHub e chat global.**

![Lua](https://img.shields.io/badge/Lua-Roblox-7C5CFF?style=for-the-badge&logo=lua&logoColor=white)
![Game](https://img.shields.io/badge/Game-Brookhaven_RP-F472B6?style=for-the-badge)
![Version](https://img.shields.io/badge/version-1.0-40CE8E?style=for-the-badge)
![Mobile](https://img.shields.io/badge/Mobile-friendly-F7BE55?style=for-the-badge)

</div>

---

## ✨ Recursos

| | Recurso | Descrição |
|---|---|---|
| 🎶 | **Musics** | Playlist de IDs organizada, tocando direto nos remotes do Brookhaven |
| 🎧 | **Client Musics** | Músicas que **só você ouve**, baixadas do GitHub, com volume, pitch, reverb e nightcore |
| ⚙️ | **Settings** | Mute GameSounds, FPSCAP de 120 FPS e botão para descarregar o script |
| 💬 | **Chat global** | Chat entre todos os servidores, com filtro de palavrões e anti-spam |
| 📱 | **UI compacta** | Janela estreita, arrastável e com escala automática para celular |

---

## 🖼️ Interface

A janela tem **3 abas**:

```
┌──────────────────────────────────────┐
│ ♪  Brookhaven ID Player     👤 Member│
├──────────────────────────────────────┤
│  Musics │ Client Musics │ Settings   │
├──────────────────────────────────────┤
│  SEND TO                             │
│  [House] [Tool] [Horse]              │
│  [Vehicle] [Scooter] [All]           │
│                                      │
│  PLAYLIST · 5                        │
│  1. Music 1   ID: 111111111  [Play]  │
│  2. Music 2   ID: 111111111  [Play]  │
│  ...                                 │
└──────────────────────────────────────┘
```

Na barra superior da tela ficam os botões **Hide UI** e **Chat**.
Atalho no PC: tecla **`R`** para mostrar ou esconder a janela.

---

## 🎶 Aba Musics

Toca IDs de áudio pelos remotes do jogo. Você escolhe **para onde** enviar:

| Alvo | Remote usado |
|---|---|
| 🏠 **House** | `PickHouseMusicText` |
| 🔧 **Tool** | `ToolMusicText` |
| 🐴 **Horse** | `PickingHorseMusicText` |
| 🚗 **Vehicle** | `PickingVehicleMusicText` |
| 🛴 **Scooter** | `PickingScooterMusicText` |

- Dá para marcar **vários alvos** ao mesmo tempo, ou usar **All**.
- A seção **Custom** permite tocar qualquer ID digitando na hora.
- O botão **Stop music** envia um texto em branco para os alvos selecionados.

### ➕ Adicionando suas músicas

No topo do script, edite a tabela `MUSICS`. Cada linha vira um cartão na playlist:

```lua
local MUSICS = {
    { name = "Music 1", id = "111111111" },
    { name = "Music 2", id = "111111111" },
    { name = "Meu Funk",  id = "123456789" },   -- adicione quantas quiser
}
```

> 💡 Os `111111111` são apenas placeholders. Troque pelos IDs que funcionam.

---

## 🎧 Aba Client Musics

Músicas **locais**: só quem usa o script escuta. Os arquivos `.mp3` são baixados do GitHub, salvos na pasta do executor e tocados com `getcustomasset`.

### Controles

| Controle | Faixa | Descrição |
|---|---|---|
| 🔊 **Volume** | 0 a 10 | Volume da música |
| 🎚️ **Pitch** | 0.5x a 2x | Altera o tom |
| 🌌 **Reverb** | on/off | Efeito de eco / salão |
| ⚡ **Nightcore** | on/off | Mais rápida e aguda (1.25x) |
| 🔁 **Loop** | on/off | Repete a música atual |

### ➕ Adicionando músicas locais

1. Suba o `.mp3` no seu repositório GitHub.
2. Abra o arquivo e clique em **Raw** para copiar o link.
3. Cole na tabela `CLIENT_MUSICS`:

```lua
local CLIENT_MUSICS = {
    { name = "Client Music 1", url = "https://raw.githubusercontent.com/USUARIO/REPO/main/music1.mp3" },
    { name = "Minha Música",   url = "https://raw.githubusercontent.com/USUARIO/REPO/main/minha.mp3" },
}
```

> ⚠️ Use sempre o link **RAW** (`raw.githubusercontent.com`). Links normais do GitHub baixam uma página HTML, não o áudio.

---

## ⚙️ Aba Settings

| Opção | O que faz |
|---|---|
| 🔇 **Mute GameSounds** | Silencia todos os sons do jogo (Workspace e SoundService). Útil para ouvir só as Client Musics |
| 🚀 **Enable FPSCAP** | Libera o limite de FPS para **120** (desligando, volta para 60) |
| ❌ **Disable UI** | Descarrega o script por completo (toque duas vezes para confirmar) |

---

## 💬 Chat global

Um chat compartilhado entre **todos os servidores** que usam o script.

- 👑 **Owner**: tag colorida exclusiva do `Web_Julio9`
- 👤 **Member**: tag de todos os outros usuários

### 🛡️ Proteções

- **Filtro de palavrões** em português e inglês, que entende acentos, números no lugar de letras (`p0rr@`), letras repetidas e letras separadas (`p.u.t.a`)
- Evita falsos positivos (ex.: "computador" e "porão" passam normalmente)
- **Anti-spam**: intervalo mínimo de 2 segundos entre mensagens
- **Sem repetição**: a mesma mensagem não pode ser reenviada em sequência
- **Mute automático**: 3 mensagens bloqueadas resultam em 60 segundos sem poder falar
- Limite de **150 caracteres** por mensagem

---

## 🚀 Como usar

1. Abra o **Brookhaven RP**.
2. Execute o script no seu executor:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/USUARIO/REPO/main/BrookhavenIDPlayer.lua"))()
```

3. Escolha o alvo (House, Tool...) e toque em **Play** na música desejada.

---

## 🧰 Requisitos do executor

| Função | Usada em |
|---|---|
| `request` / `http_request` | Chat global |
| `writefile`, `isfile`, `getcustomasset` | Client Musics |
| `setfpscap` | Enable FPSCAP |
| `gethui` *(opcional)* | Esconder a UI do CoreGui |

Se alguma função não existir, o script avisa e o resto continua funcionando.

---

## 🔧 Configuração rápida

Tudo fica no bloco **CONFIG** no início do arquivo:

| Variável | Para que serve |
|---|---|
| `MUSICS` | Playlist de IDs da aba Musics |
| `CLIENT_MUSICS` | Playlist de links `.mp3` da aba Client Musics |
| `CHAT_DB` / `CHAT_PATH` | Banco Firebase e caminho usado pelo chat |
| `TARGETS` | Remotes do Brookhaven (nome ou índice) |

---

## ❓ Problemas comuns

<details>
<summary><b>A música não toca em House/Vehicle/Horse/Scooter</b></summary>

Esses remotes são acessados pelo **índice** dentro de `ReplicatedStorage.RE`. Se o Brookhaven for atualizado, a ordem pode mudar. Ajuste o `index` correspondente na tabela `TARGETS`.
</details>

<details>
<summary><b>"the link is not an audio file"</b></summary>

O link não aponta para um `.mp3` real. Confira se é o link **Raw** e se o arquivo é um áudio válido.
</details>

<details>
<summary><b>O chat mostra "access denied"</b></summary>

As regras do Firebase estão bloqueando o caminho do chat. Libere leitura e escrita em `chat/brookhaven_global` ou troque `CHAT_DB` pelo seu próprio banco.
</details>

<details>
<summary><b>"Your executor has no setfpscap"</b></summary>

O seu executor não suporta essa função. O restante do script não é afetado.
</details>

---

## ⚠️ Aviso

Este projeto é **não oficial** e não tem qualquer ligação com a Roblox Corporation ou com os criadores do Brookhaven RP. Scripts de terceiros podem violar os Termos de Uso da Roblox. Use por sua conta e risco.

---

<div align="center">

Feito com 💜 por **Web_Julio9**

</div>
