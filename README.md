<div align="center">

<img src="imagens/capa.jpg" alt="Warriors Orochi: tradução em português do Brasil, versão 2.0 para PlayStation 2" width="100%">

<br><br>

[![Baixar a tradução 2.0](https://img.shields.io/badge/BAIXAR%20A%20TRADU%C3%87%C3%83O-vers%C3%A3o%202.0-6f42c1?style=for-the-badge)](https://github.com/Seugildinho/warriors-orochi-ptbr/releases/download/v2.0/Warriors_Orochi_PTBR_v2.0.zip)

[![Downloads](https://img.shields.io/github/downloads/Seugildinho/warriors-orochi-ptbr/total?style=flat-square&label=downloads&color=6f42c1)](https://github.com/Seugildinho/warriors-orochi-ptbr/releases)
![Jogo: USA, SLUS-21662](https://img.shields.io/badge/jogo-USA%20SLUS--21662-444?style=flat-square)
![Aplicador para Windows](https://img.shields.io/badge/aplicador-Windows%20x64-444?style=flat-square)

[**Como aplicar**](#como-aplicar) · [**Novidades da 2.0**](#novidades-da-20) · [**O que falta**](#o-que-falta) · [**Problemas comuns**](#problemas-comuns) · [**Créditos**](#créditos)

</div>

Diálogos, narrações, tutorial, menus, armas e mensagens de batalha de **Warriors Orochi** em português, agora com acentos.

<table>
<tr>
<td width="50%"><img src="imagens/batalha.jpg" alt="Batalha: Zhao Yun diz Não há tempo a perder!"></td>
<td width="50%"><img src="imagens/dialogo.jpg" alt="Diálogo de Magoichi Saika: O castelo está sob pesada guarda."></td>
</tr>
<tr>
<td><img src="imagens/cenario.jpg" alt="Tela Selecionar cenário com a Batalha do Território de Wu"></td>
<td><img src="imagens/tutorial.jpg" alt="Página do tutorial sobre o Tipo Força"></td>
</tr>
<tr>
<td><img src="imagens/armas.jpg" alt="Tela de armas com a Lança do Dragão e seus atributos"></td>
<td><img src="imagens/mapa.jpg" alt="Menu de preparação da batalha com o mapa"></td>
</tr>
</table>

<sub>Imagens da versão 2.0 rodando no PCSX2.</sub>

## Como aplicar

Você precisa da **sua própria ISO americana original**. O jogo não vem no pacote.

1. **[Baixe o pacote da versão 2.0](https://github.com/Seugildinho/warriors-orochi-ptbr/releases/download/v2.0/Warriors_Orochi_PTBR_v2.0.zip)** e extraia tudo em uma pasta com pelo menos 3 GB livres.
2. Abra **`APLICAR_PATCH.cmd`** e escolha a sua ISO. Se preferir, arraste a ISO para cima desse arquivo.
3. Espere aparecer **CONCLUÍDO** e abra a ISO nova no PCSX2 ou no carregador que você já usa.

O aplicador confere a ISO antes e depois, cria um arquivo novo e não altera o original.

> [!IMPORTANT]
> **Já usa a 1.0?** Aplique a 2.0 na ISO **original**, não na ISO já traduzida.
> Os saves do memory card continuam valendo. Save states feitos na 1.0 podem mostrar textos antigos.

> [!NOTE]
> O botão verde **Code → Download ZIP** desta página baixa só a documentação. Use o link acima.

### Qual ISO serve

| | |
| --- | --- |
| Região e código | USA / NTSC-U, **SLUS-21662** |
| Tamanho | 2.677.604.352 bytes |
| SHA-256 | `1c7a1ee34b56612593625ad327f38e3b955c850320b13cfaecada326f86df85e` |

O nome do arquivo não importa; o SHA-256 precisa ser esse. CHD e CSO devem ser convertidos para ISO antes.
A versão europeia e o Warriors Orochi 2 não são compatíveis com este patch.

<details>
<summary><b>Aplicar no Linux, no macOS ou pela linha de comando</b></summary>

<br>

Use o [xdelta 3.2.2](https://github.com/jmacd/xdelta/releases/tag/v3.2.2) dentro da pasta extraída:

```sh
xdelta3 -d -D -R -s "Warriors Orochi (USA).iso" "Warriors_Orochi_USA_PTBR_v2.0.xdelta" "Warriors Orochi PTBR 2.0.iso"
```

No Windows, com caminhos escolhidos por você:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\APLICAR_PATCH.ps1 -IsoOriginal "D:\Jogos\Warriors Orochi (USA).iso" -IsoSaida "D:\Jogos\Warriors Orochi PTBR 2.0.iso"
```

A ISO traduzida deve ter **2.677.610.496 bytes** e este SHA-256:

```text
254f1b039d7918c9330652bcc7146843bde458ea4674fdd8d567a5e1399f3a41
```

Os outros hashes estão em [`manifesto.json`](manifesto.json), e os testes do pacote em [`VALIDACAO.md`](VALIDACAO.md).

</details>

## Novidades da 2.0

| | 1.0 | 2.0 |
| --- | --- | --- |
| Diálogos | Sem acentos | Com ã, õ, ç, é, í, ó e os demais |
| Mensagens de batalha | Tradução automática revisada | Reescritas, com concordância |
| Narrações entre as fases | Tradução automática revisada | 249 linhas refeitas |
| Tutorial | Em inglês | 6 páginas em português |
| Nomes das batalhas e tela de cenário | Parte em inglês, lista desalinhada | Traduzidos e alinhados |
| Pausa e avisos de combate | Alguns cortados ou fora do lugar | Redesenhados |

O histórico completo está no [`CHANGELOG.md`](CHANGELOG.md).

## O que falta

- **Continua em inglês:** as vozes, os ícones PWR/SPD/TEC, "K.O. COUNT", "Combo!" e o cartão "STORY MODE", que faz parte de um vídeo.
- **Falas dos personagens:** boa parte ainda é a tradução automática revisada da 1.0 e pode soar literal.
- **Testes:** a 2.0 foi percorrida no PCSX2 do menu até o começo de uma batalha. O jogo inteiro ainda não foi jogado nesta versão, nem em um PS2 real.

Achou um texto errado, cortado ou em inglês? **[Abra uma issue](https://github.com/Seugildinho/warriors-orochi-ptbr/issues/new)** com uma captura da tela, a fase e o personagem.

## Problemas comuns

| Mensagem | O que fazer |
| --- | --- |
| **ISO incompatível** | Sua ISO é de outra região, já foi modificada ou está em outro formato. Confira o tamanho e o SHA-256 acima. |
| **O arquivo de saída já existe** | Mova ou renomeie a ISO traduzida que está na pasta e tente de novo. |
| **Patch ou ferramenta corrompido** | Baixe e extraia o pacote outra vez, com todos os arquivos juntos. |
| **Sem espaço ou acesso negado** | Use uma pasta sua, fora de *Arquivos de Programas*, com 3 GB livres. |

## Créditos

**Tradução feita com inteligência artificial**, com direção e testes de Seugildinho.

- **Seugildinho:** projeto, prioridades, testes e feedback.
- **Claude (Anthropic):** IA da versão 2.0. Acentos, textos refeitos, tutorial, imagens e montagem.
- **Codex (OpenAI):** IA da versão 1.0. Tradução, revisão, ferramentas e patch.
- **Argos Translate:** base inglês → português dos diálogos.
- **[xdelta](https://github.com/jmacd/xdelta)**, de Joshua MacDonald: ferramenta de patch incluída no pacote, sob licença Apache 2.0.

Projeto de fã, não oficial. O pacote não inclui o jogo, BIOS ou saves. Warriors Orochi e seus elementos pertencem aos respectivos titulares.
