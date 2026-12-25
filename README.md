<div align="center">

<img src="imagens/capa.jpg" alt="Warriors Orochi: tradução em português do Brasil, para PlayStation 2, versões americana e europeia" width="100%">

<br><br>

[![Baixar para a versão americana](https://img.shields.io/badge/BAIXAR-americana%20(USA)%202.1-6f42c1?style=for-the-badge)](https://github.com/Seugildinho/warriors-orochi-ptbr/releases/download/v2.1/Warriors_Orochi_PTBR_v2.1.zip)
[![Baixar para a versão europeia](https://img.shields.io/badge/BAIXAR-europeia%20(PAL)%201.1-6f42c1?style=for-the-badge)](https://github.com/Seugildinho/warriors-orochi-ptbr/releases/download/europa-v1.1/Warriors_Orochi_PTBR_Europa_v1.1.zip)

[![Downloads](https://img.shields.io/github/downloads/Seugildinho/warriors-orochi-ptbr/total?style=flat-square&label=downloads&color=6f42c1)](https://github.com/Seugildinho/warriors-orochi-ptbr/releases)
![Jogo: SLUS-21662 e SLES-54875](https://img.shields.io/badge/jogo-SLUS--21662%20%7C%20SLES--54875-444?style=flat-square)
![Aplicador para Windows](https://img.shields.io/badge/aplicador-Windows%20x64-444?style=flat-square)

[**Trailer**](https://youtu.be/MTg6pGP-diA) · [**Como aplicar**](#como-aplicar) · [**Novidades**](#novidades) · [**O que falta**](#o-que-falta) · [**Problemas comuns**](#problemas-comuns) · [**Créditos**](#créditos)

</div>

Diálogos, narrações, tutorial, menus, armas e mensagens de batalha de **Warriors Orochi** em português, com acentos, para as versões americana e europeia do jogo.

<p align="center">
<a href="https://youtu.be/MTg6pGP-diA"><img src="imagens/trailer.jpg" alt="Assistir ao trailer da tradução no YouTube" width="720"></a>
<br>
<b><a href="https://youtu.be/MTg6pGP-diA">▶ Assista ao trailer no YouTube</a></b> (1min28)
</p>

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

<sub>Imagens da versão americana rodando no PCSX2.</sub>

## Como aplicar

Você precisa da **sua própria ISO original**. O jogo não vem no pacote. Baixe o que corresponde a ela:

| Sua ISO | Código | Pacote |
| --- | --- | --- |
| Americana (USA) | SLUS-21662 | **[Tradução 2.1](https://github.com/Seugildinho/warriors-orochi-ptbr/releases/download/v2.1/Warriors_Orochi_PTBR_v2.1.zip)** |
| Europeia (PAL) | SLES-54875 | **[Tradução europeia 1.1](https://github.com/Seugildinho/warriors-orochi-ptbr/releases/download/europa-v1.1/Warriors_Orochi_PTBR_Europa_v1.1.zip)** |

As duas têm os mesmos textos e correções. Os números são diferentes porque a europeia começou depois: a 1.1 dela equivale à 2.1 americana.

1. Baixe o pacote da sua versão na tabela acima e extraia tudo em uma pasta com pelo menos 3 GB livres.
2. Abra **`APLICAR_PATCH.cmd`** e escolha a sua ISO. Se preferir, arraste a ISO para cima desse arquivo.
3. Espere aparecer **CONCLUÍDO** e abra a ISO nova no PCSX2 ou no carregador que você já usa.

O aplicador confere a ISO antes e depois, cria um arquivo novo e não altera o original.

> [!IMPORTANT]
> **Já usa uma versão anterior?** Aplique a nova na ISO **original**, não na ISO já traduzida.
> Os saves do memory card continuam valendo. Save states feitos em outra versão podem mostrar textos antigos.

> [!NOTE]
> O botão verde **Code → Download ZIP** desta página baixa só a documentação. Use a tabela acima.

### Qual ISO serve

| | Americana | Europeia |
| --- | --- | --- |
| Código | **SLUS-21662** | **SLES-54875** |
| Tamanho | 2.677.604.352 bytes | 1.864.761.344 bytes |

SHA-256 da ISO original:

```text
Americana  1c7a1ee34b56612593625ad327f38e3b955c850320b13cfaecada326f86df85e
Europeia   cf6de775b7976e480b86c962c47cc8d0d37cff822d22798ccfd8900ab43eaaeb
```

O nome do arquivo não importa; o SHA-256 precisa ser um desses. CHD e CSO devem ser convertidos para ISO antes.
Cada patch só funciona na sua região. O Warriors Orochi 2 não é compatível.

<details>
<summary><b>Aplicar no Linux, no macOS ou pela linha de comando</b></summary>

<br>

Use o [xdelta 3.2.2](https://github.com/jmacd/xdelta/releases/tag/v3.2.2) dentro da pasta extraída:

```sh
xdelta3 -d -D -R -s "Warriors Orochi (USA).iso" "Warriors_Orochi_USA_PTBR_v2.1.xdelta" "Warriors Orochi PTBR 2.1.iso"
xdelta3 -d -D -R -s "Warriors Orochi (Europe).iso" "Warriors_Orochi_EUROPA_PTBR_v1.1.xdelta" "Warriors Orochi Europa PTBR.iso"
```

No Windows, com caminhos escolhidos por você:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\APLICAR_PATCH.ps1 -IsoOriginal "D:\Jogos\Warriors Orochi (USA).iso" -IsoSaida "D:\Jogos\Warriors Orochi PTBR 2.1.iso"
```

Resultado esperado:

| ISO traduzida | Tamanho |
| --- | --- |
| Americana 2.1 | 2.677.610.496 bytes |
| Europeia 1.1 | 1.864.767.488 bytes |

```text
Americana 2.1  4079cf2e5339d5503b7a19e734b0cd3e859cb0f528857fd7bda10f11d4bc5dc1
Europeia 1.1   d9d1f9bec8e1477d3979ae70f115fe8315a905577df7e334f83472b7602b0e82
```

Os outros hashes estão em [`manifesto.json`](manifesto.json) (americana) e [`manifesto-europa.json`](manifesto-europa.json) (europeia), e os testes dos pacotes em [`VALIDACAO.md`](VALIDACAO.md).

</details>

## Novidades

### Americana 2.1 e europeia 1.1

- **Telas mais legíveis:** os rótulos da tela de status, SALVAR, SIM, NÃO, FÁCIL, DIFÍCIL e outros saíam apagados e agora têm o brilho do original.
- **Imagens que ainda estavam em inglês:** as etiquetas "Base perdida" e "Debandada", as faixas "Derrota", "Exército Aliado", "Exército de Orochi" e "Vitorioso", e o grupo "Outros" na escolha de personagem.
- **Fusão de armas:** "Aumentar ataque" cobria o preço e agora é "Mais ataque". O aviso "Escolha o arquivo para sobrescrever" falava do espaço da arma e foi corrigido.
- **Nomes de arma:** oito eram longos demais e passavam por cima dos atributos na lista. Foram encurtados.
- **Concordância:** corrigida uma fala sobre a Yue Ying em Hasedō.

### Americana 2.0

A comparação é com a 1.0 americana. A versão europeia já nasceu com tudo isso.

| | 1.0 | 2.0 e europeia |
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
- **Testes:** a americana 2.1 foi percorrida no PCSX2, dos menus ao começo de uma batalha. A europeia 1.1 foi vista nos menus do PCSX2 e no começo de uma batalha no port para PC. O jogo inteiro ainda não foi jogado com estas traduções, nem em um PS2 real.

Achou um texto errado, cortado ou em inglês? **[Abra uma issue](https://github.com/Seugildinho/warriors-orochi-ptbr/issues/new)** com uma captura da tela, a versão (americana ou europeia), a fase e o personagem.

## Problemas comuns

| Mensagem | O que fazer |
| --- | --- |
| **ISO incompatível** | Sua ISO é de outra região, já foi modificada ou está em outro formato. Confira se baixou o pacote certo e compare o tamanho e o SHA-256 acima. |
| **O arquivo de saída já existe** | Mova ou renomeie a ISO traduzida que está na pasta e tente de novo. |
| **Patch ou ferramenta corrompido** | Baixe e extraia o pacote outra vez, com todos os arquivos juntos. |
| **Sem espaço ou acesso negado** | Use uma pasta sua, fora de *Arquivos de Programas*, com 3 GB livres. |

## Créditos

**Tradução feita com inteligência artificial**, com direção e testes de Seugildinho.

- **Seugildinho:** projeto, prioridades, testes e feedback.
- **Claude (Anthropic):** IA da americana desde a 2.0 e da europeia. Acentos, textos refeitos, tutorial, imagens e montagem.
- **Codex (OpenAI):** IA da versão 1.0 americana. Tradução, revisão, ferramentas e patch.
- **Argos Translate:** base inglês → português dos diálogos.
- **[xdelta](https://github.com/jmacd/xdelta)**, de Joshua MacDonald: ferramenta de patch incluída no pacote, sob licença Apache 2.0.

Projeto de fã, não oficial. O pacote não inclui o jogo, BIOS ou saves. Warriors Orochi e seus elementos pertencem aos respectivos titulares.
