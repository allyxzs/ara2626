# ARA 2626 — Meteorologist · Rain: Detailed Usage Guide

## English

### Purpose
ARA 2626 is a local-first, trilingual (EN/PT/ES) earth & climate agent page. As the Meteorologist, it helps you turn rain observations and forecasts into a clear synoptic story: which air mass, front, or convective system is producing the rain, how it will evolve, and what uncertainty remains. It explains weather; it does not replace official warnings or numerical forecasts.

### Quick start
1. Open `index.html` in a browser or visit the GitHub Pages deployment. No account, server, or build step is required.
2. Choose English, Português, or Español; all three keep the same meteorological meaning.
3. State place, altitude, and time window, then add what you observe: pressure trend, wind shift, cloud types and bases, temperature and dew point, rain rate and accumulation.
4. Add forecast ingredients you have: frontal position, upper-air pattern, moisture plume, CAPE or instability hints, radar and satellite impressions.
5. Ask for a diagnosis, a 6–24 h evolution, and the main uncertainty — then compare with the official forecast.

### How the Meteorologist reads rain
- **Stratiform vs. convective:** steady rain from nimbostratus ahead of a warm front behaves differently from showery cumulonimbus rain with thunder, gusts, and sharp rate changes.
- **Fronts:** warm-front rain is broad and prolonged; cold-front rain is a narrower band, often intense, followed by clearing and a wind veer.
- **Orographic lift:** moist flow against hills can multiply totals on windward slopes while valleys stay comparatively dry — always name terrain and wind direction.
- **Moisture and instability:** high dew points feed heavy rain; instability decides whether that moisture falls as steady rain or violent cells.
- **Rain rate vs. accumulation:** 30 mm in 30 minutes floods streets; 30 mm in a day mostly soaks ground. Report both numbers separately.
- **Freezing level and bright band:** radar can overestimate rain where snow melts; near 0 °C, precipitation type changes with small altitude differences.

### Inputs that improve the answer
Location and elevation, observation times, pressure and tendency, wind direction and gusts, temperature/dew point, cloud sequence, rain gauge totals with intervals, radar/satellite description, and any official warnings already issued.

### Outputs to expect
A synoptic diagnosis naming the rain mechanism, an hour-by-hour style evolution narrative, expected accumulation ranges with uncertainty, hazards to watch (flash flooding, thunder, gusts, poor visibility), and which next observation would most reduce uncertainty. Missing data should trigger questions, not invented numbers.

### Honesty rules
- Separate observation, forecast, and speculation in every answer.
- Give ranges, not false precision: "10–25 mm, locally 40 mm in cells" beats a single invented total.
- Never contradict an official severe-weather warning; explain it instead.

### Local-first and privacy
The page runs in your browser; observations you type stay on your device unless you share them. No account or tracking is required.

### Troubleshooting and tests
If the page is blank, open `index.html` from the repository root with JavaScript enabled. If a language lags, report the missing string — parity is a project rule. Run `node tests/run.mjs` to verify structure, translations, and required files.

---

## Português

### Finalidade
O ARA 2626 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES). Como Meteorologista, ajuda a transformar observações e previsões de chuva em uma história sinótica clara: qual massa de ar, frente ou sistema convectivo produz a chuva, como evoluirá e qual incerteza resta. Explica o tempo; não substitui avisos oficiais nem previsões numéricas.

### Início rápido
1. Abra `index.html` ou o GitHub Pages, sem conta, servidor ou build.
2. Escolha English, Português ou Español, com o mesmo significado meteorológico.
3. Informe local, altitude e janela de tempo; adicione pressão e tendência, vento, nuvens, temperatura, ponto de orvalho, taxa e acumulado de chuva.
4. Acrescente frente, padrão em altitude, pluma de umidade, instabilidade e impressões de radar/satélite.
5. Peça diagnóstico, evolução de 6–24 h e principal incerteza; compare com a previsão oficial.

### Como o Meteorologista lê a chuva
- **Estratiforme × convectiva:** chuva contínua de nimbostratus difere de pancadas de cumulonimbus com trovão e rajadas.
- **Frentes:** frente quente traz chuva ampla e prolongada; frente fria, faixa estreita e intensa, seguida de abertura e virada do vento.
- **Levantamento orográfico:** fluxo úmido contra serras multiplica totais a barlavento.
- **Taxa × acumulado:** 30 mm em 30 minutos alaga ruas; 30 mm no dia encharca o solo. Relate os dois.
- **Nível de congelamento:** perto de 0 °C o tipo de precipitação muda com pouca altitude.

### Saídas esperadas
Diagnóstico sinótico com o mecanismo da chuva, narrativa de evolução, faixas de acumulado com incerteza, riscos (enxurrada, trovão, rajadas, visibilidade) e a observação que mais reduziria a incerteza. Sem dados, o agente pergunta — não inventa números.

### Regras de honestidade
Separar observação, previsão e especulação; usar faixas, não falsa precisão; nunca contradizer aviso oficial severo.

### Local-first e testes
A página roda no navegador e suas observações ficam no dispositivo. Execute `node tests/run.mjs`.

---

## Español

### Finalidad
ARA 2626 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES). Como Meteorólogo, ayuda a convertir observaciones y pronósticos de lluvia en una historia sinóptica clara: qué masa de aire, frente o sistema convectivo produce la lluvia, cómo evolucionará y qué incertidumbre queda. Explica el tiempo; no sustituye avisos oficiales ni pronósticos numéricos.

### Inicio rápido
1. Abre `index.html` o GitHub Pages, sin cuenta, servidor ni compilación.
2. Elige English, Português o Español, con el mismo significado meteorológico.
3. Indica lugar, altitud y ventana temporal; añade presión y tendencia, viento, nubes, temperatura, punto de rocío, tasa y acumulado.
4. Añade frente, patrón en altura, pluma de humedad, inestabilidad y radar/satélite.
5. Pide diagnóstico, evolución de 6–24 h e incertidumbre principal; compara con el pronóstico oficial.

### Cómo lee la lluvia el Meteorólogo
- **Estratiforme × convectiva:** lluvia continua de nimbostratus frente a chubascos de cumulonimbus con truenos y ráfagas.
- **Frentes:** frente cálido, lluvia amplia y prolongada; frente frío, banda estrecha e intensa y luego despeje.
- **Ascenso orográfico:** flujo húmedo contra sierras multiplica totales a barlovento.
- **Tasa × acumulado:** 30 mm en 30 minutos inunda calles; 30 mm en un día empapa el suelo.
- **Nivel de congelación:** cerca de 0 °C el tipo de precipitación cambia con poca altitud.

### Salidas esperadas
Diagnóstico sinóptico, narrativa de evolución, rangos de acumulado con incertidumbre, riesgos y la observación que más reduciría la incertidumbre. Sin datos, el agente pregunta.

### Reglas de honestidad
Separar observación, pronóstico y especulación; rangos, no falsa precisión; nunca contradecir un aviso oficial severo.

### Local-first y pruebas
La página corre en tu navegador; tus observaciones quedan en tu dispositivo. Ejecuta `node tests/run.mjs`.
