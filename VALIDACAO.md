# Validação dos pacotes

## Americana 2.1

O patch foi gerado comparando a ISO americana original com a ISO traduzida 2.1.

| Arquivo | SHA-256 |
| --- | --- |
| ISO original | `1c7a1ee34b56612593625ad327f38e3b955c850320b13cfaecada326f86df85e` |
| Patch `.xdelta` | `88546d473c816c8bf0cf05b35ab30e6915c4664a04bbc5f348e4837c3e49e741` |
| ISO recriada pelo aplicador | `4079cf2e5339d5503b7a19e734b0cd3e859cb0f528857fd7bda10f11d4bc5dc1` |

Testes realizados:

- Aplicação completa usando o `APLICAR_PATCH.ps1` deste pacote no Windows PowerShell.
- Conferência do tamanho e SHA-256 da origem antes de aplicar.
- Conferência do patch e do executável xdelta contra o manifesto.
- Conferência do tamanho e SHA-256 da ISO gerada antes de criar a saída definitiva.
- Confirmação de que a saída é idêntica à ISO traduzida 2.1 de referência.
- Rejeição de uma ISO já traduzida usada como origem, sem gerar uma nova ISO.
- Recusa de um caminho de saída já existente, sem sobrescrever o arquivo.
- Conferência da integridade e dos arquivos incluídos no ZIP.

O patch tem **1.167.660 bytes**. Ele não contém uma ISO completa.
O comando de geração, usando xdelta 3.2.2, foi:

```text
xdelta3 -e -9 -a -G -A -D -R -s "Warriors Orochi (USA).iso" "Warriors Orochi (USA) (PT-BR - Versao 2.1).iso" "Warriors_Orochi_USA_PTBR_v2.1.xdelta"
```

Esses testes comprovam a reconstrução do arquivo. Eles não substituem o teste
de todas as fases, textos e menus no jogo. As limitações da tradução estão no README.

## Europeia 1.1

| Arquivo | SHA-256 |
| --- | --- |
| ISO original | `cf6de775b7976e480b86c962c47cc8d0d37cff822d22798ccfd8900ab43eaaeb` |
| Patch `.xdelta` | `e6a184166a27d3ae94da27ccd1035984959eefa6d618c10df42968aac1f1a942` |
| ISO recriada pelo aplicador | `d9d1f9bec8e1477d3979ae70f115fe8315a905577df7e334f83472b7602b0e82` |

Testes realizados com o `APLICAR_PATCH.ps1` do pacote europeu:

- Aplicação completa, com a ISO recriada idêntica, byte a byte, à ISO traduzida de referência.
- Rejeição da ISO europeia já traduzida e da ISO americana.
- Recusa de um caminho de saída já existente, sem sobrescrever o arquivo.

O patch tem **1.128.850 bytes**.
