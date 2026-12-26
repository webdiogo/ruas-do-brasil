# ruas-do-brasil

Nomes e traçados das ruas dos 5.570 municípios do Brasil, em arquivos pequenos,
um pedaço por município. Serve para um aplicativo mostrar, sem internet, em que
rua a pessoa está.

**Não há dado pessoal aqui**: nenhum trajeto, usuário ou posição de alguém.

## Onde estão os arquivos

Na página [Releases](../../releases). Cada versão tem a data do mapa e, para cada
estado, dois arquivos:

- `UF.bin`: os municípios do estado, um depois do outro;
- `UF.json`: onde começa cada município, o tamanho e a conferência SHA-256.

O município é identificado pelo código da tabela TOM da Receita Federal (São Paulo
é 7107): https://www.gov.br/receitafederal/dados/municipios.csv

## Formato de cada município

1. `RUAS1` e uma quebra de linha;
2. tamanho do cabeçalho (inteiro de 4 bytes, little-endian);
3. cabeçalho em JSON: versão, tamanho do quadro (4000 = 0,04 grau) e, para cada
   bloco, onde começa e o tamanho;
4. blocos comprimidos com zlib: `nomes` (um por linha) e um por quadro (`x,y`).

No quadro, cada rua traz o número do nome (0 = sem nome), quantos pontos tem e os
pontos em 1e-5 grau, cada um relativo ao anterior (varint zigzag; o primeiro é
relativo ao canto do quadro).

## Licença e créditos

Os dados estão sob a licença **Open Database License (ODbL) 1.0**:
https://opendatacommons.org/licenses/odbl/1-0/

- © OpenStreetMap contributors. Available under the Open Database License.
  https://www.openstreetmap.org/copyright
- Data from TomTom.
- Fonte: Overture Maps Foundation, https://overturemaps.org

Quem usar ou modificar estes dados precisa manter os créditos e publicar a base
modificada sob a mesma licença.

O que foi mudado: só ruas do Brasil, separadas por município, com o traçado
simplificado em até 2 metros.

## Aviso

Pode haver erro, falta ou nome antigo. Não é fonte oficial e não serve de prova.
