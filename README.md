# RA Campus Anchieta — Realidade Aumentada Markerless

Web app de **Realidade Aumentada markerless** (baseada em GPS e bússola) que abre a câmera do celular e mostra, sobre a imagem real, um marcador 3D (`map_pin.fbx`) na localização de cada prédio do **Campus Prof. Pedro C. Fornari** (Grupo Anchieta, Jundiaí‑SP), com o **nome do prédio logo acima** do marcador.

Atividade 03 – Realidade Aumentada Markerless · Grupo Anchieta · Prof. Clayton Valdo

| | |
|---|---|
| **App online** | https://ra-campus-anchieta.vercel.app |
| **Código-fonte** | https://github.com/GabrielMello159/ra-campus-anchieta |
| **Documentação em PDF** | [`docs/Documentacao_RA_Campus_Anchieta.pdf`](docs/Documentacao_RA_Campus_Anchieta.pdf) |
| **Integrantes do grupo** | _(preencher)_ |

---

## Sumário

1. [Requisitos da atividade](#1-requisitos-da-atividade)
2. [Como usar](#2-como-usar)
3. [Pontos mapeados](#3-pontos-mapeados)
4. [Como funciona](#4-como-funciona)
5. [Estrutura do projeto](#5-estrutura-do-projeto)
6. [Tecnologias](#6-tecnologias)
7. [Rodar localmente](#7-rodar-localmente)
8. [Publicação (deploy)](#8-publicação-deploy)
9. [Alterar ou adicionar pontos](#9-alterar-ou-adicionar-pontos)
10. [Testes realizados](#10-testes-realizados)
11. [Limitações conhecidas](#11-limitações-conhecidas)
12. [Créditos](#12-créditos)

---

## 1. Requisitos da atividade

| Requisito (enunciado) | Como o app atende |
|---|---|
| **A.** App com RA *markerless* que mostra a localização do prédio com o marcador e o nome do prédio logo acima | Não usa marcador impresso (QR/imagem): a posição vem do **GPS** e a direção da **bússola/giroscópio** do celular. O modelo `map_pin.fbx` é desenhado na direção real de cada prédio, com um rótulo com o nome logo acima do pino. |
| **B.** Mapear os prédios do mapa + anfiteatro, com distância de pelo menos 50 m | 6 pontos: Prédio 1, Prédio 2, Prédio 3, Prédio 4, Prédio Administrativo e Anfiteatro. O par de pontos mais próximo (Prédio 3 ↔ Prédio 4) está a **81 m**. |
| **C.c** Projeto completo compartilhado na nuvem | App publicado na Vercel e código + documentação neste repositório do GitHub. |

## 2. Como usar

1. No celular, abra **https://ra-campus-anchieta.vercel.app** (Chrome no Android ou Safari no iPhone).
2. Toque em **Abrir câmera**.
3. Permita o acesso à **câmera**, à **localização** e, no iPhone, a **movimento e orientação**.
4. Segure o celular em pé e gire ao redor: os marcadores aparecem na direção de cada prédio, com o nome em cima.

Dicas:

- Use ao ar livre para o GPS ficar preciso.
- Se os marcadores parecerem “tortos”, calibre a bússola movendo o celular em forma de 8 e afaste‑se de estruturas metálicas.
- Fora do campus o app também funciona: os marcadores aparecem todos juntos, na direção do campus.

## 3. Pontos mapeados

Coordenadas do centro de cada prédio, obtidas do [OpenStreetMap](https://www.openstreetmap.org/way/326572858) (campus “Anchieta Carreiras Campus Professor Pedro C. Fornari”, Av. Odila Azalin, Jundiaí‑SP).

| Ponto | Latitude | Longitude | Ponto mais próximo | Distância |
|---|---|---|---|---|
| Prédio 1 | -23.214412 | -46.891535 | Prédio Administrativo | 87 m |
| Prédio 2 | -23.212863 | -46.892935 | Prédio 3 | 121 m |
| Prédio 3 | -23.213953 | -46.892904 | Prédio 4 | 81 m |
| Prédio 4 | -23.214494 | -46.893442 | Prédio 3 | 81 m |
| Prédio Administrativo | -23.213798 | -46.892063 | Prédio 1 | 87 m |
| Anfiteatro | -23.215327 | -46.891176 | Prédio 1 | 108 m |

Biblioteca e cantinas não entram: o enunciado pede os prédios e o anfiteatro, e a biblioteca fica a menos de 50 m do Prédio 2.

## 4. Como funciona

### 4.1 Visão geral

```
 Câmera traseira (getUserMedia) ──► <video> em tela cheia (fundo)
                                                   ▲
                                                   │ canvas transparente por cima
 GPS (watchPosition) ──► posição do usuário ──► leste/norte de cada prédio ──► posição dos marcadores
 Bússola + giroscópio (deviceorientation) ──► orientação da câmera virtual ─┐
                                                                           ▼
                               three.js desenha map_pin.fbx + nome de cada prédio
```

O app inteiro roda no navegador. Não há servidor, banco de dados ou etapa de build.

### 4.2 Câmera

Ao tocar em **Abrir câmera**, o app chama `navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } })` e coloca o vídeo da câmera traseira em um `<video>` de tela cheia. A cena 3D é desenhada em um `<canvas>` transparente sobre o vídeo.

### 4.3 GPS → coordenadas locais

`navigator.geolocation.watchPosition` (alta precisão) entrega a posição do usuário sempre que ela muda. Para cada prédio, a diferença de latitude/longitude é convertida em metros:

```
norte = Δlatitude  · π/180 · R
leste = Δlongitude · π/180 · R · cos(latitude)      (R = 6.371.000 m)
```

No mundo 3D o usuário fica na origem, com **+X = leste** e **−Z = norte**. Cada marcador é posicionado em `(leste, −1,5, −norte)` (1,5 m abaixo dos olhos, ou seja, no chão).

### 4.4 Tamanho e direção do marcador

- **Escala** = `max(distância / 8, 1)`: perto, o pino tem 1 m de altura; longe, ele cresce na mesma proporção da distância, mantendo sempre o mesmo tamanho aparente na tela (≈ 7°). Assim, prédios a centenas de metros continuam visíveis.
- **Rotação**: `rotação Y = atan2(−leste, norte)`, para o pino ficar sempre de frente para o usuário.

### 4.5 Orientação (bússola e giroscópio)

- **Android**: evento `deviceorientationabsolute`, cujo ângulo `alpha` já é relativo ao norte.
- **iPhone**: evento `deviceorientation` + `webkitCompassHeading`. O app calcula o rumo da câmera a partir de `alpha/beta/gamma` e compara com o rumo da bússola; a diferença (suavizada) corrige o `alpha` para ficar relativo ao norte. No iPhone a permissão é pedida com `DeviceOrientationEvent.requestPermission()` no toque do botão.
- Os ângulos `alpha/beta/gamma` viram um *quaternion* (mesma conversão do `DeviceOrientationControls` do three.js), ajustado pela rotação da tela. A câmera virtual gira suavemente até ele (`slerp` de 25% por quadro) para reduzir tremidas.

### 4.6 Modelo 3D e rótulo

- O `map_pin.fbx` é carregado com o `FBXLoader` do three.js e **normalizado**: 1 unidade de altura, ponta em `y = 0` e centralizado. Depois é clonado para cada ponto.
- O nome do prédio é um `Sprite` com textura gerada em `<canvas>` (texto branco sobre fundo escuro), posicionado logo acima do pino e sempre desenhado por cima (`depthTest: false`).

## 5. Estrutura do projeto

```
.
├── index.html        # o app inteiro: HTML + CSS + JavaScript
├── map_pin.fbx       # modelo 3D do marcador (fornecido na atividade)
├── README.md         # esta documentação
└── docs/
    ├── Documentacao_RA_Campus_Anchieta.pdf   # documentação do projeto em PDF
    ├── mapa-pontos.png                       # mapa do campus com os 6 pontos
    ├── tela-inicial.png                      # tela inicial do app
    └── teste-navegador.jpg                   # captura do teste local
```

Seções do `index.html`, na ordem em que aparecem:

| Seção | O que faz |
|---|---|
| `<style>` | Vídeo e canvas em tela cheia, tela inicial e linha de status |
| `#inicio` | Tela inicial com o botão **Abrir câmera** |
| `importmap` | Carrega o three.js 0.160.0 e o `FBXLoader` do jsDelivr |
| `PONTOS` | Lista com nome, latitude e longitude de cada prédio |
| Cena 3D | `WebGLRenderer` transparente, câmera de 65°, luzes |
| `criarRotulo()` | Gera o rótulo com o nome do prédio |
| `FBXLoader().load()` | Carrega e normaliza o `map_pin.fbx` e cria um marcador por ponto |
| `atualizarPosicoes()` | Converte GPS em leste/norte e posiciona, escala e gira cada marcador |
| Eventos de orientação | Lê bússola/giroscópio (Android e iPhone) |
| `setAnimationLoop` | A cada quadro, aplica a orientação à câmera e desenha a cena |
| Botão **Abrir câmera** | Pede as permissões, liga a câmera e inicia o GPS |

## 6. Tecnologias

- **HTML5, CSS e JavaScript** (módulos ES), sem framework e sem build
- **[three.js](https://threejs.org/) 0.160.0** (via jsDelivr) e seu **FBXLoader**
- APIs do navegador: **MediaDevices.getUserMedia** (câmera), **Geolocation** (GPS), **DeviceOrientation** (bússola/giroscópio)
- **Vercel** para hospedagem estática com HTTPS (obrigatório para câmera, GPS e sensores)
- **OpenStreetMap** como fonte das coordenadas

## 7. Rodar localmente

Na pasta do projeto:

```bash
python -m http.server 5173
```

Abra http://localhost:5173. No computador não há bússola, então a câmera virtual fica olhando para o norte. Para testar de verdade é preciso um celular e HTTPS, que é o que a Vercel fornece.

## 8. Publicação (deploy)

O app é um site estático publicado na Vercel:

```bash
npx vercel deploy --prod
```

URL de produção: https://ra-campus-anchieta.vercel.app

## 9. Alterar ou adicionar pontos

Edite a lista `PONTOS` no início do script em `index.html`:

```js
const PONTOS = [
  { nome: 'Prédio 1', lat: -23.214412, lon: -46.891535 },
  // ...
];
```

Cada item vira um marcador com o nome acima. Mantenha pelo menos 50 m entre os pontos.

## 10. Testes realizados

Teste no navegador do computador, com câmera e GPS simulados: usuário posicionado perto do Anfiteatro e celular virado para noroeste. Os marcadores aparecem na direção correta de cada prédio (Prédio 4 à esquerda, Prédio 3 ao centro, Prédio 1 e Administrativo à direita), virados para o usuário e com o nome acima.

![Teste no navegador com câmera e GPS simulados](docs/teste-navegador.jpg)

O teste em campo (filmagem dos pontos sendo localizados) é o vídeo MP4 entregue pelo grupo.

## 11. Limitações conhecidas

- **Precisão do GPS**: normalmente 5–15 m ao ar livre; pior perto de prédios altos.
- **Bússola**: pode errar de 10° a 20° se não estiver calibrada ou perto de metal/eletrônicos.
- **iPhone**: o alinhamento depende do `webkitCompassHeading` e pode ficar levemente deslocado em relação ao Android.
- **Campo de visão fixo** (65°): em celulares com câmera muito diferente, os marcadores podem “deslizar” um pouco ao girar.
- **Altitude ignorada**: todos os marcadores ficam no nível do chão.
- Prédios na mesma direção (por exemplo, Prédio 1, Administrativo e Prédio 2 vistos do Anfiteatro) aparecem sobrepostos, com o mais próximo na frente.

## 12. Créditos

- Atividade 03 – Realidade Aumentada Markerless — Grupo Anchieta, Prof. Clayton Valdo
- Modelo `map_pin.fbx` fornecido com a atividade
- Dados de mapa © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright) (licença ODbL)
- [three.js](https://threejs.org/) (licença MIT)
