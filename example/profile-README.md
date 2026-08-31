# Exemplo: encaixar a seção num README com identidade própria

Este é o uso real que originou o projeto. O README do perfil já tinha uma
paleta (verde-oliva `7FBF6F` sobre `0a0a0a`), badges `for-the-badge` e seções
numeradas (`01 · stack`). Em vez de aceitar os defaults do Spotify, o workflow
sobrescreve três variáveis para a seção entrar como se sempre tivesse estado ali:

```yaml
env:
  ACCENT: '7FBF6F'
  INK: '0a0a0a'
  SECTION_HEADING: '02 · som'
  OUTPUT_LANG: 'pt'
  TIMEZONE: 'America/Sao_Paulo'
```

Resultado ao vivo: <https://github.com/angelosachet>

---

## Estrutura mínima de um README de perfil

```markdown
# Olá 👋

Um parágrafo sobre você.

---

<!-- SPOTIFY-WEEKLY:START -->
<!-- SPOTIFY-WEEKLY:END -->
```

O bloco entre os marcadores é reescrito pela Action a cada execução. Tudo fora
deles fica intacto, então escreva o que quiser antes e depois.

O que a Action gera ali dentro tem esta forma:

```markdown
<!-- SPOTIFY-WEEKLY:START -->

<div align="center">

## `02 · som`

<sub>Os discos que mais rodaram nos últimos 7 dias.</sub>

<br/>

<table>
  <tr>
    <td align="center" width="33%" valign="top">
      <a href="..."><img src="..." width="150" alt="Flower Boy - Tyler, The Creator" /></a><br/>
      <a href="..."><b>Flower Boy</b></a><br/>
      <sub>Tyler, The Creator</sub><br/>
      <img src="..." alt="4 faixas" />
    </td>
    <!-- ... -->
  </tr>
</table>

<sub>Ranking do <a href="...">Last.fm</a> · capas e links do Spotify · atualizado em 31/08/2026</sub>

</div>

<!-- SPOTIFY-WEEKLY:END -->
```

Como é HTML dentro de markdown, o GitHub renderiza o grid centralizado com as
capas clicáveis. `<sub>` e `<b>` são permitidos pelo sanitizador do GitHub;
`<style>` e `class` não seriam, por isso as cores vêm de badges do shields.io em
vez de CSS.
