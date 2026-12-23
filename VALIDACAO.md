# Validação dos pacotes

## Americana 2.0

O patch foi gerado comparando a ISO americana original com a ISO traduzida 2.0.

| Arquivo | SHA-256 |
| --- | --- |
| ISO original | `1c7a1ee34b56612593625ad327f38e3b955c850320b13cfaecada326f86df85e` |
| Patch `.xdelta` | `c12f6b68dfdf46080e92aef23dfac12fb98cb67e12e303dd212b5ebd4a69f80f` |
| ISO recriada pelo aplicador | `254f1b039d7918c9330652bcc7146843bde458ea4674fdd8d567a5e1399f3a41` |

Testes realizados:

- Aplicação completa usando o `APLICAR_PATCH.ps1` deste pacote no Windows PowerShell.
- Conferência do tamanho e SHA-256 da origem antes de aplicar.
- Conferência do patch e do executável xdelta contra o manifesto.
- Conferência do tamanho e SHA-256 da ISO gerada antes de criar a saída definitiva.
- Confirmação de que a saída é idêntica à ISO traduzida 2.0 de referência.
- Rejeição de uma ISO já traduzida usada como origem, sem gerar uma nova ISO.
- Recusa de um caminho de saída já existente, sem sobrescrever o arquivo.
- Conferência da integridade e dos arquivos incluídos no ZIP.

O patch tem **1.137.802 bytes**. Ele não contém uma ISO completa.
O comando de geração, usando xdelta 3.2.2, foi:

```text
xdelta3 -e -9 -a -G -A -D -R -s "Warriors Orochi (USA).iso" "Warriors Orochi (USA) (PT-BR - Versao 2.0).iso" "Warriors_Orochi_USA_PTBR_v2.0.xdelta"
```

Esses testes comprovam a reconstrução do arquivo. Eles não substituem o teste
de todas as fases, textos e menus no jogo. As limitações da tradução estão no README.

## Europeia 1.0

| Arquivo | SHA-256 |
| --- | --- |
| ISO original | `cf6de775b7976e480b86c962c47cc8d0d37cff822d22798ccfd8900ab43eaaeb` |
| Patch `.xdelta` | `52a7cc5e8d6174eb0da08c67b95945feab2061ac8a7c291acc3d1206a4a8277a` |
| ISO recriada pelo aplicador | `627143bc6094f103ae11aba92479e739fae59bf0f9dab12a3cec9dcffb8ff48e` |

Testes realizados com o `APLICAR_PATCH.ps1` do pacote europeu:

- Aplicação completa, com a ISO recriada idêntica, byte a byte, à ISO traduzida de referência.
- Rejeição da ISO europeia já traduzida e da ISO americana.
- Recusa de um caminho de saída já existente, sem sobrescrever o arquivo.

O patch tem **1.099.281 bytes**.
