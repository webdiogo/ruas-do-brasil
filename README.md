# ruas-do-brasil

Nomes e traçados das ruas dos 5.570 municípios do Brasil, em arquivos pequenos,
um pedaço por município, e os nomes de estabelecimentos. Serve para um aplicativo
mostrar, sem internet, em que rua ou perto de que lugar a pessoa está.

**Não há dado pessoal aqui**: nenhum trajeto, usuário ou posição de alguém. Dos
estabelecimentos há só o nome e o ponto no mapa, sem telefone, e-mail ou endereço.

## Onde estão os arquivos

- `UF/CODIGO.bin`: as ruas de um município;
- `UF.json`: a versão do mapa e, de cada município do estado, o tamanho e a
  conferência SHA-256;
- `UF/CODIGO.lugares` e `UF.lugares.json`: o mesmo, para os estabelecimentos;
- `UF/CODIGO.limite` e `UF.limites.json`: o mesmo, para o limite do município.

O município é identificado pelo código da tabela TOM da Receita Federal (São Paulo
é 7107): https://www.gov.br/receitafederal/dados/municipios.csv

## Avisos de norma nova

`avisos/avisos_v1.json`: textos curtos sobre normas de trânsito novas, com o endereço
da fonte oficial, que o mesmo aplicativo mostra ao abrir. Não é fonte oficial. O número
`versao` sobe a cada mudança.

## Formato das ruas

1. `RUAS1` e uma quebra de linha;
2. tamanho do cabeçalho (inteiro de 4 bytes, little-endian);
3. cabeçalho em JSON: versão, tamanho do quadro (4000 = 0,04 grau) e, para cada
   bloco, onde começa e o tamanho;
4. blocos comprimidos com zlib: `nomes` (um por linha) e um por quadro (`x,y`).

No quadro, cada rua traz o número do nome (0 = sem nome), quantos pontos tem e os
pontos em 1e-5 grau, cada um relativo ao anterior (varint zigzag; o primeiro é
relativo ao canto do quadro).

## Formato dos estabelecimentos

Igual ao das ruas, com `LUGARES1` no começo e só os blocos por quadro. Em cada
quadro, por lugar: x e y em 1e-5 grau a partir do canto (varint zigzag), 1 byte
(1 = lugar grande, como supermercado ou hospital), tamanho do nome em bytes
(varint zigzag) e o nome em UTF-8.

## Formato dos limites

`LIMITE1` e uma quebra de linha, tamanho do cabeçalho, cabeçalho em JSON (versão)
e um bloco zlib. Por contorno, de fora ou de buraco: quantos pontos e os pontos em
1e-5 grau, cada um relativo ao anterior (varint zigzag). Não é o limite oficial.

## Licença e créditos das ruas e dos limites

Arquivos `UF.json`, `.bin`, `.limite` e `.limites.json`. Os dados estão sob a licença **Open Database License (ODbL) 1.0**:
https://opendatacommons.org/licenses/odbl/1-0/

- © OpenStreetMap contributors. Available under the Open Database License.
  https://www.openstreetmap.org/copyright
- Data from TomTom.
- Fonte: Overture Maps Foundation, https://overturemaps.org

Quem usar ou modificar estes dados precisa manter os créditos e publicar a base
modificada sob a mesma licença.

O que foi mudado: só ruas do Brasil, separadas por município, com o traçado
simplificado em até 2 metros, e limites dos municípios com o traçado simplificado
em cerca de 11 metros.

## Licença e créditos dos estabelecimentos

Arquivos `.lugares` e `.lugares.json`, uma coleção separada da base de ruas.
Fonte: Overture Maps Foundation, https://overturemaps.org, tema "places", com
dados de:

- Meta, Microsoft e outros: CDLA-Permissive-2.0,
  https://cdla.dev/permissive-2-0/
- Foursquare (© Foursquare Labs, Inc.): Apache-2.0, texto em
  [licencas/Apache-2.0.txt](licencas/Apache-2.0.txt)
- AllThePlaces: CC0-1.0,
  https://creativecommons.org/publicdomain/zero/1.0/

O que foi mudado: só o Brasil, separado por município, só nome e posição, sem
repetidos, sem lugares fechados e sem a maior parte de quem costuma ser uma
pessoa atendendo sozinha.

## Aviso

Pode haver erro, falta, nome antigo ou lugar que já fechou. Não é fonte oficial e não serve de prova.
