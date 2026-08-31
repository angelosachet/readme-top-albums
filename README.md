# readme-top-albums

Publica no README do seu perfil do GitHub os álbuns — ou as músicas — que você
mais ouviu, com as capas e os links do Spotify. Uma GitHub Action atualiza o
bloco sozinha, todo dia, e só commita quando o ranking muda de verdade.

Sem servidor, sem deploy, sem dependência de npm — um arquivo Node de ~280
linhas usando só o `fetch` nativo.

<!-- exemplo estático; no seu README este bloco é gerado e atualizado pela Action -->
<div align="center">

<table>
  <tr>
    <td align="center" width="33%" valign="top">
      <a href="https://open.spotify.com/album/2nkto6YNI4rUYTLqEwWJ3o"><img src="https://i.scdn.co/image/ab67616d00001e028940ac99f49e44f59e6f7fb3" width="150" alt="Flower Boy - Tyler, The Creator" /></a><br/>
      <a href="https://open.spotify.com/album/2nkto6YNI4rUYTLqEwWJ3o"><b>Flower Boy</b></a><br/>
      <sub>Tyler, The Creator</sub><br/>
      <img src="https://img.shields.io/badge/4%20faixas-1DB954?style=flat-square&labelColor=191414" alt="4 faixas" />
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://open.spotify.com/album/5zi7WsKlIiUXv09tbGLKsE"><img src="https://i.scdn.co/image/ab67616d00001e0230a635de2bb0caa4e26f6abb" width="150" alt="IGOR - Tyler, The Creator" /></a><br/>
      <a href="https://open.spotify.com/album/5zi7WsKlIiUXv09tbGLKsE"><b>IGOR</b></a><br/>
      <sub>Tyler, The Creator</sub><br/>
      <img src="https://img.shields.io/badge/3%20faixas-1DB954?style=flat-square&labelColor=191414" alt="3 faixas" />
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://open.spotify.com/album/54lNPJ6xq2QXwG6jLEIf6C"><img src="https://i.scdn.co/image/ab67616d00001e023fe10c957fc57e5dd7c1db24" width="150" alt="Vibes - VACATIONS" /></a><br/>
      <a href="https://open.spotify.com/album/54lNPJ6xq2QXwG6jLEIf6C"><b>Vibes</b></a><br/>
      <sub>VACATIONS</sub><br/>
      <img src="https://img.shields.io/badge/2%20faixas-1DB954?style=flat-square&labelColor=191414" alt="2 faixas" />
    </td>
  </tr>
</table>

</div>

## Como funciona

Duas APIs, cada uma fazendo o que faz bem:

- **Last.fm** dá o histórico de audição. Ele scrobbla automaticamente o que você
  ouve no Spotify, desde que as contas estejam conectadas.
- **Spotify** dá a capa e o link de cada item, via endpoint de busca.

O script agrega os scrobbles da janela escolhida, agrupa por álbum ou por faixa
(veja [Álbuns ou músicas](#álbuns-ou-músicas)), pega capa e link de cada um e
reescreve o trecho do README entre dois marcadores HTML. A Action commita o
resultado.

O ranking sai de `user.getrecenttracks`, e não dos charts semanais do Last.fm:
esses últimos atrasam e devolvem 0 itens justamente para as semanas recentes.

O acesso ao Spotify usa `client_credentials` — **não há login de usuário nem
refresh token**. Esse fluxo só lê o catálogo público (capa, nome, link), então a
configuração é apenas client id e secret, e não expira nem precisa de manutenção.

## Álbuns ou músicas

O grid pode ranquear discos ou faixas, pela variável `GROUP_BY`:

| `GROUP_BY` | Mostra | Badge | Título padrão |
|---|---|---|---|
| `album` (padrão) | capa do disco, nome do disco, artista | `4 faixas` ou `7 plays` | `🎧 mais ouvidos` |
| `track` | capa do disco, nome da música, artista | `2 plays` | `🎧 mais tocadas` |

Em ambos, a capa e o link vêm do Spotify — no modo `track` o link abre a música,
no modo `album` abre o disco.

**Qual escolher depende de como você ouve.** Se você repete as mesmas músicas,
use `track`: as repetições viram o ranking. Se você ouve disco inteiro sem
repetir faixa, use `album`, porque aí cada música do disco conta 1 e o ranking de
faixas fica todo empatado:

```
GROUP_BY=track            GROUP_BY=album
1 play   COQUETA          4 faixas  Flower Boy
1 play   Deceptacon       3 faixas  IGOR
1 play   PRIDE.           2 faixas  Vibes
```

Com tudo empatado em 1 play, a ordem passa a ser decidida só pelo desempate, e o
top vira uma lista arbitrária com aparência de ranking. No nível de álbum o sinal
aparece, porque ouvir 4 faixas de um disco conta 4.

O padrão é `album` por ser o recorte que funciona nos dois casos: mesmo quem
repete música ouve discos. Se não estiver certo de qual usar, rode nos dois modos
e veja em qual os números variam de verdade.

No modo `album` o badge diz `N faixas` quando o disco rodou sem repetição e
`N plays` quando houve — nesse caso os dois números divergem e mostrar "faixas"
seria errado. No modo `track` só existe uma leitura, então é sempre `N plays`.

Empates, nos dois modos, são resolvidos pelo item ouvido mais recentemente, nunca
por ordem alfabética: numa janela sem repetições, ordenar por nome produz
exatamente o ranking falso descrito acima.

## Instalação

Os arquivos vão no **repositório do seu perfil**: aquele cujo nome é igual ao seu
usuário do GitHub (`fulano/fulano`). É o README dele que aparece na sua página.

### 1. Copie os arquivos

```sh
# de dentro do repo do seu perfil
mkdir -p scripts .github/workflows
curl -o scripts/update-readme.mjs \
  https://raw.githubusercontent.com/angelosachet/readme-top-albums/main/scripts/update-readme.mjs
curl -o .github/workflows/top-albums.yml \
  https://raw.githubusercontent.com/angelosachet/readme-top-albums/main/example/workflows/spotify-weekly.yml
```

> O workflow de exemplo mora em `example/workflows/` neste repositório, e não em
> `.github/workflows/`, de propósito: aqui ele não tem secrets nem README com
> marcadores, e ficaria falhando todo dia. No seu repo ele vai para
> `.github/workflows/`.

### 2. Marque o lugar no seu README

Cole onde você quiser a seção, **apenas um par** — o script se recusa a rodar se
encontrar marcadores duplicados:

```markdown
<!-- SPOTIFY-WEEKLY:START -->
<!-- SPOTIFY-WEEKLY:END -->
```

### 3. Last.fm (obrigatório)

1. Crie a conta em <https://www.last.fm/join>, se ainda não tiver.
2. **Conecte o Spotify** em <https://www.last.fm/settings/applications>. É essa
   conexão que faz o histórico começar a ser registrado.
3. Pegue uma API key em <https://www.last.fm/api/account/create> — basta o nome
   do app, a chave aparece na hora.

O histórico conta **da conexão em diante**: nada do que você ouviu antes é
importado. Nos primeiros dias o grid fica magro, e isso é esperado.

O *Shared secret* que o Last.fm mostra junto da API key **não é necessário** —
ele serve para métodos autenticados de escrita (scrobblar, curtir faixa), e aqui
só lemos.

### 4. Spotify (opcional, mas é o que traz as capas)

Em <https://developer.spotify.com/dashboard>, crie um app (nome qualquer,
redirect URI pode ser `http://localhost`) e copie o **Client ID** e o **Client
Secret**. Sem eles o grid continua sendo gerado, com um placeholder no lugar da
capa e sem link.

### 5. Configure o repositório

Em **Settings → Secrets and variables → Actions**:

| Aba | Nome | Valor |
|---|---|---|
| Secrets | `LASTFM_API_KEY` | a chave do passo 3 |
| Secrets | `SPOTIFY_CLIENT_ID` | opcional |
| Secrets | `SPOTIFY_CLIENT_SECRET` | opcional |
| Variables | `LASTFM_USER` | seu usuário do Last.fm |
| Variables | `SPOTIFY_PROFILE_URL` | opcional: vira um badge no topo da seção |

Pela interface web é melhor que pelo terminal — evita as chaves ficarem no
histórico do shell.

### 6. Rode

**Actions → Albuns mais ouvidos no README → Run workflow.** Depois disso roda
sozinho no horário do cron.

Se o push falhar com `permission denied`, ligue **Settings → Actions → General →
Workflow permissions → Read and write**.

## Configuração

Tudo por variável de ambiente, no `env:` do workflow:

| Variável | Padrão | O que faz |
|---|---|---|
| `LASTFM_API_KEY` | — | **obrigatória** |
| `LASTFM_USER` | — | **obrigatória** |
| `SPOTIFY_CLIENT_ID` | — | sem ela, grid sem capa e sem link |
| `SPOTIFY_CLIENT_SECRET` | — | idem |
| `SPOTIFY_PROFILE_URL` | — | link do seu perfil; vira badge no topo |
| `GROUP_BY` | `album` | `album` ou `track`: ranquear discos ou músicas |
| `ITEM_LIMIT` | `6` | quantos itens mostrar |
| `ITEMS_PER_ROW` | `3` | quantos por linha do grid |
| `WINDOW_DAYS` | `7` | tamanho da janela do ranking, em dias |
| `MAX_PAGES` | `10` | teto de páginas de scrobbles lidas (200 por página) |
| `COVER_SIZE` | `150` | largura da capa em pixels |
| `ACCENT` | `1DB954` | cor de destaque dos badges |
| `INK` | `191414` | cor de fundo dos badges |
| `SECTION_HEADING` | `🎧 mais ouvidos` | título da seção (`🎧 mais tocadas` no modo `track`) |
| `OUTPUT_LANG` | `pt` | `pt` ou `en`, idioma dos textos gerados |
| `TIMEZONE` | `UTC` | fuso da data no rodapé |
| `README_PATH` | `README.md` | qual arquivo alterar |

Os defaults de cor são a paleta do Spotify. Para casar com um README que já tem
identidade própria, sobrescreva `ACCENT`, `INK` e `SECTION_HEADING` — é assim que
o exemplo em [`example/profile-README.md`](example/profile-README.md) usa uma
seção numerada (`02 · som`) em verde-oliva.

## Rodar na sua máquina

```sh
LASTFM_API_KEY=... LASTFM_USER=... \
SPOTIFY_CLIENT_ID=... SPOTIFY_CLIENT_SECRET=... \
node scripts/update-readme.mjs
```

Node 20 ou mais novo (o script usa `fetch` nativo).

## Problemas comuns

**O grid saiu vazio ou com um álbum só.** Provavelmente o Last.fm ainda tem
pouco histórico, ou o Spotify não está conectado a ele. Confira em
<https://www.last.fm/settings/applications> e veja se seus scrobbles recentes
aparecem no seu perfil do Last.fm.

**Todos os álbuns com 1 faixa, ou todas as músicas com 1 play.** Janela curta
demais para o seu volume de audição. Aumente `WINDOW_DAYS`. No modo `track`, um
grid todo empatado em 1 play significa que você não repetiu nenhuma música na
janela — nesse caso `GROUP_BY=album` dá um ranking de verdade.

**`aviso: teto de N paginas atingido` no log.** A janela tem mais scrobbles do
que `MAX_PAGES × 200`, então o ranking está considerando só os mais recentes.
Aumente `MAX_PAGES`.

**`tem mais de um par de marcadores`.** Sobrou um par de marcadores no README,
provavelmente de uma tentativa anterior. Deixe apenas um.

**A Action roda com sucesso mas o README não muda.** Se o log diz `nada mudou`,
o ranking está igual ao que já está publicado — comportamento esperado, para não
poluir o histórico com commits idênticos.

## Licença

MIT — veja [LICENSE](LICENSE).
