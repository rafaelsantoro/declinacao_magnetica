# Parâmetros de Norte — Convergência Meridiana, Declinação Magnética e Coordenadas UTM

Ferramenta web gratuita, executada inteiramente no navegador, que calcula para um ponto de interesse:

- **Convergência meridiana (c)**, entre o Norte Verdadeiro (NV) e o Norte da Quadrícula UTM (NQ);
- **Declinação magnética (d)**, entre o Norte Verdadeiro (NV) e o Norte Magnético (NM), pelo modelo **IGRF-14**;
- **Variação anual da declinação magnética (ad)**;
- **Coeficiente de escala pontual (K)** da projeção UTM;
- **Coordenadas planas UTM (E, N)** a partir de geodésicas, ou o caminho inverso.

Os resultados são apresentados em um **quadro técnico** de *Orientação* e *Sistema de Coordenadas*, pronto para ser inserido em plantas e memoriais, que pode ser exportado em **PNG**, **PDF** e **DXF**.

O referencial é o **SIRGAS2000** (elipsóide GRS80).

---

## Como utilizar

### 1. Dados de entrada

| Campo | Descrição |
|---|---|
| **Nome / Identificação do ponto** | Texto livre, impresso no quadro (ex.: `1`, `M-01`, `BASE`). |
| **Data de coleta** | Data a que se refere a declinação magnética. O modelo cobre de 1900 a 2030 (veja *Limitações*). |
| **Fuso UTM** | Fusos 18S a 25S e 18N a 23N. O meridiano central é determinado automaticamente (ex.: fuso 23 → MC 45° W). |
| **Altitude elipsoidal h (m)** | Opcional. Usada apenas na parte geomagnética. Se deixada em branco ou em 0, o cálculo é feito ao nível do elipsóide. |
| **Tipo de entrada** | **Geodésicas** (latitude/longitude) ou **Planas UTM** (Este/Norte). |

**Formatos aceitos para latitude e longitude:**

- Graus, minutos e segundos: `23°28'12.827733" S` e `47°34'28.000046" W`
- Graus decimais: `-23.470230` e `-47.574444`

**Coordenadas planas:** informe E e N em metros (ex.: `237028.913` e `7402070.305`) e selecione o fuso correto. O app converte para geodésicas antes dos demais cálculos.

### 2. Cálculo

Clique em **⚡ Calcular Parâmetros de Norte**. O quadro técnico é atualizado com os resultados. O botão de exemplo carrega um ponto de demonstração para conhecer a ferramenta.

### 3. Leitura do quadro

**Painel "Orientação"**

- **NQ** — Norte da Quadrícula (seta vertical; direção do eixo N da projeção UTM).
- **NV** — Norte Verdadeiro (geográfico).
- **NM** — Norte Magnético.
- **c** — Convergência meridiana (ângulo entre NQ e NV).
- **d** — Declinação magnética (ângulo entre NV e NM; positiva para leste, negativa para oeste).
- **ad** — Variação anual da declinação magnética, em graus/minutos/segundos por ano.

> O desenho dos ângulos é **esquemático**: os ângulos de c e d são ajustados para ficarem legíveis e **não estão em escala**. Os valores numéricos é que valem.

**Painel "Sistema de Coordenadas"**

- Elipsóide, origem das coordenadas (Equador acrescido de 10.000.000 m no hemisfério sul; MC do fuso acrescido de 500.000 m);
- Latitude, longitude, Este, Norte e **coeficiente de escala K** do ponto;
- Rodapé com o modelo geomagnético utilizado e a época decimal do cálculo.

### 4. Exportação

| Botão | Resultado |
|---|---|
| **Baixar PNG** | Imagem do quadro em alta resolução. |
| **Baixar PDF** | Relatório A4 paisagem com o quadro e o resumo numérico dos parâmetros. |
| **Baixar DXF** | Desenho vetorial para CAD (formato AutoCAD R12, ASCII), organizado em camadas. |
| **Copiar Texto** | Resumo dos parâmetros em texto, para a área de transferência. |
| **Alternar fundo claro/escuro** | Muda o tema do quadro (afeta tela, PNG e PDF). |

**Sobre o DXF**

- Camadas: `TEXTO`, `TEXTO_SEC`, `MOLDURA`, `TITULO`, `NQ`, `NV`, `NM`.
- Textos em estilos TrueType Times New Roman (`times.ttf` e variantes). Caso o CAD solicite fonte substituta, aponte para Times New Roman.
- Acentos e símbolos (°, φ, λ) são gravados em notação `\U+XXXX`, compatível com qualquer versão do AutoCAD e programas que leem DXF.
- Escala de desenho: 1 px do quadro = 0,25 unidade de desenho (quadro com cerca de 275 × 132 unidades). Ajuste com `SCALE` conforme a prancha.

---

## Como os cálculos são feitos

Todos os cálculos são feitos localmente no navegador, em JavaScript, com precisão de ponto flutuante de 64 bits. Nenhum dado do ponto é enviado a servidores.

### 1. Referencial geodésico

**SIRGAS2000**, com elipsóide **GRS80**:

| Parâmetro | Valor |
|---|---|
| Semieixo maior *a* | 6.378.137,000 m |
| Inverso do achatamento 1/*f* | 298,257222101 |
| Fator de escala no meridiano central *k₀* | 0,9996 |

A primeira excentricidade ao quadrado (e²) e a segunda (e′²) são derivadas desses valores.

### 2. Projeção UTM (Transversa de Mercator)

As coordenadas planas e as grandezas da projeção usam as **séries de Snyder**, em potências do ângulo *A = Δλ · cos φ* (Δλ = diferença de longitude em relação ao meridiano central, em radianos).

- **Geodésicas → UTM (E, N):** séries de ordem 5 em E e ordem 6 em N, com o arco de meridiano *M(φ)* calculado em série de e² até e⁶. Constantes: E₀ = 500.000 m; N₀ = 10.000.000 m no hemisfério sul e 0 m no norte.
- **UTM → Geodésicas:** método da latitude de pé (*footpoint latitude*), com série de e₁ até ordem 4 e expansões em potências de *D = x / (N₁ k₀)*.
- **Convergência meridiana (c):** série em Δλ

  c ≈ Δλ·sin φ + (Δλ³/3)·sin φ·cos²φ·(1 + 3C + 2C²) + (Δλ⁵/15)·sin φ·cos⁴φ·(2 − T)

  com *T = tan²φ* e *C = e′² cos²φ*. É a convergência geodésica da projeção, positiva a leste do meridiano central.
- **Coeficiente de escala pontual (K):** série em *A*, com termos até a ordem 6, multiplicada por *k₀*.

As séries são adequadas à largura de um fuso UTM (±3° em torno do meridiano central).

### 3. Declinação magnética — modelo IGRF-14

O **IGRF** (*International Geomagnetic Reference Field*) é o modelo internacional de referência do campo magnético principal da Terra, mantido pela **IAGA** (*International Association of Geomagnetism and Aeronomy*), por meio do grupo de trabalho V-MOD. A 14ª geração (IGRF-14) descreve o campo em épocas de 5 em 5 anos, de **1900 a 2025**, com uma **previsão de variação secular (SV) para 2025–2030**.

O cálculo segue os passos abaixo.

1. **Época decimal.** A data é convertida em ano decimal (ano + fração decorrida do ano).
2. **Coeficientes de Gauss.** Os coeficientes *gₙᵐ* e *hₙᵐ* (grau/ordem máximos **13**, o que corresponde ao campo principal) são interpolados **linearmente** entre as duas épocas tabeladas que contêm a data. No último intervalo (2025–2030), usa-se a variação secular prevista pelo próprio modelo.
3. **Conversão geodésico → geocêntrico.** A latitude geodésica e a altitude são convertidas em raio geocêntrico e colatitude geocêntrica, com a mesma formulação da rotina `gg_to_geo` do **pyIGRF** (parâmetros do elipsóide WGS-84; a diferença para o GRS80 é desprezível para esta finalidade).
4. **Funções de Legendre.** Funções associadas de Legendre **semi-normalizadas de Schmidt**, *Pₙᵐ(cos θ)*, e suas derivadas, calculadas por recorrência.
5. **Síntese do campo.** Com raio de referência da Terra de **6371,2 km**, obtêm-se as componentes esféricas *B_r*, *B_θ* e *B_φ* pelo somatório do campo:

   *B_r = Σ (n+1)(a/r)ⁿ⁺² Σ (gₙᵐ cos mφ + hₙᵐ sin mφ) Pₙᵐ(cos θ)*

   e expressões análogas para *B_θ* e *B_φ*.
6. **Rotação para o sistema geodésico local.** O vetor é rotacionado para o referencial local, resultando em **X** (norte), **Y** (leste) e **Z** (vertical, para baixo).
7. **Declinação.**

   **d = atan2(Y, X)**

   Positiva quando o Norte Magnético está a leste do Norte Verdadeiro.

### 4. Variação anual da declinação (ad)

A variação anual é a derivada temporal da declinação **D = atan2(Y, X)**:

**dD/dt = (X · Ẏ − Y · Ẋ) / (X² + Y²)**

onde Ẋ e Ẏ são as taxas anuais de X e Y. Elas são obtidas **sintetizando o campo nas duas épocas** que delimitam o trecho do modelo em que a data se encontra e dividindo a diferença pelo intervalo de tempo (5 anos no trecho 2025–2030). O resultado é convertido de radianos para minutos de arco por ano e apresentado em graus, minutos e segundos.

### 5. Verificação

A rotina geomagnética foi construída para reproduzir a mesma sequência de cálculo do **pyIGRF** (implementação de referência em Python do IGRF), incluindo a conversão geodésica→geocêntrica, as funções de Legendre e a síntese do campo, e os resultados foram conferidos contra essa referência.

---

## Limitações

- O IGRF-14 só tem coeficientes entre **1900,0 e 2030,0**. Datas fora desse intervalo **não são extrapoladas**; o app informa erro.
- A variação secular prevista é considerada válida até **31/12/2029**. Para datas futuras, o resultado é uma **previsão** do modelo, que será substituída por coeficientes definitivos em gerações futuras.
- O IGRF descreve apenas o **campo principal** (origem no núcleo terrestre, com grau/ordem máximos 13). **Não** inclui campo crustal local, anomalias magnéticas, estruturas metálicas, linhas de transmissão, campos externos (ionosfera/magnetosfera) nem tempestades geomagnéticas. A declinação real em campo pode diferir do valor calculado.
- Os fusos disponíveis são 18S a 25S e 18N a 23N (Brasil e áreas vizinhas).
- Os resultados dependem da **qualidade das coordenadas informadas**.

---

## Referências e origem dos modelos

- **IGRF-14** — IAGA Working Group V-MOD, *International Geomagnetic Reference Field: the 14th generation*. Coeficientes publicados pela IAGA e distribuídos pelo NOAA/NCEI: <https://www.ngdc.noaa.gov/IAGA/vmod/igrf.html>
- Alken, P., Thébault, E., Beggan, C.D. et al. (2021). *International Geomagnetic Reference Field: the thirteenth generation.* Earth, Planets and Space, 73, 49 — referência da geração anterior, que descreve a formulação matemática do modelo (série de harmônicos esféricos de Schmidt) mantida no IGRF-14.
- **pyIGRF** — implementação de referência em Python do IGRF (`igrf_utils.py`, `io_options.py` e arquivos `.SHC` de coeficientes), usada como base de comparação para a sequência de cálculo.
- Snyder, J.P. (1987). *Map Projections — A Working Manual.* U.S. Geological Survey Professional Paper 1395 — séries da projeção Transversa de Mercator, convergência meridiana e fator de escala.
- **SIRGAS2000** — IBGE, Resolução da Presidência nº 1/2005 (adoção do SIRGAS2000 como sistema de referência geodésico) e parâmetros do elipsóide **GRS80** (Moritz, H., *Geodetic Reference System 1980*, Bulletin Géodésique, 1980).
- **Sistema UTM** — falsa origem e meridianos centrais conforme a divisão em fusos de 6° do Sistema Cartográfico Nacional.

---

## Aviso legal e isenção de responsabilidade

Esta ferramenta é disponibilizada **de forma gratuita**, **"no estado em que se encontra"** (*as is*), **sem garantias de qualquer natureza**, expressas ou implícitas, incluindo, sem limitação, garantias de exatidão, adequação a uma finalidade específica ou ausência de erros.

- O **autor não assume responsabilidade técnica**, profissional, civil ou de qualquer outra natureza pelo uso da ferramenta, dos resultados calculados ou dos arquivos exportados (PNG, PDF e DXF), nem por quaisquer danos, prejuízos ou decisões decorrentes deles.
- A responsabilidade técnica pela conferência, validação e uso dos resultados em projetos, plantas, memoriais, peças técnicas ou qualquer outro produto é **exclusiva do usuário**, que deve ser profissional habilitado quando a atividade assim o exigir.
- Os resultados **não substituem** fontes oficiais, levantamentos de campo nem calculadoras institucionais. Recomenda-se **conferir os valores** antes de utilizá-los em documentos técnicos.
- Por se tratar de um modelo matemático do campo magnético principal da Terra, a declinação calculada é uma **estimativa** e pode diferir da declinação observada no local.
- Os nomes de modelos, normas e programas citados pertencem aos respectivos titulares e são mencionados apenas para identificar as fontes dos métodos utilizados.

Ao utilizar esta ferramenta, o usuário declara estar ciente e de acordo com as condições acima.
